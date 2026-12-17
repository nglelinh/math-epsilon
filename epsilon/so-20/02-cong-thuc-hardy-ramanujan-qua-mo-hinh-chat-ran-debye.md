---
layout: epsilon_article
issue_slug: "so-20"
slug: "02-cong-thuc-hardy-ramanujan-qua-mo-hinh-chat-ran-debye"
section: "Toán học thường thức"
title: "Công thức Hardy - Ramanujan qua mô hình chất rắn Debye"
author: "Đàm Thanh Sơn"
pages: "5–8"
year: 2021
lang: vi
permalink: /epsilon/so-20/cong-thuc-hardy-ramanujan-qua-mo-hinh-chat-ran-debye/
---

*Đàm Thanh Sơn (Chicago, Mỹ)*

Bạn nào đã xem cuốn phim *The Man Who Knew Infinity* chắc sẽ nhớ một công thức đóng vai trò rất quan trọng trong phim: Công thức về hàm phân hoạch số nguyên, được Hardy và Ramanujan tìm ra năm 1918. Hàm phân hoạch $$p(n)$$ định nghĩa rất đơn giản. Lấy ví dụ số $$4$$; số này có thể biểu diễn bằng $$5$$ cách khác nhau thành tổng các số nguyên:

$$\begin{aligned}
4 &= 4 \\
4 &= 3 + 1 \\
4 &= 2 + 2 \\
4 &= 2 + 1 + 1 \\
4 &= 1 + 1 + 1 + 1
\end{aligned}$$

Như vậy $$p(4) = 5$$. Tương tự $$p(5) = 7$$, $$p(10) = 42$$. Nhưng khi $$n$$ tăng cao thì $$p(n)$$ tăng lên rất nhanh, ví dụ, $$p(200) = 3{.}972{.}999{.}029{.}388$$. Trong phim MacMahon tính con số này bằng tay, không rõ bằng phương pháp nào. Hardy và Ramanujan tìm ra công thức cho tiệm cận của $$p(n)$$ với $$n$$ lớn

$$p(n) \approx \frac{1}{4n\sqrt{3}} \exp\left(\pi \sqrt{\frac{2n}{3}}\right).$$

Nếu ta thay $$n = 200$$ vào công thức này thì ta sẽ tìm được $$p(200) = 4{,}10 \times 10^{12}$$, sai số $$3{,}2\%$$ so với kết quả chính xác. Khi $$n$$ càng lớn thì sai số này càng bé.

Có vẻ phương pháp mà Hardy và Ramanujan dùng để tìm được công thức này khá phức tạp. Trong bài này chúng ta sẽ dùng vật lý để tiếp cận công thức Hardy-Ramanujan. Tìm được toàn bộ tiệm cận của $$p(n)$$ thì hơi khó, ta sẽ chỉ nhắm vào phần quan trọng nhất, phần $$\exp$$ thôi. Nói cách khác, chúng ta sẽ chứng minh:

$$\ln p(n) \approx \pi \sqrt{\frac{2n}{3}}.$$

Để tìm được công thức này, chúng ta sẽ dùng một cách tiếp cận không chính quy. Ta sẽ dùng mô hình Debye của nhiệt dung của chất rắn. Công trình này của Debye được viết năm 1912; vài năm trước khi Hardy và Ramanujan công bố công thức cho $$p(n)$$. Có lẽ Hardy và Ramanujan không biết về công trình của Debye.

Trước Debye người ta đã biết định luật Petit-Dulon, theo đó nhiệt dung của một khối chất rắn là một hằng số không phụ thuộc vào nhiệt độ. Tuy nhiên thí nghiệm cho thấy định luật Petit-Dulon chỉ đúng ở nhiệt độ đủ cao, định luật này bị vi phạm ở nhiệt độ thấp. Einstein là người đầu tiên chỉ ra mối liên hệ giữa sự vi phạm định luật Petit-Dulon với cơ học lượng tử. Trong mô hình của Einstein, nhiệt dung là hằng số nếu nhiệt độ cao nhưng tiến tới $$0$$ khi nhiệt độ giảm tới $$0$$. Tuy nhiên trong mô hình của Einstein nhiệt dung tiến tới $$0$$ nhanh hơn so với đo được trong thực nghiệm. Năm 1912 Debye đưa ra mô hình giải thích được sự biến thiên của nhiệt dung của chất rắn. Cách tiếp cận của Debye hết sức mới mẻ. Debye không nhìn chất rắn như một tập hợp các nguyên tử, ông nhìn chất rắn là một khí tạo ra bởi các hạt phonon - lượng tử của sóng âm thanh. Trong mô hình Debye, các nguyên tử chỉ là cái nền cho các hạt phonon lan truyền.

Để liên hệ với công thức Hardy-Ramanujan ta chỉ cần xem xét một chất rắn 1 chiều. Để dễ tưởng tượng, ta sẽ xét một chiếc dây đàn, căng giữa hai điểm $$A$$ và $$B$$. Ta chọn trục $$x$$ của hệ toạ độ chạy theo đường thẳng nối hai điểm $$A$$ và $$B$$. Nếu độ dài dây đàn là $$L$$ thì tại $$A$$ ta chọn $$x = 0$$, tại $$B$$ ta chọn $$x = L$$.

Khi ta gẩy đàn sẽ có sóng lan truyền trên dây đàn. Sóng này coi như là âm thanh trong môi trường một chiều. Để cho đơn giản ta giả sử dây đàn chỉ dao động theo chiều $$y$$. Trạng thái của dây đàn tại một thời điểm nào đó được mô tả bởi hàm $$y = y(x)$$. Giả sử vận tốc lan truyền của sóng là $$v$$. Do hai đầu dây đàn bị đóng cứng, sóng trên dây đàn phải là sóng đứng, và biên độ của sóng biến thiên theo toạ độ và thời gian theo công thức

$$y = \sum_{k=1}^{\infty} A_k \cos(k\omega_1 t + \alpha_k) \sin\left(k\frac{\pi x}{L}\right).$$

Trong công thức trên $$\omega_1$$ là tần số cơ bản của dao động của dây đàn

$$\omega_1 = \frac{\pi v}{L},$$

và các hoạ ba (harmonic) cao hơn có tần số $$\omega_k = k\omega_1$$ với $$k = 2, 3, \dots$$

Bây giờ ta lượng tử hoá cái dây đàn. Mỗi tần số $$\omega_k$$ nay tương đương với một dao động tử điều hoà, và dây đàn là một tổ hợp các dao động tử điều hoà với tần số $$\omega_1, \omega_2$$, v.v. Các mức năng lượng của dao động tử điều hoà với tần số $$\omega$$ là $$\hbar\omega\left(n + \frac{1}{2}\right)$$.

![Ba tần số tự nhiên thấp nhất của dây đàn](/public/epsilon/so-20/figures/fig02-1.svg)

Như vậy để mô tả trạng thái lượng tử của dây đàn, ta cần một số vô hạn các số lượng tử $$n_1, n_2, \dots, n_k, \dots$$ trong đó $$n_k$$ là số lượng tử của dao động tử với tần số $$\omega_k = k\omega_1$$. Như vậy

$$E = E_0 + \sum_{k=1}^{\infty} \hbar k \omega_1 n_k,$$

trong đó $$E_0$$ là năng lượng của trạng thái cơ bản. Để đơn giản từ nay ta sẽ đo năng lượng của dây đàn từ $$E_0$$, tức là cho $$E_0 = 0$$.

Bây giờ có thể nhận ra một điều như sau:

*Có $$p(n)$$ trạng thái lượng tử của dây đàn với năng lượng $$n\hbar\omega_1$$.*

Đây chính là điểm liên hệ giữa vật lý và công thức Hardy-Ramanujan. Nghĩ một lúc các bạn sẽ thấy điều này hầu như là hiển nhiên. Ví dụ ở mức năng lượng $$4\hbar\omega_1$$ có năm trạng thái:

$$\begin{aligned}
n_4 &= 1, \; n_k = 0, k \neq 4 \\
n_3 &= n_1 = 1, \; n_k = 0, k \neq 1, 3 \\
n_2 &= 2, \; n_k = 0, k \neq 2 \\
n_2 &= 1, n_1 = 2, \; n_k = 0, k \neq 1, 2 \\
n_1 &= 4, \; n_k = 0, k \neq 1
\end{aligned}$$

Khi đã biết số trạng thái có năng lượng $$n\hbar\omega_1$$ bằng $$p(n)$$, ta kết luận $$\ln p(n)$$ chính là entropy khi năng lượng bằng $$n\hbar\omega_1$$, theo định nghĩa của entropy qua tập thống kê vi chính tắc (micro-canonical ensemble).

Nhưng trong vật lý thống kê, ta có thể dùng tập thống kê chính tắc (canonical ensemble) để tính entropy của dây đàn, thay vì dùng vi chính tắc. Bình thường tính toán dùng tập thống kê chính tắc bao giờ cũng đơn giản hơn là dùng tập vi chính tắc.

Một điểm làm đơn giản bài toán là khi nhiệt độ lớn hơn tần số dao động cơ bản, ta có thể bỏ qua hiệu ứng bề mặt của hai đầu dây đàn. Bây giờ dây đàn có thể coi là một chất khí phonon một chiều. Bài toán như vậy được đưa về dạng một chiều của bài toán mà Debye đã giải quyết năm 1912 khi ông tính được nhiệt dung của chất rắn ở nhiệt độ thấp.

Bạn có thể làm tiếp những tính toán còn lại nếu bạn nào đã học vật lý thống kê; coi như đây là bài tập cho bạn. Bạn có thể tính entropy trực tiếp, hoặc tính nhiệt dung rồi lấy tích phân để tìm entropy. Kết quả là mô hình Debye của chất rắn cho ta phần exponent của công thức Hardy-Ramanujan.

$$\ln p(n) \approx \pi \sqrt{\frac{2n}{3}}.$$

Cách tiếp cận vật lý cho công thức Hardy-Ramanujan trên đây có trong cuốn B. Zwiebach, *A First Course in String Theory*.
