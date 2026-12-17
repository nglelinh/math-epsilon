---
layout: epsilon_article
issue_slug: "so-18"
slug: "11-cau-chuyen-ve-mot-bat-dang-thuc"
section: "Toán học & Olympic"
title: "Câu chuyện về một bất đẳng thức"
author: "Trần Nam Dũng"
pages: "86–89"
year: 2020
lang: vi
permalink: /epsilon/so-18/cau-chuyen-ve-mot-bat-dang-thuc/
---

*Trần Nam Dũng (Đại học KHTN, ĐHQG thành phố Hồ Chí Minh)*

Mới đây, tôi nhận được một tin nhắn qua Facebook với nội dung như sau:

> Em thưa thầy, thầy cho em hỏi là những kiến thức mình được học trong quá trình ôn thi đội tuyển quốc gia liệu có ích gì sau này không ạ, nghĩa là liệu sau này lên đại học mình có dùng những cái đó không hay là mình học chỉ vì đam mê hoặc chỉ để thi quốc gia thôi ạ? Tại em có hỏi một số anh chị đi trước ở Đại học Bách khoa thì các anh chị có nói mấy kiến thức toán cổ điển sau này lên đại học không còn dùng lại nữa. Nhưng mà em cảm thấy khó mà chấp nhận như thế được ạ, chả lẽ mình mất công học bục mặt học cao siêu như thế chỉ để kiếm giải quốc gia mà sau này chả để làm gì ạ?

Nhận thấy đây là một vấn đề quan trọng, không chỉ với bạn học sinh ấy mà còn với rất nhiều bạn đang vất vả ôn luyện để thi học sinh giỏi quốc gia, tôi ghi lại đây câu chuyện của chúng tôi:

> Có chứ. Toán là một sự tiếp nối mà. Anh chị nói thế là thiếu hiểu biết.
>
> Liệu thầy có thể nói cụ thể hơn một chút được không ạ?
>
> Toán học ở trên đại học cũng lại là đại số, giải tích, số học, tổ hợp, hình học mà. Tùy chuyên ngành sẽ học khác nhau. Tại em thú thật là em cảm thấy rất khó mà có động lực học nếu nghĩ những thứ mình học sẽ không giúp ích được gì sau này ý ạ. Vậy có phải những thứ như phương trình hàm, các định lý cơ bản của số học sau này mình sẽ tiếp tục đào sâu thêm đúng không ạ? Hiển nhiên. Định lý Trung Hoa về số dư, định lý Euler, đồng dư... ứng dụng ầm ầm. Rồi các định lý cơ bản của giải tích, rồi hình học giải tích...
>
> Dạ em cảm ơn thầy ạ. Em nghĩ là em có thêm động lực để học hành chăm chỉ rồi ạ. Okie. Theo dõi Facebook thầy sẽ có bài kỹ hơn về vấn đề này.

Thật tình cờ, sau đó tôi lên Facebook thì thấy có bài của Lê Quang Nẫm, học trò cũ thời PTNK, nay là giáo sư toán ở Indiana, mở đầu bằng câu đố rất thú vị và một bất đẳng thức khá sơ cấp. Và trong phần giải đố thì thật bất ngờ là những kết quả nền tảng của Gårding và Chern. Nẫm dẫn dắt quá tốt nên việc của tôi chỉ là chép lại và đăng ở đây.

**Tên Bất Đẳng Thức là gì?**

Cuối tuần, cuối tháng, cuối hè, bạn nào rảnh suy nghĩ các câu hỏi liên quan bài toán Bất Đẳng Thức sau nhé.

**Bài toán.** Gọi $$G$$ là tập hợp các bộ bốn số $$(x, y, z, w)$$ sao cho:

$$x + y + z + w > 0,$$

$$xy + xz + xw + yz + yw + zw > 0,$$

$$xyz + xyw + xzw + yzw > 0.$$

Xét hai bộ $$(x, y, z, w)$$ và $$(a, b, c, d)$$ thuộc $$G$$. Chứng minh rằng:

$$(ayw + azw + ayz + bxz + bxw + cyw + cxy + cxw + dxy + dxz + dyz)^3 \ge 27(xyz + xyw + xzw + yzw)^2 (abc + abd + acd + bcd).$$

*(Lưu ý: trong tổng ở vế trái có 12 số hạng khi thay lần lượt từng biến $$x, y, z, w$$ bằng $$a, b, c, d$$ vào $$xyz + xyw + xzw + yzw$$, bao gồm cả $$bzw$$.)*

Các câu hỏi là:
1. Bất đẳng thức trên do ai chứng minh lần đầu tiên?
2. Nó được xuất bản ở đâu?
3. Ảnh hưởng của nó như thế nào trong toán học?

## 1. Bất đẳng thức Gårding, Tạp chí Toán Đại học Indiana, và Chern

Lars Gårding (1919–2014) hoàn thành luận án về lý thuyết biểu diễn nhóm năm 1944 dưới sự hướng dẫn của Marcel Riesz.

Sau khi viết vài công trình liên quan đến luận án, Gårding chuyển sang nghiên cứu phương trình đạo hàm riêng hyperbolic mà phương trình truyền sóng là một ví dụ. Một học trò xuất chúng của Gårding là Lars Hörmander (1931–2012), chủ nhân của giải Fields năm 1962. Gårding được mời báo cáo toàn thể tại Đại hội Toán học Thế giới năm 1958.

Năm 1959, Gårding có gửi đến tạp chí toán học của Đại học Indiana, *Indiana University Mathematics Journal* (IUMJ)[^1] (lúc đó còn mang tên *Journal of Mathematics and Mechanics*, trang web hiện tại: `https://www.iumj.indiana.edu`) một bài báo ngắn về một bất đẳng thức cho các đa thức hyperbolic.

Thành viên ban biên tập xử lí bài của Gårding lúc đó là nhà hình học lừng danh Shiing-Shen Chern (1911–2004). Lúc đó Chern đang làm việc cho Đại học Chicago. Chắc thấy bài của Gårding hay quá nên Chern dùng ngay kết quả của Gårding để chứng minh tính duy nhất của các siêu mặt lồi trong nhiều chiều mà trước đây năm 1938 Aleksandrov–Fenchel–Jessen chỉ chứng minh được trong hai chiều. Cuối cùng bài của Gårding được nhận vào IUMJ. Kết quả là:

1. Hai bài của Gårding và Chern cùng xuất hiện trong cùng một số của IUMJ.
2. Bài của Chern (trang 947–955) ở trước bài của Gårding (trang 957–965).
3. Chern trích dẫn bài của Gårding; Gårding có nói về việc Chern dùng kết quả của mình nhưng không trích dẫn.

Chúng ta có thể đối chiếu toàn văn hai bài báo liên quan tại [1], [2].

Bất đẳng thức của Gårding và đa thức hyperbolic là những công cụ cơ bản trong nhiều ngành toán học, từ Giải tích, Phương trình Đạo hàm riêng, Lý thuyết tối ưu, Hình học lồi, Tổ hợp,... Chúng ta có thể xem vài trích dẫn tiêu biểu trong Google Scholar:

- `https://scholar.google.com/scholar?hl=en&as_sdt=0%2C15&q=hyperbolic+polynomials&oq=hyperbolic+pol`
- `https://scholar.google.com/scholar?cites=16253416580996898076&as_sdt=800005&sciodt=0,15`

Bài mới nhất của Felipe Rincón, Cynthia Vinzant và Josephine Yu (đều là các cựu IMO/Putnam) dùng đa thức hyperbolic [3]. Bài cũ hơn dùng bất đẳng thức Gårding [4].

Một trường hợp cụ thể của đa thức hyperbolic là đa thức đối xứng $$P_m$$ bậc $$m$$ của $$n$$ biến số $$x = (x_1, \dots, x_n)$$:

$$P_1(x) = x_1 + x_2 + \dots + x_n,$$

$$P_2(x) = x_1 x_2 + x_1 x_3 + \dots + x_1 x_n + x_2 x_3 + \dots + x_2 x_n + \dots + x_{n-1} x_n,$$

$$\dots$$

$$P_n(x) = x_1 x_2 \dots x_n.$$

Chúng ta cố định $$n$$ (trong phần mở đầu, $$n = 4$$, $$m = 3$$):

Gọi $$G_m$$ là tập các bộ $$n$$ số $$x = (x_1, \dots, x_n)$$ sao cho giá trị của $$P_1, \dots, P_m$$ tại $$x$$ đều dương. Có thể thấy rằng khi $$m > 1$$, có rất nhiều bộ số $$x = (x_1, \dots, x_n)$$ trong $$G_m$$ với nhiều số $$x_i$$ âm.

Ta có thể "trộn" $$y = (y_1, \dots, y_n)$$ vào $$P_m(x_1, \dots, x_n)$$ như sau: Với mỗi $$i = 1, 2, \dots, n$$, ta thay $$y_i$$ vào vị trí của $$x_i$$ trong $$P_m(x_1, \dots, x_n)$$ (các biến khác giữ nguyên nhưng xoá các số hạng không chứa $$x_i$$). Sau cùng cộng hết lại, ta được một biểu thức $$Q_m(y, x)$$.

Dễ thấy $$Q_m(x, x) = m P_m(x)$$. Nếu bạn nào biết đạo hàm riêng phần thì có thể thấy $$Q_m(y, x)$$ bằng tổng theo $$i$$ từ $$1$$ tới $$n$$ của các tích ($$y_i$$ nhân với đạo hàm riêng phần của $$P_m$$ theo biến $$x_i$$).

Bất đẳng thức của Gårding phát biểu:

Nếu $$x, y$$ là hai bộ số trong $$G_m$$ thì ta luôn có

$$(Q_m(y, x))^m \ge m^m P_m(y) (P_m(x))^{m-1}.$$

Dấu đẳng thức xảy ra khi và chỉ khi có một số dương $$c$$ sao cho $$y = cx$$, tức là $$y_i = c x_i$$ với mọi $$i$$.

Cách chứng minh là dùng tính lõm của hàm số $$(P_m)^{1/m}$$ trên $$G_m$$. Chi tiết có trong bài báo trên Acta của Caffarelli–Nirenberg–Spruck, trang 269, [5].

## Tài liệu tham khảo

- [1] `http://www.iumj.indiana.edu/IUMJ/FULLTEXT/1959/8/58060`
- [2] `http://www.iumj.indiana.edu/IUMJ/FULLTEXT/1959/8/58061`
- [3] `https://arxiv.org/pdf/1907.08545.pdf`
- [4] `https://arxiv.org/pdf/1212.6696.pdf`
- [5] `https://projecteuclid.org/download/pdf_1/euclid.acta/1485890403`

[^1]: `https://en.wikipedia.org/wiki/Indiana_University_Mathematics_Journal`
