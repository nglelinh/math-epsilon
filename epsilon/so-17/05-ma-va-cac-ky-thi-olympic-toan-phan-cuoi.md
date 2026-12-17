---
layout: epsilon_article
issue_slug: "so-17"
slug: "05-ma-va-cac-ky-thi-olympic-toan-phan-cuoi"
section: "Toán học & Olympic"
title: "Mã và các kỳ thi Olympic Toán (phần cuối)"
author: "S. B. Gashkov"
pages: "42–49"
year: 2020
lang: vi
permalink: /epsilon/so-17/ma-va-cac-ky-thi-olympic-toan-phan-cuoi/
---

*S. B. Gashkov*

### Giới thiệu

Tiếp theo kỳ trước, xem phần mở đầu và các phần 1, 2, 3 ở Epsilon số 15 và 4, 5 ở Epsilon số 16.

### 6. Mã Reed - Solomon

*(Lời đề từ của S. B. Veinstein trên IEEE Transactions of Information Theory, 1971, ví von một cách thi vị về các căn nguyên thủy nhảy múa trên cánh đồng Galois đầy hoa[^32]).*

[^32]: Lời đề từ nguyên văn tiếng Anh của S. B. Veinstein (1971) mô tả hình ảnh ẩn dụ về các phần tử nguyên thủy trong trường Galois.

Cho số nguyên tố $$q > 2$$. Nhắc lại rằng mã tuyến tính $$q$$-phân $$C$$ độ dài $$n$$ chiều $$k$$ (viết tắt mã $$[n, k]$$) là một không gian con $$k$$ chiều $$C$$ bất kỳ của không gian $$GF(q)^n$$ tất cả các véc-tơ $$n$$ chiều trên trường $$GF(q)$$. Dễ thấy khoảng cách mã của mã tuyến tính bằng trọng lượng nhỏ nhất mà một véc-tơ khác $$0$$ có thể có. Nếu mã $$[n, k]$$ có khoảng cách mã $$d$$, thì nó được gọi là mã $$[n, k, d]$$.

Phương án đơn giản nhất để xây dựng mã Reed – Solomon[^33] trên trường $$GF(q)$$ (viết tắt là mã $$RS$$) như sau. Cho $$k < n \le q$$. Ta cho tương ứng mỗi một véc-tơ $$a = (a_0, \dots, a_{k-1}) \in GF(q)^k$$ đa thức

$$a(x) = a_0 + a_1 x + \cdots + a_{k-1} x^{k-1},$$

bậc $$k - 1$$ trên trường $$GF(q)$$. Giả sử $$x_1, x_2, \dots, x_n \in GF(q)$$ là các phần tử phân biệt của trường này. Ta xét ánh xạ tuyến tính $$l: GF(q)^k \to GF(q)^n$$, xác định bởi đẳng thức

$$l(a) = (a(x_1), \dots, a(x_n)) \in GF(q)^n.$$

Ảnh $$l(GF(q)^k)$$ của ánh xạ này — mã tuyến tính $$C$$, được gọi là mã $$RS$$. Từ bất đẳng thức $$n > k$$, đa thức $$a(x)$$ bậc $$k - 1$$ có thể được xác lập một cách duy nhất theo các giá trị của nó tại $$n$$ điểm, vì thế ánh xạ $$l: GF(q)^k \to C$$ là tương ứng $$1 - 1$$. Nghĩa là lực lượng của mã $$C$$ bằng $$q^k$$, do đó chiều của nó bằng $$k$$. Khoảng cách mã $$d(C) \ge n - k + 1$$, bởi vì với mọi đa thức khác không $$a(x)$$, véc-tơ các giá trị của nó $$(a(x_1), \dots, a(x_n)) \in C \subset GF(q)^n$$ có trọng lượng không nhỏ hơn $$n - k + 1$$, bởi vì đa thức khác không bậc $$k - 1$$ có không quá $$k - 1$$ nghiệm.

Thật sự thì $$d(C) = n - k + 1$$, bởi vì theo định lý cận Singleton, với mọi mã $$[n, k]$$ ta có bất đẳng thức $$d(C) \le n - k + 1$$. Các mã nằm trên cận này được gọi là mã với khoảng cách lớn nhất (maximum-distance separable - MDS). Các mã $$RS$$ có tính chất như vậy. Các mã nhị phân không đạt được cận này.

Định lý tương ứng có thể phát biểu như sau (định nghĩa $$m_q(n, d)$$ xem ở phần 2).

**Định lý 4 (Cận Singleton[^34], hay cận phép chiếu).**

$$m_q(n, d) \le q^{n-d+1}.$$

*Lời giải.* Chỉ cần chiếu tất cả $$q^k$$ từ mã lên không gian con $$GF(q)^{k-1}$$. Để làm điều này ta điền $$0$$ vào $$n - k + 1$$ tọa độ cuối của véc-tơ mã, giữ nguyên $$k - 1$$ tọa độ đầu. Theo nguyên lý Dirichlet hai véc-tơ mã nào đó sẽ có cùng ảnh chiếu, tức là $$k - 1$$ tọa độ đầu của chúng trùng nhau. Do đó khoảng cách giữa chúng sẽ không vượt quá $$n - k + 1$$. Tức là $$d \le n - k + 1$$ (hơn nữa điều này cũng đúng với các mã không tuyến tính có lực lượng lớn hơn $$q^{k-1}$$). $$\square$$

Bây giờ ta có thể dễ dàng giải các bài toán 28 và 29.

**Bài toán 28.** Trên bàn cờ $$k$$-phân $$n$$ chiều đặt $$k^m + 1$$ con xe. Chứng minh rằng tìm được hai con xe mà tọa độ của chúng khác nhau ở không quá $$n - m$$ vị trí. Nói riêng, nếu $$m = n - 1$$ thì tồn tại hai con xe ăn nhau.

**Bài toán 29.** Nếu $$k$$ là lũy thừa của số nguyên tố và $$n > m + 1$$ thì trong bài toán 28, có thể đặt $$k^{m+1}$$ con xe sao cho tọa độ của hai con xe bất kỳ khác nhau ở không quá $$n - m$$ vị trí. Nói riêng, nếu $$m = n - 2$$ thì trên bàn cờ $$k$$-phân $$n$$ chiều có thể đặt $$k^{n-1}$$ sao cho chúng đôi một không ăn nhau. Với $$n = 2$$ điều này là hiển nhiên.

Với bài toán 30 ta đưa ra câu trả lời và lời giải.

**Bài toán 30.** Bạn đi vào một căn phòng, ở đó có một bàn cờ, trên đó có một số quân cờ. Người ta cho bạn biết tọa độ của một ô và giao nhiệm vụ cho bạn chuyển thông tin về ô này cho người bạn của bạn vừa vào phòng sau bạn. Ăn một quân cờ hay đặt một quân cờ vào ô trống được gọi là một nước đi. Sau khi vào phòng, bạn không có điều kiện để gặp người bạn và báo cho anh ấy bất cứ điều gì. Cho đến khi người bạn đến bàn cờ sẽ không thay đổi. Tuy nhiên trước khi vào phòng, các bạn có thể trao đổi và thỏa thuận về chiến thuật chung. Hỏi có thể dùng ít nhất bao nhiêu nước đi để giải quyết bài toán đặt ra?

*Trả lời:* Chỉ cần 1 nước đi.

*Gợi ý:* Tọa độ của các ô có thể "mã hóa" bằng các bộ nhị phân độ dài 6. Một cách đặt các quân cờ trên bàn cờ được xác định bởi bộ nhị phân độ dài 64. Hãy sử dụng ma trận kiểm tra mã tuyến tính $$[64, 58]$$, tức là mã Hamming, được mở rộng bằng cách thêm các tọa độ 0. Đó là ma trận nhị phân $$(6, 64)$$ mà tất cả các cột khác nhau (có thể xóa cột 0 từ nó và sử dụng ma trận $$(6, 63)$$ - ma trận kiểm tra của mã Hamming thông thường). Nếu nhân bộ nhị phân độ dài 64 với ma trận này, thay đổi nó ở một vị trí, có thể thu được một bộ bất kỳ. Bộ này có thể chọn sao cho nó "mã hóa" ô ta cần báo.

Và thêm một bài toán về chủ đề này:

**Bài toán 31 (Trang 121 [19]).** Một điệp viên được tung vào một quốc gia lạ, có thể liên lạc với trung tâm bằng cách sử dụng đài phát thanh địa phương, hàng ngày phát một thông điệp dài 255 bit. Điệp viên có thể tiếp cận được với bản tin trước khi nó được phát lên sóng, nhưng anh ta chỉ có quyền sửa nhiều nhất một trong các bit. Hỏi hàng ngày điệp viên có thể chuyển bao nhiêu bit thông tin về cho Trung tâm? (Tất nhiên điệp viên có thể thỏa thuận với Trung tâm về phương pháp mã hóa và giải mã trước đó.)

### 7. Định lý Zarankevic và giải mã

*(Lời đề từ trích dẫn Richard Tierney miêu tả cảm giác khi mở ngẫu nhiên một cuốn sách và nhận ra nó chứa đầy những ý tưởng táo bạo nhất).*

Mã $$C$$ với độ dài khối $$n$$ được gọi là $$(e, l)$$-giải được kiểu danh sách nếu như với mọi từ $$y$$ độ dài $$n$$ trong hình cầu $$B(y, e)$$ bán kính $$e$$ với tâm tại $$y$$ (trong mê-tric Hamming) có không quá $$l$$ từ mã, tức là $$\lvert B(y, e) \cap C \rvert \le l$$. Sudan và Gurusvami[^35] ([18]) chứng minh[^36] được định lý sau:

**Định lý 5.** Mọi mã $$(n, k, d)$$ đều $$(e, n(d - e))$$ giải được kiểu danh sách với $$e < n - \sqrt{n(n - d)}$$. Nói riêng, mọi mã $$RS(n, k)_q$$ đều $$(e, n(d - e))$$ giải được kiểu danh sách với

$$e < n - \sqrt{n(k - 1)}.$$

*Lời giải.* Hiển nhiên là

$$n - d = \sqrt{n - d} \cdot \sqrt{n - d} < \sqrt{n(n - d)}, \quad n - \sqrt{n(n - d)} > \frac{d}{2},$$

bởi vì $$n - \frac{d}{2} = \frac{n + n - d}{2} > \sqrt{n(n - d)}$$. Theo bất đẳng thức trung bình cộng, trung bình nhân định lý sẽ được suy ra từ định lý Zarankevic, được phát biểu dưới dạng bài toán 6.

Giả sử $$c_j \in B(y, e) \cap C$$ với $$j \le m$$, là tất cả các từ khóa nằm trong hình cầu $$B(y, e)$$ trong đó $$y = (y_1, \dots, y_n)$$ là một từ bất kỳ độ dài $$n$$ trong bảng chữ cái mã. Cần chứng minh rằng

$$m \le n(d - e).$$

Định nghĩa ma trận $$A$$ kích thước $$(n, m)$$ gồm 0 và 1 sao cho $$a_{ij} = 1$$, hay là $$y_i = c_{j,i}$$ trong đó $$c_{j,i}$$ là tọa độ thứ $$i$$ của véc-tơ $$c_j$$. Vì với mọi $$j_1, j_2$$ theo định nghĩa của khoảng cách mã nhỏ nhất $$d(c_{j_1}, c_{j_2}) \ge d$$ nên số các tọa độ trùng nhau của các véc-tơ này không quá $$n - d$$, do đó trong các cột thứ $$j_1$$ và $$j_2$$ của ma trận $$A$$ có không quá $$n - d$$ số 1 chung. Nghĩa là ma trận không chứa ma trận con kích thước $$(n - d + 1, 2)$$ gồm toàn số 1. Do đó, số số 1 trong ma trận này, gọi là $$k$$, theo định lý Zarankevic, sẽ thỏa mãn bất đẳng thức

$$n \cdot \frac{\frac{k}{n}\left(\frac{k}{n} - 1\right)}{2} \le \frac{m(m - 1)(n - d)}{2},$$

từ đó $$k(k - n) \le nm(m - 1)(n - d)$$.

Các từ $$y, c_j$$ trùng nhau ở không ít hơn $$t = n - e > \sqrt{n(n - d)}$$ vị trí, bởi vì theo điều kiện $$d(c_j, y) \le e$$, do đó trong mỗi cột của ma trận $$A$$ có không ít hơn $$t$$ số 1, từ đó suy ra $$k \ge mt$$. Ta luôn có thể giả sử $$k > n$$, vì nếu không thì

$$m < \sqrt{\frac{n}{n - d}} < \sqrt{n} \le n(d - e).$$

Do đó

$$mt(mt - n) \le k(k - n) \le m(m - 1)n(n - d).$$

Từ đó

$$m^2 t^2 - mnt \le m(m - 1)n(n - d).$$

Nghĩa là

$$m^2 (t^2 - n(n - d)) \le mn(t - n + d),$$

$$m \le \frac{n(t - n + d)}{t^2 - n(n - d)} \le n(t - n + d) = n(d - e) < n^2.$$

Định lý được chứng minh. $$\square$$

### 8. Mã hóa theo bảng chữ cái

*(Lời đề từ trích từ Scarlett Thomas trong tác phẩm "The End of Mr. Y", nói về việc nhận ra những con số và trật tự ẩn giấu bên cạnh các chữ cái).*

Lý thuyết mã hóa là một lĩnh vực rộng, có mối quan hệ chặt chẽ với đại số, lý thuyết số, tổ hợp, lý thuyết đồ thị, lý thuyết xác suất, lý thuyết thông tin. Nó không chỉ dừng lại ở lý thuyết mã sửa sai. Một trong những nhánh của nó là mã hóa theo bảng chữ cái. Nó không được dùng với mục đích sửa lỗi, mà ví dụ đến nén văn bản[^37], và trong quá khứ còn được dùng để làm mật mã[^38]. Mã có tên gọi là mã genetic[^39] cũng có thể coi là một sơ đồ mã theo bảng chữ cái.

Các bài toán 32, 33, 34 liên quan đến lĩnh vực này.

**Bài toán 32 (Moscow 1962, Vòng 2).** Cho $$2^n$$ dãy hữu hạn các số 0 và 1, trong đó không có dãy nào là phần đầu của một dãy khác. Chứng minh rằng tổng chiều dài của các dãy này không nhỏ hơn $$n \cdot 2^n$$.

**Bài toán 33.** Trong cây gia phả của Đại công tước Riurik, không một ai trong các hậu duệ của ông có quá $$k$$ con trai. Trong ngày sinh nhật đại công tước có tất cả $$n$$ con cháu tụ tập và tính tổng chiều dài các nhánh cây gia phả của mình. Chứng minh tổng này không nhỏ hơn $$n \cdot \log_k n$$.

**Bài toán 34 (Olympic sinh viên khoa Toán-Cơ).** Trong danh sách gồm $$n$$ từ, tạo thành từ các chữ cái của bảng chữ cái gồm $$k$$ chữ cái, không có một từ nào là phần đầu của một từ khác, số từ có độ dài cho trước $$l$$, với $$l = 1, 2, \dots, m$$ bằng $$n_l$$. Chứng minh rằng

$$\frac{n_1}{k} + \cdots + \frac{n_m}{k^m} \le 1,$$

dấu bằng có thể xảy ra[^40].

Trong bài toán 32 thực chất đã nói về độ dài trung bình của từ mã sơ cấp khi mã hóa bảng chữ cái gồm $$n$$ chữ cái bằng bảng chữ cái gồm hai chữ cái. Quy trình mã hóa các từ trong bảng chữ cái gồm $$n$$ chữ cái đã cho, ví dụ bằng các từ nhị phân, được thực hiện bằng cách thay mỗi chữ cái của bảng chữ cái này bằng một từ mã nhị phân. Nếu như không có từ mã nào là phần đầu của một từ khóa khác, thì cách mã hóa được gọi là tiền tố. Điều kiện đối với các từ khóa này cho phép dễ dàng giải mã[^41]. Trong bài toán 32 thực chất ta cần tìm mã tiền tố với độ dài trung bình của từ mã sơ cấp nhỏ nhất.

Bài toán này có thể giải được trong một tình huống tổng quát hơn — khi chữ cái của bảng chữ cái đã cho được cho tương ứng với các số $$p_i > 0$$, sao cho $$p_1 + \cdots + p_n = 1$$ ($$p_i$$ là xác suất xuất hiện chữ cái này), còn để mã hóa ta dùng bảng chữ cái $$k$$-phân. Khi đó độ dài trung bình của từ mã sơ cấp sẽ bằng

$$l_c = p_1 l_1 + \cdots + p_n l_n,$$

trong đó $$l_i$$ là độ dài từ mã. Đối với độ dài trung bình này Shannon thu được đánh giá sau:

**Định lý 6.** Ta có bất đẳng thức $$l_c \ge H_k(p_1, \dots, p_n)$$, trong đó

$$H_k(p_1, \dots, p_n) = -(p_1 \log_k p_1 + \cdots + p_n \log_k p_n),$$

là entropy Shannon.

Phép chứng minh sẽ xuất hiện sau một chút, còn bây giờ trước hết ta chỉ ra mối liên hệ giữa mã tiền tố ở bảng chữ cái $$k$$-phân và cây $$k$$-phân có gốc. Cây $$k$$-phân có gốc là cây định hướng mà ở trong đó từ gốc (là đỉnh duy nhất của bậc 0) và từ một đỉnh trong bất kỳ của lớp $$i$$ xuất phát không quá $$k$$ cạnh hướng tới đỉnh lớp $$i + 1$$.

Bằng quy nạp theo thứ tự của lớp ta dễ dàng chứng minh được rằng số đỉnh ở bậc $$i$$ không quá $$k^i$$. Theo định nghĩa, ở mỗi đỉnh, trừ gốc, chỉ có duy nhất một cạnh vào. Các đỉnh mà từ đó không có cạnh đi nào, được gọi là lá[^42]. Với mỗi lá tồn tại duy nhất một đường đi nối từ gốc đến nó. Số cạnh trong đường đi này ta ký hiệu là $$l_i$$, trong đó $$i$$ là thứ tự của lá (trong một cách đánh số bất kỳ). Nếu như với mọi đỉnh trong ta cho tương ứng các cạnh đi ra từ nó các số khác nhau (nhãn) từ tập hợp (bảng chữ cái) $$A_k = \{0, 1, \dots, k - 1\}$$, thì một đường đi từ gốc đến lá $$i$$ có thể cho tương ứng với một từ $$w_i$$ trong bảng chữ cái $$A_k$$ bằng cách ghi ra tất cả các nhãn của các cạnh trên đường đi này, bắt đầu từ cạnh xuất phát từ gốc. Tập hợp các từ $$w_i$$ thu được sẽ tạo thành bộ các từ mã sơ cấp của sơ đồ mã hóa theo bảng chữ cái, xác định bởi cây đã cho. Hiển nhiên là sơ đồ này tiền tố.

Điều ngược lại cũng đúng, cụ thể là, theo một sơ đồ mã hóa theo bảng chữ cái tiền tố bất kỳ có thể xây dựng cây có gốc, mà bằng cách làm ở trên sẽ cho tương ứng với đúng sơ đồ mã hóa theo bảng chữ cái tiền tố đã cho. Cách chứng minh chặt chẽ khẳng định này có thể thực hiện bằng quy nạp và chúng tôi dành lại cho bạn đọc như một bài toán. Do có mối liên hệ giữa mã tiền tố và cây, các khẳng định về mã tiền tố có thể phát biểu lại như các khẳng định về cây. Vì vậy từ định lý 6 không chỉ suy ra các đánh giá cho bài toán 32, mà còn bài toán 33 (được coi là mở rộng của bài toán 32). Còn bài toán 34 có thể coi là hệ quả của định lý 7.

**Định lý 7 (Bất đẳng thức Kraft[^43]).** Giả sử trong cây $$k$$-phân có gốc độ dài tất cả các đường đi từ gốc đến các lá bằng $$l_i$$, $$i = 1, \dots, n$$. Khi đó ta có bất đẳng thức

$$k^{-l_1} + k^{-l_2} + \cdots + k^{-l_n} \le 1.$$

*Lời giải.* Ta tưởng tượng rằng từ mỗi lá $$i$$, như là từ gốc, mọc thêm một nhánh có dạng một cây $$k$$-phân đầy đủ chiều cao $$l - l_i$$, trong đó $$l = \max_i l_i$$ (ta gọi cây $$k$$-phân là đầy đủ chiều cao $$h$$, nếu như từ mỗi đỉnh trong có đúng $$k$$ cạnh ra, còn các lá tạo thành lớp thứ $$h$$). Khi đó nhánh này sẽ có $$k^{l - l_i}$$ lá, và tất cả các lá của cây đã "nở hoa" tạo thành lớp thứ $$l$$ của cây mới. Tất cả các lá sẽ bằng

$$k^{l - l_1} + k^{l - l_2} + \cdots + k^{l - l_n} \le k^l,$$

vì ở lớp thứ $$l$$ có không quá $$k^l$$ lá. Bây giờ ta chỉ cần chia hai vế cho $$k^l$$ là xong. $$\square$$

Bây giờ ta đã có thể chứng minh định lý 6. Sử dụng tính chất là với hàm số $$\log_k x$$ với hằng số $$K$$ thích hợp sẽ có bất đẳng thức $$\log_k x \le K(x - 1)$$, có ý nghĩa hình học đơn giản: Đồ thị của hàm số này (ngoại trừ điểm tiếp xúc) sẽ nằm dưới tiếp tuyến của nó kẻ tại điểm $$(x = 1, y = 0)$$. Thay vào bất đẳng thức này $$x = \frac{k^{-l_i}}{p_i}$$, ta thu được

$$-l_i + \log_k\left(\frac{1}{p_i}\right) \le K\left(\frac{k^{-l_i}}{p_i} - 1\right),$$

Từ đó

$$l_i \ge K\left(1 - \frac{k^{-l_i}}{p_i}\right) + \log_k\left(\frac{1}{p_i}\right).$$

Tiếp theo

$$p_i l_i \ge K(p_i - k^{-l_i}) + p_i \log_k\left(\frac{1}{p_i}\right).$$

Cộng các bất đẳng thức này lại, ta được

$$\begin{aligned}
p_1 l_1 + \cdots + p_n l_n &\ge K(p_1 + \cdots + p_n - k^{-l_1} - \cdots - k^{-l_n}) + p_1 \log_k\left(\frac{1}{p_1}\right) + \cdots + p_n \log_k\left(\frac{1}{p_n}\right) \\
&= K(1 - k^{-l_1} - \cdots - k^{-l_n}) + H_k(p_1, \dots, p_n) \\
&\ge H_k(p_1, \dots, p_n),
\end{aligned}$$

theo định lý 7. Như vậy, định lý 6 được chứng minh.

---

### Ghi chú

[^33]: Irving Reed (1923–2012) và Gustav Solomon (1930–1996) — các chuyên gia người Mỹ về lý thuyết mã hóa.
[^34]: Richard Collom Singleton (1928–2007) — chuyên gia người Mỹ về lý thuyết mã hóa.
[^35]: Madhu Sudan (sinh năm 1966) và Venkatesan Gurusvami (sinh năm 1976) là chuyên gia người Mỹ gốc Ấn về tin học.
[^36]: Thực chất họ đã chứng minh điều mạnh hơn nhiều, cụ thể họ đã đề xuất một thuật toán liệt kê danh sách tất cả các từ có khoảng cách không vượt quá $$e$$ của một từ mã bất kỳ.
[^37]: Có lẽ với mục đích này thì bảng chữ cái của Morse là ví dụ đầu tiên. Bảng chữ cái Morse là một sơ đồ mã hóa theo bảng chữ cái, tuy nhiên nó không tiền tố và không có tính chất giải mã duy nhất.
[^38]: Ví dụ mật mã thay thế, mật mã Polybia, mật mã Bacon có thể coi là các sơ đồ mã hóa theo bảng chữ cái.
[^39]: Cho tương ứng các axit amin 3 trong 4 chữ cái $$A, G, S, T$$.
[^40]: Bài toán này được đề xuất ở một cuộc thi olympic vào những năm 1980, khi chưa có khóa học cũng như sách giáo khoa về toán rời rạc.
[^41]: Tất nhiên, thay vì sử dụng mã tiền tố ta có thể sử dụng mã hậu tố, trong đó không có từ mã sơ cấp nào là đoạn cuối của một từ mã khác. Một điều khác không quá hiển nhiên là tồn tại mã không tiền tố, không hậu tố nhưng vẫn thỏa mãn tính chất giải mã duy nhất.
[^42]: Người ta cũng sử dụng thuật ngữ "đỉnh treo".
[^43]: Bất đẳng thức này nhưng dành cho mã bất kỳ với tính chất giải mã duy nhất có phép chứng minh phức tạp hơn và gọi là bất đẳng thức McMillan.

### Tài liệu

1. Берлекэмп Э. Р. Алгебраическая теория кодирования. М.: Мир, 1971.
2. Васильев Н. Б., Егоров А. А. Задачи Всесоюзных математических олимпиад. М.: Наука, 1988.
3. Гальперин Г. А., Толпыго А. К. Московские математические олимпиады. М.: Просвещение, 1986.
4. Гашков С. Б. Разностные множества, конечные геометрии, матрицы Заранкевича и экстремальные графы // Математическое просвещение. Сер. 3. Вып. 21. М.: МЦНМО, 2017. С. 145–185.
5. Гашков С. Б. Графы-расширители и их применения в теории кодирования // Математическое просвещение. Сер. 3. Вып. 13. М.: МЦНМО, 2009. С. 104–126.
6. Левенштейн В. И. Элементы теории кодирования // Дискретная математика и математическая кибернетика. Т. 1. М.: Наука, 1974.
7. Мак-Вильямс Ф. Дж., Слоэн Н. Дж. А. Теория кодов, исправляющих ошибки. М.: Связь, 1979.
8. Прасолов В. В. и др. Московские математические олимпиады 1935–1957 гг. М.: МЦНМО, 2010. Коды и олимпиады 173.
9. Прасолов В. В. и др. Московские математические олимпиады 1958–1967 гг. М.: МЦНМО, 2013.
10. Бегунц А. В. и др. Московские математические олимпиады 1981–1992 гг. М.: МЦНМО, 2017.
11. Фёдоров Р. М. и др. Московские математические олимпиады 1993–2005 гг. 3-е изд. М.: МЦНМО, 2017.
12. Садовничий В. А., Григорьян А. А., Конягин С. В. Задачи студенческих математических олимпиад. М.: МГУ, 1987.
13. Сидельников В. М. Теория кодирования. М.: Физматлит, 2008.
14. Таранников Ю. В. Комбинаторные свойства дискретных структур и приложения к криптологии. М.: МЦНМО, 2011.
15. Фейеш Тот Л. Расположения на плоскости, на сфере и в пространстве. М.: Физматгиз, 1958.
16. Холл М. Комбинаторика. М.: Мир, 1970.
17. Чашкин А. В. Дискретная математика. М.: Академия, 2012.
18. Guruswami V., Sudan M. Improved decoding of Reed – Solomon and algebraicgeometric codes // IEEE Trans. Inform. Theory. 1999. Vol. 45. P. 1757–1767.
19. Winkler P. Mathematical puzzles: a connoisseur's collection. Natick, USA: Taylor and Francis Inc., 2004.
