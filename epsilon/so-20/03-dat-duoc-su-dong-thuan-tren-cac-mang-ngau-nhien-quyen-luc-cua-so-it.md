---
layout: epsilon_article
issue_slug: "so-20"
slug: "03-dat-duoc-su-dong-thuan-tren-cac-mang-ngau-nhien-quyen-luc-cua-so-it"
section: "Toán học thường thức"
title: "Đạt được sự đồng thuận trên các mạng ngẫu nhiên - Quyền lực của số ít"
author: "Vũ Hà Văn, Trần Hoàng Bảo Linh"
pages: "9–13"
year: 2021
lang: vi
permalink: /epsilon/so-20/dat-duoc-su-dong-thuan-tren-cac-mang-ngau-nhien-quyen-luc-cua-so-it/
---

*Vũ Hà Văn, Trần Hoàng Bảo Linh*

## Giới thiệu

Chiều 24/7, GS Vũ Hà Văn có bài báo cáo ở Viện nghiên cứu cao cấp về toán (VIASM) về một kết quả mới của anh và học trò là Trần Hoàng Bảo Linh. Do hội nghị được tổ chức dưới hình thức online nên tôi (Trần Nam Dũng) may mắn được nghe bài báo cáo này. Trong một tiếng đồng hồ, Vũ Hà Văn bằng một giọng nói dí dỏm, hài hước đã trình bày rất dễ hiểu về một vấn đề thú vị: Làm thế nào để đạt được sự đồng thuận. Nhận thấy rằng một chủ đề như vậy sẽ lôi cuốn các bạn trẻ yêu toán, tôi quyết định "dựng" lại bài nói chuyện của GS Văn theo trí nhớ và những ghi chép của mình.

Tôi cũng có liên hệ với Trần Hoàng Bảo Linh để xin lại bản nháp của bài báo, chủ yếu để không có những sai sót trong những công thức quan trọng.

Tiêu đề của bài viết này chính là tiêu đề của bài báo viết chung của Vũ Hà Văn và Trần Hoàng Bảo Linh, bài báo có phần tóm tắt như sau.

Một cộng đồng gồm $$n$$ cá thể chia thành hai phe, Đỏ và Xanh. Các cá nhân được kết nối bởi mạng xã hội, ảnh hưởng đến màu của họ. Mỗi người thay đổi màu mỗi ngày theo đa số hàng xóm của anh ấy/cô ấy. Đỏ (Xanh) thắng nếu mọi người trong cộng đồng trở thành Đỏ (Xanh) tại một thời điểm nào đó.

Chúng tôi nghiên cứu quá trình này khi mạng cơ sở là đồ thị Erdős–Rényi ngẫu nhiên $$G(n, p)$$. Với trạng thái ban đầu cân bằng ($$\frac{n}{2}$$ người trong mỗi phe), rõ ràng là mỗi màu sẽ chiến thắng với xác suất như nhau.

Nghiên cứu của chúng tôi cho thấy rằng đối với bất kỳ hằng số $$p$$ và $$\varepsilon$$ nào, tồn tại một hằng số $$c$$ sao cho nếu một phe có ít nhất $$\frac{n}{2} + c$$ cá thể ở trạng thái ban đầu, thì sau đó phe đó sẽ thắng với xác suất ít nhất là $$1 - \varepsilon$$. Điều đáng ngạc nhiên ở đây là $$c$$ không phụ thuộc vào $$n$$, dân số của cộng đồng. Khi $$p = \frac{1}{2}$$ và $$\varepsilon = 0{,}1$$, người ta có thể đặt $$c = 5$$, nghĩa là ban đầu một phe có $$\frac{n}{2} + 5$$ thành viên. Nói cách khác, một phe chỉ cần thêm 5 người để giành chiến thắng trong một cuộc bầu cử với tỷ lệ cược áp đảo. Chúng tôi cũng tổng quát hóa kết quả thành $$p = p_n = o(1)$$ trong một bài báo riêng.

## 1. Quy tắc đa số (Majority rule)

Xin giải thích quy tắc đa số qua ví dụ sau. Giả sử có $$n$$ người thuộc về hai phe Xanh và Đỏ mà ta sẽ ký hiệu là $$B$$ (Blue) và $$R$$ (Red). Những người quen nhau (có kết nối xã hội) được nối bởi một đoạn thẳng. Mỗi ngày, họ sẽ đổi màu theo quy tắc số đông: Nếu số hàng xóm của một người (những người quen) có số đông màu gì thì họ sẽ đổi theo màu đó. Nếu có sự cân bằng về màu trong số các hàng xóm thì họ vẫn giữ màu như cũ. Sự cập nhật được xảy ra đồng loạt.

Ta lấy ví dụ $$n = 6$$ và trạng thái ban đầu như sau thì các ngày tiếp theo, các cá thể sẽ đổi màu theo quy tắc đa số như hình minh họa:

![Ví dụ quy tắc đa số với n = 6](/public/epsilon/so-20/figures/fig03-1.svg)

và tiếp theo ta thấy sẽ có sự tuần hoàn.

Ta hoàn toàn có thể viết code để giả lập quá trình này cho một đồ thị bất kỳ và một cách phân chia màu bất kỳ. Trong bài báo của các tác giả có đường dẫn đến một giả lập như vậy.[^1]

## 2. Đồ thị ngẫu nhiên Erdős–Rényi

Trong lý thuyết đồ thị, mô hình Erdős–Rényi là một trong hai mô hình có liên quan chặt chẽ với nhau để tạo ra các đồ thị ngẫu nhiên hoặc sự phát triển của một mạng ngẫu nhiên. Chúng được đặt theo tên của các nhà toán học Hungary Paul Erdős và Alfréd Rényi, những người lần đầu tiên giới thiệu một trong các mô hình vào năm 1959; trong khi Edgar Gilbert đã giới thiệu mô hình kia cùng lúc và độc lập với Erdős và Rényi. Trong mô hình của Erdős và Rényi, tất cả các đồ thị trên một tập đỉnh cố định ($$n$$) với một số cạnh cố định đều có khả năng như nhau ($$p$$), trong mô hình được đưa ra bởi Gilbert, mỗi cạnh có một xác suất cố định tồn tại hoặc vắng mặt, độc lập với các cạnh khác. Các mô hình này có thể được sử dụng trong phương pháp xác suất để chứng minh sự tồn tại của các đồ thị thỏa mãn các thuộc tính khác nhau hoặc để cung cấp một định nghĩa chặt chẽ về ý nghĩa của một thuộc tính đối với hầu hết các đồ thị.

Có hai biến thể có mối quan hệ chặt chẽ với nhau của mô hình đồ thị ngẫu nhiên Erdős–Rényi.

![Một đồ thị được sinh bởi mô hình nhị thức của Erdős và Rényi (p = 0.01)](/public/epsilon/so-20/figures/fig03-2.svg)

Trong mô hình $$G(n, M)$$, một đồ thị được chọn ngẫu nhiên với xác suất bằng nhau từ tập hợp tất cả các đồ thị có $$n$$ và $$M$$ cạnh. Các đỉnh được coi là có nhãn, có nghĩa là các đồ thị thu được từ nhau bằng cách hoán vị các đỉnh được coi là khác biệt. Ví dụ, trong mô hình $$G(3, 2)$$, có ba đồ thị hai cạnh trên ba đỉnh có nhãn (một đồ thị cho mỗi lựa chọn của đỉnh giữa trong đường hai cạnh) và mỗi trong ba đồ thị này được bao gồm với xác suất $$\frac{1}{3}$$.

Trong mô hình $$G(n, p)$$, một đồ thị được xây dựng bằng cách kết nối các nút có nhãn một cách ngẫu nhiên. Mỗi cạnh được đưa vào biểu đồ với xác suất $$p$$, độc lập với mọi cạnh khác. Tương tự, xác suất để tạo ra mỗi đồ thị có $$n$$ đỉnh và $$M$$ cạnh là

$$p^M (1 - p)^{C_n^2 - M}.$$

Tham số $$p$$ trong mô hình này có thể được coi là một hàm trọng số, khi $$p$$ tăng từ 0 đến 1, mô hình ngày càng có nhiều khả năng bao gồm các đồ thị có nhiều cạnh và ngày càng ít có khả năng bao gồm các đồ thị có ít cạnh. Đặc biệt, trường hợp $$p = \frac{1}{2}$$ tương ứng với trường hợp tất cả $$2^{C_n^2}$$ đồ thị trên $$n$$ đỉnh được chọn với xác suất bằng nhau.

## 3. Quyền lực của số ít

Xét một đồ thị ngẫu nhiên $$G(n, p)$$. Nếu ban đầu hai phe có quân số bằng nhau ($$\frac{n}{2}$$ người mỗi phe) thì do tính đối xứng, xác suất để mỗi bên thắng sẽ bằng nhau và bằng $$q < \frac{1}{2}$$ (do còn khả năng hòa, tức quá trình sẽ dừng lại hoặc tuần hoàn mà không có bên nào áp đảo được bên kia).

Câu hỏi đặt ra là, một phe cần phải *"chiêu mộ"* ít nhất bao nhiêu người của phe kia (ví dụ có $$c$$ người của phe Xanh chuyển sang phe Đỏ) để đảm bảo giành thắng lợi (với xác suất cao, ví dụ $$90\%$$, hay $$1 - \varepsilon$$).

Một cách tự nhiên ta nghĩ rằng con số này sẽ là một hàm số phụ thuộc vào $$n$$, chẳng hạn là $$\sqrt{n}$$. Thế nhưng, rất ngạc nhiên là kết quả không phải như vậy. Số $$c$$ hóa ra không phụ thuộc vào $$n$$ mà chỉ phụ thuộc vào $$p$$ và $$\varepsilon$$.

**Định lý 1 (Quyền lực của số ít).** *Hãy xem xét quá trình (đa số) trên $$G\left(n, \frac{1}{2}\right)$$. Giả sử rằng phe Đỏ có ít nhất $$\frac{n}{2} + 5$$ đỉnh ở trạng thái ban đầu, trong đó $$n \geqslant 1000$$. Khi đó Đỏ thắng trận sau ngày thứ tư với xác suất ít nhất là $$90\%$$.*

Ý tưởng chứng minh định lý là quan sát điều gì sẽ xảy ra với phe Đỏ (phe đông hơn) sau ngày thứ nhất, rồi ngày thứ hai và các ngày tiếp sau.

Vào ngày thứ nhất, số lượng các hàng xóm Đỏ và Xanh của mỗi nút $$v$$ đều là đại lượng ngẫu nhiên nhị thức, có trung bình bằng $$\frac{n}{2} + c$$ và $$\frac{n}{2} - c$$ tương ứng. Định lý giới hạn trung tâm khi đó suy ra rằng phần lớn khối lượng của chúng tập trung trong một khoảng độ dài $$\Theta(\sqrt{n})$$ xung quanh kỳ vọng tương ứng của chúng. Một khoảng con có độ dài không đổi trong khoảng sẽ có khối lượng $$\Theta(n^{-\frac{1}{2}})$$. Do đó, người ta kỳ vọng rằng xác suất để số Đỏ vượt quá số Xanh (trong vùng lân cận cụ thể đó) là $$\frac{1}{2} + \Omega(n^{-\frac{1}{2}})$$. Vì vậy, chúng ta kỳ vọng rằng số nút Đỏ sau ngày đầu tiên là $$\frac{n}{2} + \Omega(\sqrt{n})$$. Các ý tưởng trực quan này sau đó đã được hiện thực hóa bằng các bổ đề khá kỹ thuật (Bổ đề 9 trong [1]).

Tiếp theo, chúng ta phân tích tình hình sau ngày đầu tiên. Rõ ràng, nếu người ta đổi màu sau ngày 1 và kiểm tra đồ thị, phân phối của nó không còn là $$G(n, p)$$. Do đó, chúng ta không thể áp dụng phương pháp tương tự trong việc chứng minh Bổ đề 9 cho những ngày sau đó. Thay vào đó, chúng ta sử dụng *"đối số thu hẹp"* lập luận rằng có khả năng phe Xanh sẽ đơn điệu thu hẹp lại thành rỗng, bất kể sự lựa chọn của các thành viên, do cấu trúc của $$G$$.

Cốt lõi của lập luận thu hẹp của chúng ta là bất đẳng thức Hoeffding, một kết quả cổ điển về tổng các biến ngẫu nhiên độc lập.

Vì là một bài báo cáo mang tính giới thiệu nên GS Văn không đi chi tiết vào các chứng minh kỹ thuật. Ông cũng thông báo rằng kết quả tổng quát cũng đã được Linh Trần và ông hoàn thành và trình bày trong một bài báo khác. Cuối buổi hội thảo, GS Văn đã cùng trao đổi về các biến thể cũng như các bài toán liên quan cùng các mô hình thực tế.

Các bạn đọc quan tâm có thể tìm hiểu thêm trong bài báo [1] dưới đây.

## Tài liệu tham khảo

[1] Linh Tran, Van Vu: *Reaching a consensus on random networks: A power of few*, `https://arxiv.org/abs/1911.10279`.

[2] `https://en.wikipedia.org/wiki/Erdos-Renyi_model`.

---

[^1]: `https://github.com/thbl2012/majority-dynamics-simulation`
