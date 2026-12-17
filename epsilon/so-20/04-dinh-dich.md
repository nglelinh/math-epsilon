---
layout: epsilon_article
issue_slug: "so-20"
slug: "04-dinh-dich"
section: "Toán học thường thức"
title: "Đỉnh dịch?"
author: "Nguyễn Lê Anh"
pages: "14–17"
year: 2021
lang: vi
permalink: /epsilon/so-20/dinh-dich/
---

*Nguyễn Lê Anh*

## Giới thiệu

Trong hơn một năm qua, thầy Nguyễn Lê Anh luôn đưa ra các dự đoán trước và rất chính xác về tình hình Covid-19 trên thế giới cũng như ở Việt Nam. Vậy làm thế nào để có thể dự đoán chính xác trong điều kiện thiếu thốn thông tin và mọi thứ còn quá mới như vậy? Trong số Epsilon 20 này, chúng tôi trân trọng giới thiệu với độc giả bài viết phổ thông của thầy Lê Anh cách thức hình thành dự đoán, trong đó quan trọng nhất chính là việc hình thành tư duy của dự đoán này.

Phần đông mọi người tin theo lập luận không có đỉnh dịch vì "thả con virus ra lại bùng phát tiếp".

Trước hết nói về đỉnh dịch. Cần phải có một định nghĩa về đỉnh dịch trước khi nói nó ở đâu. Đỉnh dịch không hẳn là thời điểm có nhiều ca nhiễm nhất trong ngày, nó là cực đại của một đường cong dự báo. Vậy khi chưa có đường cong dự báo mà nói tới đỉnh dịch thì chỉ là loại "lang băm". Vậy có hay không một đường cong dự báo?

Vào thời điểm của đợt dịch đầu tiên, gần như mọi người đều đã quên, khi ấy tất cả đều rất hoang mang, và không một ai nghĩ tới việc dịch sẽ kết thúc. Tôi thì không. Tôi không tin các thông tin trên các phương tiện thông tin đại chúng. Tôi lần tìm những bài báo khoa học. Khi ấy còn có rất ít báo cũng như hầu như trên khắp thế giới chưa có ai được coi là chuyên gia. Tôi bắt đầu từ việc phân tích các dữ liệu của đợt dịch Vũ Hán. Tôi cần phải biết là có hay không dịch ở Vũ Hán. Tôi suy nghĩ mãi và nhận thấy, Trung Quốc phong tỏa toàn bộ Vũ Hán. Vậy cái gì chứng minh là Trung Quốc đang phong tỏa Vũ Hán hay không? Khi ấy tôi đang nghiên cứu về nguồn gốc bụi ở Hà Nội. Tôi chợt nhận ra bụi từ các tỉnh quẩn về Hà Nội rất nhiều. Tiếp theo tôi nhận ra một lượng lớn bụi từ đâu tới và chiếm ở tầng cao. Tôi lặng lẽ theo dõi bụi từ Trung Quốc ngay từ tháng 10 năm 2019. Đứng trước câu hỏi, "Có đúng là Trung Quốc đang phong tỏa Vũ Hán hay không?" tôi lặng lẽ đi kiểm tra tình trạng ô nhiễm ở khu vực này. Tôi giật mình khi thấy một vùng rộng tới 1000km quanh Vũ Hán không có bụi mịn trong nhiều ngày. Vậy đúng là các hoạt động sản xuất đang bị đóng băng. Tôi hiểu là dịch Corona là có thật. Tôi đi tìm các bài báo. Hầu như không có bài báo nào vào thời điểm Vũ Hán đang có dịch. Tôi tìm được giải mã gen của con Corona, khoảng 30kb. Tôi định đi phân tích cơ chế hoạt động của nó, nhưng khi ước tính thời gian để làm việc này lên tới 2 năm. Thế là tôi quyết định thôi và chuyển sang làm mô hình kiểu như vật lý. Lúc ấy tôi chưa hề biết gì về sự tồn tại của cái gọi là hệ phương trình dịch tễ.

Tôi suy nghĩ cơ thể sẽ phải tự khỏi sau một số ngày. Sau khi cho Excel tính thô thì thấy dịch tuy có tăng nhanh nhưng sẽ kết thúc rất nhanh. Vậy là có đỉnh dịch, và không nhất thiết là cả cộng đồng bị lây nhiễm hết. Tôi còn nhớ có những trận cháy rừng mà vẫn có rất nhiều cây không bị cháy, vậy dịch bệnh cũng thế. Tôi lập trình mô phỏng dựa theo phân tích quá trình lây nhiễm theo quan hệ công việc, quan hệ gia đình, và quan hệ ngẫu nhiên. Kết quả là tôi nhận ra đồ thị của nó na ná như đồ thị lây nhiễm của SAR. Tôi cho rằng tính toán chỉ cần đúng $$10\%$$ là tốt lắm, vậy nên tôi đi tìm công thức ốp vào được dạng đồ thị do máy tính ra. Có một điều nhiều bạn không biết, khoa học không phải là nói ra những câu tù mù. Phần quan trọng nhất của một lý thuyết khoa học là làm thế nào đơn giản hóa được sự phức tạp mà vẫn bảo đảm được độ chính xác cần thiết. Nếu các bạn mô tả dịch bệnh thông qua 100 tham số thì cái ấy khó có thể được coi là khoa học. Tôi mô tả sự lây nhiễm chính xác tới mức $$10\%$$ mà chỉ cần 2 thông số. Vậy tôi tin là mình đang nắm được bản chất của vấn đề. Tôi cần phải tìm 2 tham số dựa trên các dữ liệu thực tế. Chắc chắn không thể có mô hình nào tính ra được đồ thị lây nhiễm, bởi họ cần quá nhiều tham số, và các tham số ấy là do họ "phịa" ra. Các dữ liệu tự nó không đúng do thời điểm bị nhiễm bệnh không thật sự rõ ràng. Như thế tôi càng tin là các mô hình không phải là của tôi đều không dùng được. Tôi có dạng đường cong và tôi chỉ việc ốp nó để lấy thông số. Và tôi đã làm được điều ấy. Có điều tôi phải có đủ dữ liệu.

Vậy tôi cần bao nhiêu dữ liệu? Do dữ liệu rất không rõ ràng nên tôi phải có một vài tuần dữ liệu. Tôi cũng đã có thể tìm cách giải phương trình dịch tễ. Trên thế giới nhiều người đi giải phương trình này. SIR[^1] là sự chi li hóa phương trình Volter về cá. Nó là hệ phương trình có các tham số là hằng số. Có thể dùng phương pháp số để giải phương trình này. Để giải phương trình này thì chỉ cần thay đạo hàm bằng sai phân từ hiện tại tới quá khứ. Tuy nhiên như thế thì sai số tích lũy sẽ lớn. Người ta thay đạo hàm bằng sai phân nhưng lấy từ tương lai trở lại. Vậy là phải giải hệ phương trình tuyến tính ma trận thưa. Muốn đạt được độ chính xác cao hơn người ta phải dùng công thức xấp xỉ đạo hàm tốt hơn. Nói như vậy để bạn nào thích thì tự mà làm chứ đừng bấm bấm mấy cái trình có sẵn. Tuy nhiên, việc giải được hệ phương trình SIR chính xác chỉ là một trò vui toán học, thực tế cần cái khác.

Chúng ta muốn biết dịch thực sự sẽ thế nào? Như tôi đã nói tôi cảm thấy họ đường cong 2 tham số của tôi là đủ tốt, vậy tôi cho là nó phải là nghiệm của SIR. Tuy nhiên SIR thì không có lời giải giải tích đơn giản, vậy thì làm thế nào? Vấn đề là ở chỗ muốn SIR nhận cái họ hàm của tôi là nghiệm thì cần 2 yếu tố. Yếu tố thứ nhất các hệ số của SIR không phải là hằng số. Cái này thì không sao, miễn nó gần như là hằng số là ổn. Yếu tố thứ hai là lời giải chỉ cần gần với họ nghiệm của tôi là được. Vậy là ổn. Họ hàm của tôi chỉ cần 2 tham số nhưng lại là nghiệm gần đúng của SIR. Tôi còn cần phải đưa ra lý giải vì sao lại chỉ cần 2 tham số. Tôi suy nghĩ mãi và phát hiện ra một điều, tôi cần phải biết thực trạng của bệnh dịch trong tương lai thực chứ không phải là mô hình giả định. Rõ ràng là dịch phụ thuộc nhiều vào các sự kiện và các phản ứng của chính quyền. Phản ứng của chính quyền thì tôi chưa thể biết. Tôi cũng chưa thể biết người dân Việt Nam này họ nghĩ ra ... những trò ma mãnh gì. Tuy nhiên tôi chợt nhận ra là con người chỉ có thể làm chủ khi anh ta còn chưa bị đe dọa trước cái chết. Đứng trước nỗi sợ hãi của cái chết ai cũng như ai, phải tuân thủ theo các quy luật nhất định nào đấy. Tôi gọi nó là văn hóa. Văn hóa là các nguyên lý định hướng tư duy của một cộng đồng dân cư. Chức năng lớn nhất của văn hóa là duy trì sự tồn tại. Vậy là tôi chạm vào mô hình văn hóa. Ở đây là văn hóa giao tiếp. Văn hóa thì thay đổi rất ít, ngay cả hệ thống lãnh đạo cũng xuất hiện trên nền văn hóa dân tộc, vậy thì tôi không cần phải biết chính quyền sẽ ra các sắc lệnh gì, tôi chỉ cần có một mô hình về sự lây nhiễm. Tôi cho rằng có một khoảng giãn cách xã hội mà theo đó nếu lớn hơn thì nền kinh tế sẽ suy sụp, và nếu nhỏ hơn thì dịch bệnh sẽ bùng phát. Rõ ràng là một khi khoảng giãn cách ở một khu vực nào đó mà nhỏ thì dịch bùng phát. Khi ấy chính quyền phải tìm cách làm cho khoảng giãn cách lớn thêm ra. Tôi lập mô hình game với sự tấn công làm giảm độ giãn cách và thời gian phản ứng để làm cho nó quay trở lại độ giãn cách ban đầu. Với độ giãn cách này thì xác suất lây nhiễm không bù lại được với xác suất virus bị chết do kháng thể của người sinh ra. Dịch vì thế phải hết. Vậy là tôi đi đến mô hình game, giống như bóng đá và nhận thấy dạng hàm của tôi mô tả đủ tốt trận đấu.

**Định lý (Nguyễn Lê Anh).** *Hàm phân bố số ca nhiễm mới từng ngày và số bệnh nhân đang nhiễm xấp xỉ dạng "Hàm số mũ mà số mũ là đa thức bậc 2 theo căn của thời gian".*

Xét hệ phương trình Kermack & McKendrick

$$\begin{aligned}
\frac{dS}{dt} &= -\alpha S I \\
\frac{dI}{dt} &= \alpha S I - \beta I \\
\frac{dR}{dt} &= \beta I
\end{aligned}$$

$$S$$ là số những người có thể bị nhiễm bệnh, $$I$$ là những bệnh nhân đang bị nhiễm, và $$R$$ là số bệnh nhân hoặc tử vong, hoặc đã hồi phục (không bị nhiễm lại). Trên thực tế $$\alpha$$ và $$\beta$$ không phải là hằng số.

Chọn $$I = c e^{-\frac{(\varphi(t) - a)^2}{b}}$$

$$-c e^{-\frac{(\varphi(t) - a)^2}{b}} 2 \frac{\varphi(t) - a}{b} \varphi'(t) = \alpha S I - \beta I = c e^{-\frac{(\varphi(t) - a)^2}{b}} (\alpha S - \beta)$$

$$2\varphi(t)\varphi'(t) - 2a\varphi'(t) = -b\alpha S + \beta b$$

$$\begin{cases} 2\varphi(t)\varphi'(t) = \beta b \\ 2a\varphi'(t) = b\alpha S \end{cases}$$

$$\begin{cases} (\varphi(t)^2)' = \beta b \Rightarrow \varphi(t) = \sqrt{\beta b t + \gamma} \\ S = \dfrac{\beta a}{\alpha \varphi(t)} \Rightarrow S = \dfrac{a\beta}{\alpha} \dfrac{1}{\sqrt{\beta b t + \gamma}} \end{cases}$$

Như vậy $$I = c e^{-\frac{(\sqrt{\beta b t + \gamma} - a)^2}{b}}$$

$$S = S_0 + \int_0^t \frac{-a\beta}{\sqrt{\beta b t + \gamma}} c e^{-\frac{(\sqrt{\beta b t + \gamma} - a)^2}{b}} \, dt = S_0 - \frac{2ac}{b} \int_0^{\sqrt{\beta b t + \gamma}} e^{-\frac{(\tau - a)^2}{b}} \, d\tau$$

$$\alpha = \frac{a\beta}{\sqrt{\beta b t + \gamma}\left(S_0 - \dfrac{2ac}{b}\displaystyle\int_0^{\sqrt{\beta b t + \gamma}} e^{-\frac{(\tau - a)^2}{b}} \, d\tau\right)}$$

$$\frac{dS}{dt} = -\alpha S I = \frac{-ac\beta}{\sqrt{\beta b t + \gamma}} e^{-\frac{(\sqrt{\beta b t + \gamma} - a)^2}{b}} \approx -2ac\beta\left(a - \sqrt{a^2 - 1}\right) e^{-\frac{(\sqrt{\beta b t + \gamma} - \sqrt{a^2 - 1})^2}{b}}$$

$$\frac{dS}{dt} \approx -c\beta e^{-\frac{(\sqrt{\beta b t + \gamma} - \sqrt{a^2 - 1})^2}{b}}$$

![Dự báo tình hình dịch vào ngày 13 tháng 8 năm 2021](/public/epsilon/so-20/figures/fig04-1.svg)

Như thế các bạn có trình độ lùn đừng nghĩ là mọi thứ được tự do. Bất luận cái gì có trong thực tế cũng chịu sự ràng buộc nhất định. Và cũng chính vì vậy mà đường cong phản ánh được sự diễn biến thực của dịch.

---

[^1]: SIR (Susceptible – Infectious – Recovered) là một mô hình toán học thường được dùng trong dịch tễ học.
