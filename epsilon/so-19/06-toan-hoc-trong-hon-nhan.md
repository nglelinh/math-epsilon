---
layout: epsilon_article
issue_slug: "so-19"
slug: "06-toan-hoc-trong-hon-nhan"
section: "Toán học ứng dụng"
title: "Toán học trong hôn nhân"
author: "Nguyễn Hùng Sơn"
pages: "30–34"
year: 2021
lang: vi
permalink: /epsilon/so-19/toan-hoc-trong-hon-nhan/
---

*Nguyễn Hùng Sơn*

*Tháng 2, 2021*

> **Tóm tắt.** Khi nào là thời điểm tốt nhất để đưa ra quyết định hôn nhân với người mình yêu? Liệu người yêu hiện tại của bạn có phải là người bạn sẽ dành phần đời còn lại của mình không? Phải chia tay bao nhiêu mối tình mới tạo được mối quan hệ ổn định? Có lẽ nhiều người đang hoặc sẽ đặt những câu hỏi như vậy. Thật khó tin rằng toán học và thuật toán cũng có thể giúp chúng ta trong những suy nghĩ lãng mạn và những tình huống khó xử của trái tim. Tất cả phụ thuộc vào việc xác định thời điểm bạn nên ngừng tìm kiếm và đưa ra quyết định, và đó là vấn đề chúng ta có thể lập được mô hình toán học.

Trong chuyên mục *Trò chơi toán học* của Martin Gardner trên tạp chí *Scientific American* số tháng 2 năm 1960, xuất hiện một bài toán mà ngày nay giới toán học gọi nó là *bài toán tuyển chọn thư ký*, hoặc ngắn gọn là *bài toán thư ký*. Bài toán này được phát biểu như sau:

> *Giám đốc một công ty đăng thông báo tuyển dụng vị trí thư ký giám đốc. Có $$N$$ ứng viên vượt qua được vòng sơ khảo và sẽ được giám đốc trực tiếp phỏng vấn. Sau khi phỏng vấn mỗi ứng viên, nhà tuyển dụng có hai lựa chọn: hoặc nhận ứng viên đó vào làm thư ký và kết thúc việc tìm kiếm, hoặc từ chối và mời ứng viên tiếp theo. Giả sử rằng do nhu cầu của thị trường lao động nên khi đã quyết định thì không thể thay đổi được nữa. Vậy nếu muốn chọn được ứng viên có năng lực tốt nhất cho công việc thì khi nào là thời điểm tối ưu để kết thúc quá trình tuyển dụng?*

Theo trực giác, chúng ta thấy rằng không nên đưa ra quyết định quá sớm (có nhiều khả năng là chúng ta chưa gặp được ứng viên tốt nhất), hoặc trì hoãn quá lâu (ứng viên tốt nhất có thể bị từ chối một cách vội vàng từ trước đó). Câu trả lời cho bài toán này là thời điểm lợi nhất để tìm kiếm ứng viên phù hợp là sau khi đã phỏng vấn khoảng $$0{,}368$$ ứng viên. Đầu tiên chúng ta hãy tìm hiểu từ đâu có con số này?

Giả sử các ứng viên được sắp xếp vào phỏng vấn một cách ngẫu nhiên theo thứ tự từ $$1$$ đến $$N$$. Bạn đọc có thể thấy rằng chiến lược tối ưu cho bài toán thư ký là chia quá trình tuyển dụng thành hai giai đoạn:

- **Giai đoạn 1** là tìm hiểu năng lực chung của các ứng viên: chúng ta sẽ loại $$r$$ ứng viên đầu tiên và coi quá trình phỏng vấn $$r$$ ứng viên đó như một quá trình tích lũy thông tin. Tất nhiên $$1 \le r \le N$$.
- **Ở giai đoạn 2** chúng ta sẽ chọn ứng viên đầu tiên có năng lực tốt hơn tất cả các ứng viên ở nhóm $$r$$ ứng viên đầu tiên.

![Ví dụ của thuật toán tuyển dụng thư ký với N = 10 và r = 3](/public/epsilon/so-19/figures/fig06-1.svg)

*Hình 2: Ví dụ của thuật toán tuyển dụng thư ký với $$N = 10$$ và $$r = 3$$.*

Hình 2 cho ta thấy minh họa của thuật toán trên. Câu hỏi là hãy tìm giá trị của $$r$$ (hoặc tỉ lệ $$\frac{r}{N}$$ khi $$N \to \infty$$) sao cho xác suất chọn được ứng viên giỏi nhất là cao nhất.

Chúng ta thấy rằng số ứng viên còn lại ở giai đoạn 2 là $$N - r$$. Chúng ta hãy giả sử rằng ứng viên giỏi nhất xếp ở vị trí thứ $$n + 1$$. Rõ ràng nếu $$n + 1 \le r$$ thì ta không thể chọn được ứng viên giỏi nhất. Hình vẽ dưới đây minh họa trường hợp khi $$n + 1 > r$$.

![Minh họa trường hợp n + 1 > r](/public/epsilon/so-19/figures/fig06-2.svg)

Để chọn được ứng viên thứ $$n + 1$$ thì điều kiện sau đây phải thỏa mãn: ứng viên giỏi nhất trong nhóm $$\{1, \dots, r\}$$ cũng là ứng viên giỏi nhất trong nhóm $$\{1, \dots, n\}$$. Điều kiện này đảm bảo để quá trình phỏng vấn kéo dài đến ứng viên thứ $$n + 1$$ và tất nhiên ứng viên giỏi nhất này sẽ được chọn, và xác suất để xảy ra điều kiện này là $$\frac{r}{n}$$. Chúng ta sẽ ký hiệu xác suất chọn được ứng viên giỏi nhất khi ứng viên này được xếp ở vị trí $$n + 1$$ là $$P(S \mid n + 1)$$. Ta có

$$P(S \mid n + 1) = \begin{cases} 0, & \text{nếu } n + 1 \le r \\ \dfrac{r}{n}, & \text{nếu } n + 1 > r \end{cases}$$

Giả sử rằng xác suất để ứng viên giỏi nhất có thể được sắp xếp ở mỗi vị trí là như nhau và bằng $$\frac{1}{N}$$. Sử dụng công thức tính xác suất toàn phần ta có thể tính xác suất chọn được ứng viên giỏi nhất là:

$$P(S) = \sum_{n+1=1}^{N} \frac{1}{N} \cdot P(S \mid n + 1) = \frac{1}{N} \left( \frac{r}{r} + \frac{r}{r+1} + \cdots + \frac{r}{N-1} \right)$$

Ta thấy rằng các giá trị của $$P(S)$$ là một chuỗi số phụ thuộc vào chỉ số $$r$$. Khi $$N$$ là số không quá lớn, chúng ta có thể tính giá trị của $$P(S)$$ lần lượt với $$r = 1, 2, \dots, N - 1$$ và tìm $$r$$ sao cho $$P(S)$$ là lớn nhất. Ở Hình 3 ta thấy khi $$N = 11$$, xác suất $$P(S)$$ đạt giá trị lớn nhất khi $$r = 4$$, còn nếu $$N = 30$$ thì $$P(S)$$ có giá trị lớn nhất khi $$r = 11$$.

![Xác suất chọn được ứng viên giỏi nhất P(S) với N = 11 và N = 30](/public/epsilon/so-19/figures/fig06-3.svg)

*Hình 3: Xác suất chọn được ứng viên giỏi nhất $$P(S)$$ với $$N = 11$$ (hình bên trái) và $$N = 30$$ (hình bên phải).*

Khi $$N$$ là số tương đối lớn, xác suất $$P(S)$$ có thể tính xấp xỉ như sau:

$$\begin{aligned}
P(S) &= \frac{1}{N} \left( \frac{r}{r} + \frac{r}{r+1} + \cdots + \frac{r}{N-1} \right) = \frac{1}{N} \sum_{n=r}^{N-1} \frac{r}{n} \\
&\approx \frac{r}{N} \int_{r}^{N} \frac{1}{n} \, dn = -\frac{r}{N} \cdot \ln\left(\frac{r}{N}\right)
\end{aligned}$$

với $$\ln$$ là ký hiệu logarit tự nhiên. Nếu đặt $$x = \frac{r}{N}$$ thì bài toán tuyển chọn thư ký được đưa về bài toán tìm giá trị lớn nhất của hàm số $$f(x) = -x \ln(x)$$ với $$x \in (0, 1]$$.

Để tìm giá trị lớn nhất của hàm số trên ta cần tính đạo hàm:

$$f'(x) = (-x \cdot \ln(x))' = -1 \cdot \ln(x) - x \cdot x^{-1} = -\ln(x) - 1$$

Ta thấy rằng $$f'(x) = 0$$ khi và chỉ khi $$\ln(x) = -1$$, tức là $$x = e^{-1}$$. Hơn nữa $$f'(x) > 0$$ với $$x \in (0, e^{-1})$$ và $$f'(x) < 0$$ với $$x \in (e^{-1}, 1)$$. Từ đó suy ra hàm $$f(x)$$ đạt giá trị lớn nhất khi $$x = e^{-1} = \frac{1}{e} \approx 0{,}368$$.

![Đồ thị hàm số y = -x ln(x)](/public/epsilon/so-19/figures/fig06-4.svg)

*Hình 4: Đồ thị hàm số $$y = -x \ln(x)$$.*

Các phép tính trên cho thấy để xác suất tuyển dụng được thư ký giỏi nhất, ở giai đoạn 1, giám đốc công ty cần phải phỏng vấn $$0{,}368$$ số lượng các ứng viên. Và lúc đó xác suất tuyển chọn được ứng viên giỏi nhất sẽ là $$-e^{-1} \cdot \ln(e^{-1}) = e^{-1}$$ tức là cũng bằng khoảng $$0{,}368$$. Một số phân số có giá trị gần $$e^{-1}$$ là: $$\frac{3}{8}, \frac{4}{11}, \frac{7}{19}, \frac{10}{27}$$ hoặc $$\frac{11}{30}$$.

Có rất nhiều phiên bản khác nhau của bài toán thư ký. Ví dụ kết quả sẽ khác nếu chúng ta có thể liên hệ lại với những ứng viên đã bị từ chối lúc ban đầu hoặc nếu chúng ta hài lòng với ứng viên giỏi nhất hoặc gần như giỏi nhất. Điều đáng chú ý là bài toán này cũng có thể được xem xét ở khía cạnh thời gian chứ không chỉ là định lượng. Ví dụ: nếu việc tuyển dụng cho vị trí thư ký diễn ra đúng một tháng và chúng ta không biết sẽ nhận được bao nhiêu CV, nhóm thử nghiệm tối ưu sẽ là $$0{,}368 \cdot 30 \approx 11$$ ngày đầu tiên, mà không phụ thuộc vào số lượng các cuộc phỏng vấn. Sau đó, chúng ta nên tuyển dụng ứng viên đầu tiên giỏi hơn những người từ nhóm thử nghiệm.

Cũng nhờ sự đơn giản của mô hình và lời giải rõ ràng, bài toán thư ký được sử dụng rộng rãi trong nhiều tình huống trong khoa học cũng như trong cuộc sống hàng ngày. Toán học gợi ý rằng ta nên tuân theo quy tắc $$0{,}368$$ khi muốn thuê một căn hộ ở một thành phố lạ, nơi chúng ta không nắm được giá của thị trường bất động sản. Nếu chúng ta đang tìm kiếm một căn hộ để thuê, thì nên đặt ra một giới hạn, ví dụ: có 11 căn hộ tiềm năng thú vị, thì 4 căn hộ đầu tiên ($$4/11 \approx 0{,}364$$) nên được coi là bước kiểm tra ban đầu của thị trường bất động sản. Tương tự vấn đề về hẹn hò hoặc hôn nhân cũng có thể đưa về bài toán thư ký. Các trang web hẹn hò đôi khi giống như một cuộc phỏng vấn xin việc. Chúng ta thường cố gắng chọn đối tượng "hợp nhất" hoặc "tốt nhất" trong số các thành viên của trang web hẹn hò. Quy trình phải tương tự: xác định số lượng cuộc hẹn hò mà ta có thể quan tâm, coi khoảng $$37\%$$ số cuộc hẹn đầu tiên là giai đoạn thu thập thông tin và chọn người đầu tiên tốt hơn các ứng viên từ nhóm thử nghiệm làm người yêu.

Đối với những quyết định nghiêm túc hơn, chẳng hạn như kết hôn và ổn định cuộc sống, chúng ta cũng có thể áp dụng bài toán thư ký. Lưu ý rằng chúng ta thường không thể ước tính có bao nhiêu đối tác tiềm năng mà chúng ta sẽ gặp trong cuộc đời. Trong trường hợp này, tốt hơn là nên xét yếu tố thời gian. Vì lý do sinh học và pháp lý, thời điểm nên lập gia đình cho nữ là từ 18 đến 35 tuổi. Như vậy chúng ta có tổng cộng $$35 - 18 = 17$$ năm để thu thập thông tin và quyết định ổn định cuộc sống. Từ những suy luận như ở trên, chúng ta đã biết rằng $$0{,}368 \cdot 17 \approx 6$$ năm đầu tiên chỉ nên dành cho việc thu thập dữ liệu. Vào thời điểm khoảng $$18 + 6 = 24$$ tuổi, sẽ đến lúc chúng ta cần sẵn sàng để đưa ra quyết định cuối cùng.

Bài toán thư ký cũng đã được các chuyên gia tâm lý học khảo sát trên các tình nguyện viên. Họ muốn kiểm tra xem nếu xử sự một cách trực giác, con người có đưa ra quyết định dựa theo quy tắc $$0{,}368$$ hay không. Kết quả khảo sát cho thấy con người chúng ta thường thiếu kiên nhẫn và đưa ra quyết định quá nhanh, chỉ sau khi quan sát khoảng $$31\%$$ số khả năng có thể. Ví dụ: khi chúng ta đang tìm một quán cà phê trong một chuyến du lịch. Lựa chọn quá sớm một tách cappuccino có thể khiến chúng ta trả tiền đắt hơn, trong khi một quán cà phê rẻ hơn nằm ngay gần đó. Nếu trả giá đắt cho một ly cà phê không phải là một bi kịch, thì quyết định bán nhà hoặc hôn nhân được đưa ra quá sớm có thể có hậu quả nặng nề.

Xin bạn đọc lưu ý rằng các ý kiến ở trên chỉ là những câu chuyện thú vị của ứng dụng toán học trong cuộc sống. Mô hình trình bày ở trên đã được đơn giản hóa rất nhiều và không xét rất nhiều yếu tố và các tình huống đặc biệt của cuộc sống con người. Và cuối cùng xin nhắc lại với các bạn đọc câu nói nổi tiếng của đại văn hào Mark Twain: "Có 3 loại dối trá: dối trá, dối trá đáng nguyền rủa và xác suất thống kê". Tất nhiên ý ở đây không phải nói về môn khoa học xác suất thống kê là dối trá mà muốn nói rằng người ta thường vô tình, hoặc cố tình sử dụng các mô hình thống kê để đưa ra các kết luận không chính xác.

Bạn đọc có thể tìm hiểu thêm về các thuật toán khác cũng như các ứng dụng trong quyển sách của Brian Christian và Tom Griffiths [2].

## Tài liệu

- [1] Gardner, M.: *Scientific American* (February/March 1960).
- [2] Brian Christian, Tom Griffiths. *Algorithms to Live By: The Computer Science of Human Decisions*. 2016.
