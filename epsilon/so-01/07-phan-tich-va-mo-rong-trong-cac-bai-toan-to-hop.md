---
layout: epsilon_article
issue_slug: "so-01"
slug: "07-phan-tich-va-mo-rong-trong-cac-bai-toan-to-hop"
section: "Tổ hợp"
title: "Phân tích và mở rộng trong các bài toán tổ hợp"
author: "Lê Phúc Lữ (Tp HCM)"
pages: "101–138"
year: 2015
lang: vi
permalink: /epsilon/so-01/phan-tich-va-mo-rong-trong-cac-bai-toan-to-hop/
---

## Tóm tắt

Như chúng ta đều biết, các bài toán tổ hợp đòi hỏi tư duy nhiều, nhất là tư duy trừu tượng, sáng tạo không theo lối mòn. Trong phòng thi có thời gian ít, áp lực cao, ít có thí sinh nào dám mạo hiểm làm tổ hợp khi các câu đại số, giải tích (thường có mô hình sẵn) vẫn chưa xong. Tuy nhiên, nói đi thì cũng phải nói lại, tổ hợp cũng như hình học và số học, bên cạnh các nội dung định tính thì vẫn có các câu định lượng. Chẳng hạn như xét riêng trong chủ đề hình phẳng, nếu bạn nào học hình chưa tốt nhưng lại sử dụng tốt các công cụ phụ trợ như đại số, lượng giác, tọa độ, ... vào bài toán thì chỉ cần một tí cố gắng nào đó để đưa bài toán định tính thuần túy về định lượng là coi như có thể tự tin xử lý được rất nhiều bài khó. Tuy nhiên, đó lại là một câu chuyện dài khác.

Đi vào vấn đề chính, chúng ta có thể thấy rằng tổ hợp cũng thế, bên cạnh các bài chứng minh đòi hỏi sử dụng các lập luận logic, các nguyên lý tổ hợp một cách bài bản thì vẫn có các bài định lượng như thế.

---

## 1. Phân tích để tìm lời giải

Trong phần này, chúng ta sẽ cùng xem xét một số bài toán liên quan đến cực trị rời rạc và thông qua các đánh giá với số nhỏ, trường hợp đặc biệt để cố gắng phát hiện ra quy luật rồi từ đó giải quyết được vấn đề. Chú ý rằng có một số bài chỉ nêu hướng xử lý chứ không đi sâu vào lời giải chi tiết.

**Bài toán 1.** Trên một bàn tròn, có $$n \geqslant 3$$ người ngồi. Biết rằng trong số họ, ai cũng luôn nói dối hoặc luôn nói thật và ngay lúc này, họ nói rằng: "Cả 2 người ngồi cạnh tôi đều là kẻ nói dối". Hỏi trên bàn có nhiều nhất và ít nhất bao nhiêu người nói dối?

**Lời giải.** Đây là một bài mình phát triển từ một câu đố vui dành cho học sinh Tiểu học trong trường hợp $$n = 5$$ (hoàn toàn có thể thử các trường hợp nhỏ).

Tất nhiên bài toán này không phải quá dễ dàng để nhìn vào là ra ngay, nhất là khi đòi hỏi phải xây dựng một cách bài bản. Chúng ta hãy thử với các trường hợp nhỏ để cố gắng tìm cách xử lý và có thể dễ dàng hình dung cách tiếp cận hơn.

- Với $$n = 3$$ thì $$\min = 2$$, $$\max = 2$$. (Chú ý rằng phủ định của với mọi là tồn tại!)
- Với $$n = 4$$ thì $$\min = 2$$, $$\max = 2$$.
- Với $$n = 5$$ thì $$\min = 3$$, $$\max = 3$$.

Các giá trị đầu thì lớn nhất và nhỏ nhất bằng nhau rồi, nhưng như thế thì đồng nghĩa với việc tồn tại duy nhất số lượng người nói dối trên bàn, có vẻ không hợp lý lắm, ta thử tiếp tục:

- Với $$n = 6$$ thì $$\min = 3$$, $$\max = 4$$.
- Với $$n = 7$$ thì $$\min = 4$$, $$\max = 4$$.
- Với $$n = 8$$ thì $$\min = 4$$, $$\max = 5$$.
- Với $$n = 9$$ thì $$\min = 5$$, $$\max = 6$$.
- Với $$n = 10$$ thì $$\min = 5$$, $$\max = 6$$.

Đến đây chắc các bạn có thể dễ dàng nhận ra quy luật của hai dãy $$\min$$ và $$\max$$. Với dãy $$\min$$ thì $$2, 2, 3, 3, 4, 4, 5, 5$$ rất dễ nhận ra. Tuy nhiên, phải mô tả được công thức tổng quát của nó chứ không thể dừng lại ở đó. Một kinh nghiệm cho thấy rằng khi sự thay đổi theo các cụm có độ dài 2 như thế thì 90% công thức có dạng phần nguyên của một hàm tuyến tính theo $$n$$ khi chia cho 2. Ta có thể làm chậm hơn một chút:

- Với $$n = 2k$$ thì $$\min = k$$.
- Với $$n = 2k - 1$$ thì $$\min = k$$.

Như thế, công thức có thể viết gộp lại là: $$\min = \left[\frac{n+1}{2}\right]$$.

Tương tự với dãy $$\max$$, ta đoán được $$\max = \left[\frac{2n}{3}\right]$$.

Như thế, đến đây, ta đã có được gì trong tay? Nếu viết hết nội dung ở trên vào thì có điểm nào chưa? Thật khó nói nhưng có lẽ muốn có điểm thì ta phải cố gắng thêm nữa. Có thể chứng minh các giá trị kia tốt nhất là điều không dễ nhưng trước mắt, việc xây dựng đã khá đơn giản.

Ta chỉ cần chia trường hợp ra và "bắt chước" theo cách đã làm với các số nhỏ. Chẳng hạn trường hợp $$n = 2k$$ thì cho những người nói dối thật ngồi xen kẽ là có được ngay kết quả. Đây cũng là một kinh nghiệm nữa khi xử lý dạng này. Khi chứng minh điều kiện đủ, tức là xây dựng cấu hình thỏa mãn thì phải chia từng trường hợp ra xét cho dễ. Nếu để nguyên công thức dạng phần nguyên thì rất khó, nhiều khi không xây dựng được.

Còn phần chứng minh điều kiện cần thì cũng tương đối nhẹ nhàng và có thể nói chính kết quả trên đã gợi ý cho phần này. Ta chỉ nêu nhận xét dưới đây là coi như xong:

1. Trong 2 người liên tiếp, phải có ít nhất một người nói dối.
2. Trong 3 người liên tiếp, phải có ít nhất một người nói thật.

Hai nhận xét này có vẻ rất hiển nhiên nhưng dễ nghĩ ra được hay không thì cũng tùy người. Tính khó dễ đến đây cũng không còn khách quan nữa khi mọi chuyện đã rõ ràng cả.

---

**Bài toán 2.** Tèo dùng $$n \geqslant 2$$ que diêm để xếp thành các con số như hình bên dưới:

![Các chữ số xếp bằng que diêm](/public/epsilon/so-01/figures/hinh-7-1-que-diem.svg)

Hỏi số lớn nhất và số nhỏ nhất mà Tèo có thể nhận được khi xếp các que diêm là bao nhiêu?

**Lời giải.** Ở bài này, ta chỉ cần dùng một ý tưởng tham lam (greedy strategy) đơn giản sau: số càng có nhiều chữ số thì càng lớn và có càng ít chữ số thì càng nhỏ. Nhờ đó mà trường hợp số lớn nhất, Tèo có thể dễ dàng thực hiện được như sau:

- Nếu $$n$$ chẵn thì xếp $$\frac{n}{2}$$ số $$1$$.
- Nếu $$n$$ lẻ thì xếp $$1$$ số $$7$$ ở đầu tiên và $$\frac{n-3}{2}$$ số $$1$$.

Rõ ràng cách xếp này cho nhiều chữ số nhất và hiển nhiên số tương ứng sẽ lớn nhất.

Tuy nhiên, trường hợp nhỏ nhất lại không đơn giản như vậy. Mình đã phải viết đến $$n$$ gần 30 mới dự đoán được quy luật. Còn lí do tại sao có sự khác nhau này giữa lớn nhất và nhỏ nhất thì dễ thôi, vì đặc điểm của số lượng các que diêm để xếp các số. Gọi $$f(n)$$ là số nhỏ nhất thu được. Ta thử liệt kê các kết quả xếp được bằng tay như sau:

$$f(2) = 1, \quad f(3) = 7, \quad f(4) = 4, \quad f(5) = 2, \quad f(6) = 0, \quad f(7) = 8, \quad f(8) = 10,$$

$$f(9) = 18, \quad f(10) = 22, \quad f(11) = 22, \quad f(12) = 28, \quad f(13) = 80, \quad f(14) = 88,$$

$$f(15) = 108, \quad f(16) = 188, \quad f(17) = 200, \quad f(18) = 208, \quad f(19) = 288, \quad f(20) = 688,$$

$$f(21) = 888, \quad f(22) = 1088, \quad f(23) = 1888, \quad f(24) = 2008.$$

Đến đây ta mới thấy được có một quy luật bắt đầu rõ ràng từ 14 và nó có chu kỳ 7. Việc chứng minh hầu như chỉ mang tính hình thức (quy nạp) vì kết quả trên đã quá cụ thể.

Chúng ta thử sức với một bài tương tự dưới đây để thấy rõ hơn ý nghĩa của việc liệt kê này:

**Bài toán 3.** Cho số nguyên dương $$n$$. Tìm số nguyên dương nhỏ nhất có $$n$$ chữ số và chia hết đồng thời cho $$2, 3, 5, 7$$.

**Lời giải.** Chú ý rằng số chia hết cho $$2, 3, 5, 7$$ thì chia hết cho $$210$$. Cũng bằng cách thử tương tự như trên, ta gọi $$f(n)$$ là số thỏa mãn ứng với $$n$$ cho trước thì có kết quả như sau:

$$f(1) = 0, \quad f(2) \text{ không tồn tại}, \quad f(3) = 210, \quad f(4) = 1050,$$

$$f(5) = 10080, \quad f(6) = 100170, \quad f(7) = 1000020, \quad f(8) = 10000200,$$

$$f(9) = 100000110, \quad f(10) = 1000000050.$$

Đến đây, ta thấy ngay đặc điểm của các số cần tìm là gồm 1 chữ số 1 ở hàng cao nhất, tiếp theo là một loạt số 0, số cuối cùng là 0 và các số hàng chục, hàng trăm sẽ thay đổi phù hợp để được số chia hết cho 7. Đến $$f(10)$$, ta thấy quy luật đã quy về giống $$f(4)$$. Lý do đơn giản là vì $$10^{k+6} - 10^k = 10^k (10^6 - 1) \;\vdots\; 7$$ với mọi $$k$$ nguyên dương, theo định lý Fermat nhỏ.

Như vậy, bằng việc xây dựng như trên và tính tuần hoàn của công thức, ta có thể dễ dàng hoàn tất bài toán.

Ta xét ví dụ tiếp theo, công thức phức tạp hơn nhiều:

**Bài toán 4.** Có một con thỏ ăn $$n$$ củ cà rốt trong một số ngày theo quy luật sau:

1. Ngày đầu tiên và ngày cuối cùng, nó phải ăn 1 củ cải.
2. Hai ngày liên tiếp nhau, con thỏ phải ăn số củ cải chênh lệch không quá 1.

Hỏi số ngày ít nhất mà con thỏ ăn hết số củ cải là bao nhiêu?

**Lời giải.** Mô tả của bài toán khá rõ ràng và việc xây dựng tương đối đơn giản, thậm chí là trong trường hợp $$n$$ khá lớn. Gọi $$f(n)$$ là số ngày ít nhất cần tìm, ta có dãy sau:

$$f(1) = 1, \quad f(2) = 2, \quad f(3) = 3, \quad f(4) = 3, \quad f(5) = 4, \quad f(6) = 4, \quad f(7) = 5,$$

$$f(8) = 5, \quad f(9) = 5, \quad f(10) = 6, \quad f(11) = 6, \quad f(12) = 6, \quad f(13) = 7,$$

$$f(14) = 7, \quad f(15) = 7, \quad f(16) = 7, \quad f(17) = 8, \quad f(18) = 8.$$

Quan sát quy luật của dãy số, ta thấy rằng:

- Giá trị của $$f$$ thay đổi tại các số có dạng $$k^2 + 1$$.
- Trong khoảng từ $$(k - 1)^2 + 1$$ đến $$k^2$$, giá trị của $$f$$ thay đổi một lần nữa tại điểm chính giữa.

Từ đó suy ra:

- Với $$(k - 1)^2 + (k - 1) + 1 \leqslant n \leqslant k^2$$ thì giá trị $$f(n) = 2k - 1$$.
- Với $$k^2 + 1 \leqslant n \leqslant k^2 + k$$ thì giá trị $$f(n) = 2k$$.

Cách xây dựng thì cũng dễ thấy do ta có thể dựa theo mô hình tam giác Pascal và lựa chọn khi nào cần phải có tam giác đỉnh nhọn, đỉnh bằng phù hợp.

Nếu tìm công thức trên một cách tổng quát thì ta có $$\left\lceil\sqrt{4n - 3}\right\rceil$$ (hoặc $$\left[\sqrt{4n - 3}\right]$$ tùy quy ước làm tròn, cụ thể $$\lfloor\sqrt{4n - 3}\rfloor$$? Thực tế kiểm tra: với $$n=1 \Rightarrow \sqrt{1}=1$$, $$n=2 \Rightarrow \sqrt{5}\approx 2{,}23$$, $$n=3 \Rightarrow \sqrt{9}=3$$, $$n=4 \Rightarrow \sqrt{13}\approx 3{,}60$$, vậy $$\lfloor\sqrt{4n-3}\rfloor$$ cho $$1, 2, 3, 3, 4, 4, 5, 5, 5, 6, \dots$$). Rõ ràng bằng một lập luận thú vị nào đó, ta có thể tìm ra được công thức này nhưng ở đây, mọi việc hoàn toàn có thể làm một cách thủ công và trong thời gian không quá lâu. Rõ ràng công việc này đáng được xem xét và áp dụng!

Ở ví dụ dưới đây, chính việc kiểm tra kết quả trong trường hợp nhỏ đã cho mình cách chứng minh cho bài toán.

**Bài toán 5.** Cho số nguyên dương $$n$$. Xét dãy số nguyên dương hữu hạn $$(a_k)$$ gồm $$k$$ số hạng sao cho với mọi $$1 \leqslant i < j \leqslant n$$ thì tồn tại $$t$$ với $$1 \leqslant t \leqslant k$$ sao cho $$a_t = i, a_{t+1} = j$$ hoặc $$a_t = j, a_{t+1} = i$$. Hỏi giá trị nhỏ nhất của $$k$$ là bao nhiêu?

**Lời giải.** Bài toán phát biểu hơi rắc rối nhưng nếu ngẫm nghĩ kĩ thì mọi chuyện cũng tương đối rõ ràng (đề yêu cầu rằng mọi cặp số từ 1 đến $$n$$ đều phải là hai số cạnh nhau nào đó của dãy). Ta thử xét các trường hợp nhỏ:

- Với $$n = 1$$ thì $$k = 1$$.
- Với $$n = 2$$ thì $$k = 2$$ ứng với dãy $$1, 2$$.
- Với $$n = 3$$ thì $$k = 4$$ ứng với dãy $$1, 2, 3, 1$$.
- Với $$n = 4$$ thì $$k = 8$$ ứng với dãy $$1, 2, 3, 4, 1, 3, 2, 4$$.
- Với $$n = 5$$ thì $$k = 11$$ ứng với dãy $$1, 2, 3, 4, 5, 1, 4, 2, 5, 3, 1$$.

Trong quá trình xây dựng này, ta sẽ gặp một số vấn đề sau: Do có tất cả $$C_n^2$$ cặp số và có $$C_2^2 = 1$$, $$C_3^2 = 3$$ nên dự đoán kết quả là $$C_n^2 + 1$$. Trường hợp $$n = 5$$ hoàn toàn hợp lý nhưng $$n = 4$$ thì lại không xây dựng được với $$k = 7$$.

Để kiểm tra cẩn thận và trực quan, thử vẽ ra mô hình có các số và các cạnh nối chúng nếu cặp đó thỏa mãn điều kiện đề bài. Từ đó phát hiện ra bài toán này có liên hệ mật thiết với bài toán về chu trình Euler trong đồ thị đầy đủ và dãy số $$(a_k)$$ trên chính là sự liệt kê thứ tự đỉnh trong chu trình đó.

Việc cộng thêm 1 ở đây là do dãy không tạo thành mô hình khép kín nên cần liệt kê dư ra 1 đỉnh. Từ điều kiện về tồn tại đường đi Euler, ta thấy cần phải chia thành 2 trường hợp chẵn lẻ mới có thể giải quyết được bài toán. Cụ thể là:

- Nếu $$n$$ lẻ thì tất cả các đỉnh đều bậc chẵn nên thỏa mãn điều kiện có chu trình Euler, số $$k$$ cần tìm là $$C_n^2 + 1 = \frac{n^2 - n + 2}{2}$$.
- Nếu $$n$$ chẵn thì tất cả các đỉnh đều bậc lẻ nên phải thêm vào $$\frac{n}{2}$$ cạnh nữa để có được đa đồ thị có các bậc đều chẵn và số $$k$$ cần tìm là $$C_n^2 + \frac{n}{2} = \frac{n^2}{2}$$.

---

**Bài toán 6 (VNTST, 2006).** Trong không gian cho 2006 điểm mà trong đó không có 4 điểm nào đồng phẳng. Người ta nối tất cả các điểm đó lại bởi các đoạn thẳng. Số tự nhiên $$m$$ gọi là số tốt nếu ta có thể gán cho mỗi đoạn thẳng trong các đoạn thẳng đã nối bởi một số tự nhiên không vượt quá $$m$$ sao cho mỗi tam giác tạo bởi ba điểm bất kì trong số các điểm đó đều có hai cạnh được gán bởi hai số bằng nhau và cạnh còn lại gán bởi số lớn hơn hai số đó. Tìm số tốt có giá trị nhỏ nhất.

**Lời giải.** Cũng như nhiều bài toán khác, ở bài này, ta thấy số 2006 không có ý nghĩa lớn lắm và thử tổng quát trong trường hợp $$n \geqslant 2$$ tùy ý. Tư tưởng "chia nhị phân" là một trong các đại diện quan trọng của ứng dụng chiến lược chia để trị, thay vì xử lý bài toán lớn, ta chia nó ra và giải quyết từng phần nhỏ.

Ở bài này, ta sẽ chỉ ra một tình huống mà khi không phân tích thấu đáo, dựa theo các xây dựng cục bộ và thử với vài số nhỏ, ta sẽ dễ dàng rơi vào một ngộ nhận nào đó dẫn đến kết quả sai. Ta cũng tiến hành tương tự như các ví dụ đã nêu, xét các tình huống với số nhỏ:

- Với $$n = 2$$ thì chỉ cần $$m = 0$$ là được.
- Với $$n = 3$$ thì cần đến 2 số để đánh nên chọn $$m = 1$$.
- Với $$n = 4$$ thì cũng chỉ cần 2 số nên $$m = 1$$.
- Với $$n = 5$$ thì ta cần 3 số và $$m = 2$$.

Đến đây dễ thấy rằng luôn tồn tại một cạnh nào đó được đánh số 0, giả sử cạnh đó nối $$A$$ và $$B$$. Ta chia $$n - 2$$ đỉnh còn lại thành 2 phần thì rõ ràng mỗi đỉnh đó đều phải nối với $$A$$ hoặc $$B$$ bởi cạnh đánh số 0. Ta lại chia chúng thành 2 tập hợp: $$X$$ chứa các đỉnh nối với $$A$$ bởi cạnh đánh số 0, $$Y$$ chứa các đỉnh nối với $$B$$ bởi các cạnh đánh số 0.

![Phân chia các đỉnh thành hai tập X và Y](/public/epsilon/so-01/figures/hinh-7-2-chia-tap-ab.svg)

Khi đó ta có thể cho:

- Từ mỗi đỉnh tập $$X$$ sang mỗi đỉnh tập $$Y$$, cạnh nối với nhau đánh số 0.
- Từ đỉnh $$A$$ sang tập $$Y$$ và từ đỉnh $$B$$ sang tập $$X$$, cạnh nối với nhau đánh số 1.
- Còn lại trong $$X$$ và $$Y$$, ta cần sử dụng $$\max\left\{f(\lvert X\rvert), f(\lvert Y\rvert)\right\}$$. Tuy nhiên, do cần chọn nhỏ nhất nên

$$f(n) = 2 + \min\left\{\max\left\{f(\lvert X\rvert), f(\lvert Y\rvert)\right\}\right\}.$$

Hơn nữa, $$f(n)$$ là hàm đơn điệu và $$\lvert X\rvert + \lvert Y\rvert = n - 2$$ nên

$$\min\left\{\max\left\{f(\lvert X\rvert), f(\lvert Y\rvert)\right\}\right\} = f\left(\left[\frac{n - 1}{2}\right]\right).$$

Từ đó đi đến kết luận:

$$f(n) = 2 + f\left(\left[\frac{n - 1}{2}\right]\right).$$

Lập luận có vẻ phù hợp nhưng đáng tiếc là kết luận này lại sai và với phản ví dụ khi xây dựng trong trường hợp $$n = 7, n = 8$$, ta dễ dàng phát hiện ra vấn đề nằm ở chỗ cách xây dựng mô hình.

Trên thực tế, ta có thể chia ra ngay từ đầu chứ không cần phải xét thêm điểm $$A, B$$ và công thức đúng là:

$$f(n) = 1 + f\left(\left[\frac{n - 1}{2}\right]\right).$$

Bạn đọc hãy thử tự phân tích xem tại sao công thức truy hồi lại được thay thế như trên nhé!

Bài này cho ta thấy rằng trong nhiều trường hợp, ta xây dựng các mô hình dựa theo kinh nghiệm nhưng cũng có lúc cần phải xét các giá trị cụ thể trong trường hợp nhỏ thì mới phát hiện ra được vấn đề.

Ngoài ra, việc xây dựng cho các giá trị nhỏ tạo thành dãy rồi tìm quy luật như đã nêu trên không chỉ áp dụng được cho dạng toán cực trị rời rạc mà một số bài toán định tính khác vẫn được. Thử xét bài toán kinh điển sau:

**Bài toán 7.** Có hai người $$A, B$$ chơi trò chơi bốc sỏi và ban đầu có $$n$$ viên sỏi, $$A$$ đi trước. Mỗi người có thể bốc 2, 3 hoặc 6 viên và ai bốc được viên cuối cùng thì thắng. Nếu chỉ còn 1 viên thì người chơi ở lượt đó bốc và thắng luôn. Hỏi với những giá trị nào của $$n$$ thì $$A$$ có chiến lược thắng?

**Lời giải.** Trước khi tiến hành xây dựng tương tự như trên, các bạn có thể cần hai định nghĩa sau về trò chơi tổ hợp cân bằng (tức là hai bên có cách chơi như nhau):

- Vị trí thắng: là vị trí mà tồn tại một cách đi đến vị trí thua (vị trí ở đây ý nói giá trị $$n$$ hiện tại, thắng này chỉ người chơi hiện tại và đi đến chỉ số sỏi còn lại sau lượt chơi đó).
- Vị trí thua: là vị trí mà luôn phải đi đến một vị trí thắng.

Có vẻ hơi mơ hồ, ta thử phân tích với bài toán cụ thể ở trên. Đặt $$f(n) : \mathbb{N}^* \to \{0, 1\}$$ và nó nhận giá trị 1 khi $$A$$ có chiến lược thắng, 0 khi $$B$$ có chiến lược thắng. Hiển nhiên $$A$$ thắng thì $$B$$ thua và ngược lại nên ta có $$f(1) = 1, f(2) = 1, f(3) = 1$$.

Đến đây để tính $$f(4)$$, ta thấy rằng nếu $$A$$ bốc 2 hoặc 3 thì đều dẫn đến vị trí thắng của đối phương nên theo định nghĩa ở trên, 4 chính là vị trí thua và $$f(4) = 0$$.

Cứ thế, ta tính tiếp được:

$$f(5) = 0, \quad f(6) = 1, \quad f(7) = 1, \quad f(8) = 1, \quad f(9) = 0, \quad f(10) = 0, \dots$$

Dễ thấy quy luật: nếu $$n$$ chia 5 dư $$0, 1, 2$$ (tức là $$1, 2, 3, 6, 7, 8, \dots$$ — tức chia 5 dư $$1, 2, 3$$? Trong bài ghi "dư 0, 1, 2", thực tế $$f(4)=0, f(5)=0, f(6)=1, f(7)=1, f(8)=1, f(9)=0, f(10)=0$$) thì $$A$$ thắng; và ngược lại thì $$B$$ thắng.

Để nghĩ ra được điều này thì rõ ràng không dễ nhưng để đoán ra được thì lại quá dễ dàng. Chứng minh được thực hiện một cách nhanh chóng bằng quy nạp.

---

**Bài toán 8 (Cuộc thi Brilliant.org).** Trên mặt phẳng tọa độ $$Oxy$$, xét tập hợp $$S$$ gồm các điểm thỏa mãn:

$$\left\{(x, y) \mid 0 \leqslant x, y \leqslant 999;\; x, y \in \mathbb{Z}\right\}.$$

Hai bạn $$A, B$$ chơi một trò chơi như sau: Ban đầu, có 1 quân cờ ở vị trí nào đó thuộc tập hợp $$S$$ và họ di chuyển quân cờ theo cách sau:

- Bạn $$A$$ đi trước và có thể di chuyển quân cờ xuống dưới 1 đơn vị hoặc sang trái 2 đơn vị.
- Bạn $$B$$ đi sau và có thể di chuyển quân cờ xuống dưới 2 đơn vị hoặc sang trái 1 đơn vị.

Hai bạn luân phiên chơi và ai buộc phải di chuyển quân cờ khỏi góc phần tư thứ nhất thì thua. Hỏi có tất cả bao nhiêu vị trí mà $$A$$ có chiến lược để thắng trò chơi?

**Lời giải.** Ta sẽ thực hiện kiểm tra trực tiếp các vị trí gần gốc tọa độ để thử tìm một quy luật nào đó:

![Lưới các vị trí thắng và thua gần gốc tọa độ](/public/epsilon/so-01/figures/hinh-7-3-luoi-toa-do.svg)

Trong hình trên, ta quy ước các điểm trắng là người $$A$$ có chiến lược thắng, điểm đen là người $$B$$ có chiến lược để thắng. Ta thấy rằng dựa vào một số kiểm tra trực tiếp vét cạn với các vị trí $$(0, 0), (0, 1), (1, 0), (2, 0), \dots$$ thì có quy luật là các vị trí thắng thua ô hình vuông $$3 \times 3$$ ở ngay sát gốc tọa độ được lặp lại. Điều này có thể giải thích được thông qua đặc điểm: $$A$$ sang trái 1 đơn vị thì $$B$$ sang trái 2 đơn vị, tổng cộng là 3 đơn vị; tương tự khi đi xuống dưới. Từ đó dễ dàng giải quyết được bài toán.

Dưới đây là một số bài toán tương tự, các bạn có thể tự lặp lại các thao tác trên để dự đoán kết quả, một công việc hết sức thú vị, thủ công nhưng lại mang đến những hiệu quả bất ngờ.

**Bài toán 9.** Có $$n$$ chiếc cốc được úp thành một vòng tròn và dưới 1 trong các chiếc cốc này, có một đồng xu. Ở mỗi lượt, người chơi có thể chọn ra 4 chiếc cốc liên tiếp và mở lên. Nếu có đồng xu thì trò chơi kết thúc. Nếu không thì người chơi sẽ trả 4 chiếc cốc về vị trí cũ và bằng một cách nào đó, đồng xu sẽ di chuyển sang một trong hai cốc kề nó. Người chơi luôn suy luận, phân tích kĩ trong quá trình bốc. Hỏi trong trường hợp xấu nhất thì số lần cần phải thao tác là bao nhiêu?

**Bài toán 10.** Ở một cửa hàng nọ, người chủ chỉ sử dụng các đồng tiền có giá trị là lũy thừa tự nhiên của 3. Có một người khách cần mua một món hàng có giá trị là $$n$$. Dù đã chuẩn bị sẵn một số loại đồng tiền có giá trị là lũy thừa của 3 (mỗi loại có số lượng tùy ý) nhưng không may là với các loại đồng tiền đó không thể nào trả được vừa đúng giá tiền $$n$$. Người bán cũng không muốn thối lại tiền thừa. Thế là người khách đành phải trả nhiều hơn giá trị của món hàng. Để tiết kiệm, ông đã trả số tiền $$m > n$$ với $$m$$ nhỏ nhất có thể. Hỏi trong các cách trả số tiền $$m$$ đó, số đồng tiền nhiều nhất đã sử dụng là bao nhiêu?

**Bài toán 11.** Để mở một cánh cửa, tên trộm cần phải bấm đúng thứ tự của $$n$$ cái nút mà người chủ quy định trước. Nếu bấm nút đúng thứ tự thì các nút sẽ giữ nguyên vị trí, nếu chỉ cần bấm sai một nút thì toàn bộ các nút đã bấm sẽ bị bật lên và tên trộm sẽ phải thử lại từ đầu.

Chẳng hạn với $$n = 3$$ và thứ tự các nút cần bấm là $$2, 3, 1$$. Nếu ban đầu, tên trộm bấm nút 1 hoặc 3 thì nút sẽ bật lên ngay lập tức. Nếu hắn bấm nút 2 thì nút sẽ giữ nguyên (do nút 2 có thứ tự đầu tiên). Tiếp theo, nếu hắn bấm nút 1 thì do sai thứ tự nên cả nút 2 đã bấm trước đó và nút 1 sẽ bị bật lên. Nếu hắn bấm nút 3 tiếp theo nút 2 thì cả hai nút sẽ giữ nguyên và còn lại hắn chỉ cần bấm nút 1. Dù một tên trộm có thông minh đến đâu thì trong tình huống xấu nhất, hắn cũng phải bấm nút 7 lần. Hỏi với $$n$$ nút trong trường hợp xấu nhất, tên trộm phải bấm nút bao nhiêu lần để mở được cái cửa?

**Bài toán 12.** Hai người chơi một trò chơi như sau: Đầu tiên, có một số $$n$$ được chọn từ tập hợp $$\{2, 3, 4, \dots, 999\}$$. Người chơi thứ nhất chọn một điểm trong mặt phẳng có tọa độ là $$(x, y)$$ sao cho $$-n \leqslant x, y \leqslant n$$. Hai người thay phiên nhau chọn đủ $$n$$ số thỏa mãn điều kiện trên. Tiếp theo, họ tiến hành nối các điểm này lại. Người thứ nhất chọn ra hai điểm và nối chung bởi một đường cong sao cho đường này không đi qua bất cứ điểm nào trong các điểm còn lại và cũng không cắt bất cứ đường cong nào có trước đó. Cứ như thế. Hỏi trong 998 số ban đầu, có bao nhiêu số để người thứ nhất có chiến lược thắng?

---

## 2. Xây dựng mô hình trong giải Toán

Song ánh là một công cụ mạnh để giải nhiều bài toán chứng minh và bài toán đếm trong tổ hợp. Ý tưởng chính của phương pháp này chính là thay đổi cách tiếp cận trong đề bài bằng một con đường, một cách nhìn khác có các đặc điểm tương đồng với giả thiết ban đầu mà với nó, ta có thể dễ dàng xử lí hơn. Dưới đây, chúng ta sẽ cùng phân tích một số dạng Toán về việc xây dựng mô hình thường gặp.

### 2.1. Sử dụng biểu đồ Venn

**Bài toán 13.** Có bao nhiêu cách chia tập hợp $$S$$ có $$n$$ phần tử thành 2 tập con (có tính tập rỗng) sao cho hợp của chúng bằng $$S$$?

**Lời giải.** Ta thấy rằng vấn đề đặt ra ở đây khá tổng quát và các ý tưởng đếm bằng truy hồi, chứng minh bằng quy nạp xuất hiện đầu tiên trong trường hợp này. Tuy nhiên, nếu chúng ta thử vẽ một mô hình ra để hình dung thì vấn đề có thể sáng tỏ hơn: Ta có thể biểu diễn hai tập $$A, B$$ như thế bởi các vòng tròn và công việc cần làm là ứng với mỗi phần tử $$x \in S$$, xếp nó vào trong các vòng tròn đó. Rõ ràng ta có 4 cách để xếp:

- $$x$$ thuộc $$A$$ nhưng không thuộc $$B$$.
- $$x$$ thuộc $$B$$ nhưng không thuộc $$A$$.
- $$x$$ thuộc cả $$A$$ và $$B$$ (nằm trong phần giao).
- $$x$$ không thuộc cả $$A$$ và $$B$$.

Nhưng vì yêu cầu của bài toán là "hợp của hai tập con là $$S$$" nên không thể tính trường hợp thứ 4 ở trên được. Do đó, ứng với mỗi phần tử, ta có đúng 3 cách xếp vào hai tập hợp.

Từ đây, ta có thể tính ra đáp số của bài toán là:

$$\frac{3^n - 1}{2} + 1 = \frac{3^n + 1}{2}.$$

Giải thích thêm về kết quả này, ta thấy rằng có một vấn đề cần giải quyết khi đếm là các trường hợp bị trùng nhau. Nếu đề ban đầu đã cho sẵn hai tập con $$A$$ và $$B$$ rồi thì kết quả sẽ là $$3^n$$ rõ ràng. Tuy nhiên, yêu cầu ở đây là chia tập $$S$$ ra thành hai tập con, như thế thì việc chia ở đây có tính đối xứng giữa $$A$$ và $$B$$ (tức là cách đếm "$$x$$ thuộc $$A$$ nhưng không thuộc $$B$$", "$$x$$ thuộc $$B$$ nhưng không thuộc $$A$$" ở trên là giống nhau).

Chú ý thêm có một trường hợp đặc biệt là khi $$A = B$$ thì buộc phải có $$A = B = S$$ nên chỉ có một cách chia. Bỏ trường hợp đó ra, chia đôi số trường hợp rồi lại cộng nó vào thì sẽ được số cách chia cần tìm.

Công thức ở đây hoàn toàn có thể kiểm tra với các giá trị $$n$$ nhỏ. Dựa vào phân tích trên, các bạn thử giải các bài toán sau: "Có bao nhiêu cách phân hoạch tập hợp $$S$$ gồm $$n$$ phần tử thành hai tập con?" (tập hợp $$S$$ phân hoạch thành hai tập hợp $$A$$ và $$B$$ khi $$A \cap B = \varnothing$$, $$A \cup B = S$$).

Mô hình quen thuộc trên chính là biểu đồ Venn trong lý thuyết tập hợp, tiếp theo là một bài toán liên quan được giải bằng cách vẽ mô hình tương tự:

**Bài toán 14.** Khi điều tra kết quả học tập của một lớp học có 45 học sinh ở các môn Toán, Lí, Hóa, người ta thấy rằng:

- Có 8 học sinh giỏi đúng 1 trong 3 môn.
- Có 17 học sinh giỏi môn Toán và Lý nhưng không giỏi Hóa.
- Có 6 học sinh giỏi Lý và Hóa nhưng không giỏi Toán.
- Có 12 học sinh giỏi Hóa và Toán nhưng không giỏi Lý.
- Có 1 học sinh không giỏi môn nào.

Hỏi có tất cả bao nhiêu học sinh giỏi ở cả 3 môn?

**Lời giải.** Dưới đây là một lời giải theo hướng lập luận trực tiếp:

Gọi $$T$$ là tập hợp các thí sinh và $$A, B, C$$ lần lượt là các thí sinh giải được câu Toán, Lý, Hóa. Theo giả thiết thì:

$$\begin{cases}
|A \setminus (B \cup C)| + |B \setminus (C \cup A)| + |C \setminus (A \cup B)| = 19 \\
|(A \cup B) \setminus C| = 18, \; |(B \cup C) \setminus A| = 10, \; |(C \cup A) \setminus B| = 12 \\
|T \setminus (A \cup B \cup C)| = 1
\end{cases}$$

Suy ra $$\lvert A \cup B \cup C\rvert = 45 - 1 = 44$$. Ta cũng có

$$\begin{aligned}
|A \setminus (B \cup C)| &= |A| - |A \cap (B \cup C)| = |A| - \left(|A| + |B \cup C| - \lvert A \cup B \cup C\rvert\right) \\
&= \lvert A \cup B \cup C\rvert - |B \cup C| = \lvert A \cup B \cup C\rvert - |B| - |C| + |B \cap C|
\end{aligned}$$

và

$$|(B \cap C) \setminus A| = |B \cap C| - |(B \cap C) \cap A| = |B \cap C| - \lvert A \cap B \cap C\rvert.$$

Do đó:

$$|A \setminus (B \cup C)| + |(B \cup C) \setminus A| = \lvert A \cup B \cup C\rvert - \lvert A \cap B \cap C\rvert - |B| - |C| + 2|B \cap C|.$$

Tương tự, ta cũng có

$$|B \setminus (C \cup A)| + |(C \cup A) \setminus B| = \lvert A \cup B \cup C\rvert - \lvert A \cap B \cap C\rvert - |C| - |A| + 2|C \cap A|,$$

$$|C \setminus (A \cup B)| + |(A \cup B) \setminus C| = \lvert A \cup B \cup C\rvert - \lvert A \cap B \cap C\rvert - |A| - |B| + 2|A \cap B|.$$

Cộng các đẳng thức trên lại, ta được

$$3\lvert A \cup B \cup C\rvert - 3\lvert A \cap B \cap C\rvert - 2\left(\lvert A \cup B \cup C\rvert - \lvert A \cap B \cap C\rvert\right) = 43,$$

hay

$$\lvert A \cup B \cup C\rvert - \lvert A \cap B \cap C\rvert = 43.$$

Từ kết quả này, ta suy ra $$\lvert A \cap B \cap C\rvert = 44 - 43 = 1$$. Vậy có đúng 1 học sinh giỏi cả 3 môn.

**Cách khác.** Rõ ràng việc lập luận trên không sáng sủa lắm và đòi hỏi biến đổi các phép tính trên tập hợp khá phức tạp. Ta sẽ dùng biểu đồ Venn để giải quyết bài toán này nhanh gọn hơn.

![Biểu đồ Venn cho ba môn Toán, Lý, Hóa](/public/epsilon/so-01/figures/hinh-7-4-venn-toan-ly-hoa.svg)

Ký hiệu tập hợp các học sinh giỏi như các vùng trong mô hình trên. Theo giả thiết, ta có

$$\begin{cases}
a + b + c = 8 \\
f = 17, \; d = 6, \; e = 12 \\
a + b + c + d + e + f + g = 45 - 1 = 44
\end{cases}$$

Suy ra

$$g = 44 - (8 + 17 + 6 + 12) = 1.$$

Vậy có đúng 1 học sinh giỏi cả 3 môn.

---

**Bài toán 15.** Trong một kì thi Toán, người ta cho 3 bài 1, 2, 3 và có 100 thí sinh giải được ít nhất một bài. Trong các thí sinh giải được bài 2 thì số thí sinh giải được bài 1 nhiều gấp đôi số thí sinh giải được bài 3, còn số thí sinh chỉ giải được bài 2 thì nhiều gấp ba lần số thí sinh còn lại. Số thí sinh giải được ít nhất một bài nhưng không giải được bài 2 là 40. Hỏi có ít nhất bao nhiêu thí sinh giải được cả bài 2 lẫn bài 3?

**Lời giải.** Tương tự bài trên, ta ký hiệu các vùng như hình vẽ. Ta sẽ biểu diễn lần lượt các quan hệ trong đề bài cho. Số thí sinh giải được ít nhất 1 bài là $$a + b + c + d + e + f + g = 100$$.

Trong các thí sinh giải được bài 2, số thí sinh giải được bài 1 nhiều gấp đôi số thí sinh giải được bài 3 thì:

$$f + g = 2(d + g) \iff f = 2d + g.$$

Trong các thí sinh giải được bài 2, số thí sinh chỉ giải được bài 2 thì nhiều gấp ba lần số thí sinh còn lại thì $$b = 3(f + g + d)$$.

Số thí sinh giải được ít nhất một bài nhưng không giải được bài 2 là $$a + e + c = 40$$. Do đó, $$b + d + f + g = 60$$ và:

$$\begin{cases}
f + g + d = 15 \\
f = 2d + g
\end{cases} \implies 3d + 2g = 15.$$

Ta có số thí sinh giải được bài 2 và 3 là:

$$d + g = \frac{1}{3}(3d + 3g) \geqslant \frac{1}{3}(3d + 2g) = 5.$$

Vậy có ít nhất 5 thí sinh giải được cả bài 2 lẫn bài 3.

Dưới đây là một số bài tập tương tự:

**Bài toán 16 (IMO, 1996).** Trong một cuộc thi toán, có tổng cộng 3 bài toán là $$A, B, C$$. Biết rằng có 25 thí sinh giải được ít nhất một trong các bài. Trong các thí sinh không giải được bài $$A$$, số thí sinh giải được bài $$B$$ nhiều gấp đôi số thí sinh giải được bài $$C$$. Số thí sinh chỉ giải được bài $$A$$ nhiều hơn 1 đơn vị so với số thí sinh khác giải được bài $$A$$ và một bài khác nữa. Ngoài ra, có một nửa trong số các thí sinh giải được chỉ một bài là không giải được bài $$A$$. Hỏi có bao nhiêu người giải được bài $$B$$?

**Bài toán 17.** Cho tập hợp $$S = \{1, 2, 3, \dots, n\}$$ là tập hợp $$n$$ số nguyên dương đầu tiên.

a) Hãy tìm số cách chia $$S$$ thành 3 tập con $$A, B, C$$ sao cho $$A \cap B \neq \varnothing$$, $$B \cap C \neq \varnothing$$, $$C \cap A \neq \varnothing$$ và $$A \cap B \cap C = \varnothing$$.

b) Hãy tìm số các bộ ba các tập con $$A, B, C$$ thỏa mãn $$A \cup B \cup C = S$$ và $$B \cap S = \varnothing$$.

c) Hãy tìm số các bộ bốn các tập con $$A, B, C, D$$ thỏa mãn $$A \cup B \cup C \cup D = S$$ và $$B \cap S \cap D = \varnothing$$.

d) (Gặp gỡ Toán học 2013) Chứng minh rằng có $$5^n$$ bộ ba tập hợp có thứ tự $$(X, Y, Z)$$ thỏa mãn đồng thời các tính chất:

- i) $$X, Y, Z \subset S$$.
- ii) $$X \subset ((Y \cap Z) \cup (S \setminus Y))$$.
- iii) $$Y \subset ((Z \cap X) \cup (S \setminus Z))$$.
- iv) $$Z \subset ((X \cap Y) \cup (S \setminus X))$$.

---

### 2.2. Xây dựng bảng ô vuông

Tiếp theo, chúng ta sẽ tìm hiểu một mô hình khá thông dụng nữa để giải các bài Toán đếm là xây dựng một bảng thích hợp và đếm theo hai chiều của bảng đó. Trước tiên, ta thử xét bài trong đề thi chọn đội tuyển của trường Phổ Thông Năng Khiếu TPHCM năm 2011:

**Bài toán 18.** Cho hàm số $$f : \mathbb{N} \times \mathbb{N} \to \mathbb{N}$$ thỏa mãn $$f(0, 0) = 0$$ và

$$f(a, b) = \begin{cases}
f\left(\left[\dfrac{a}{2}\right], \left[\dfrac{b}{2}\right]\right) & \text{khi } a + b \;\vdots\; 2, \\
1 + f\left(\left[\dfrac{a}{2}\right], \left[\dfrac{b}{2}\right]\right) & \text{khi } (a + b - 1) \;\vdots\; 2.
\end{cases}$$

a) Có bao nhiêu số tự nhiên $$m$$ sao cho $$f(2011, m) = 5$$?

b) Cho số lẻ $$p$$ và số $$n \in \mathbb{N}$$ sao cho $$1 < p < 2^n$$ và $$A$$ là tập hợp gồm $$p$$ số tự nhiên không vượt quá $$2^n - 1$$. Chứng minh rằng

$$\sum_{\{a, b\} \subset A} f(a, b) \leqslant n \left(\frac{p^2 - 1}{4}\right).$$

**Lời giải.** a) Ta xét lời giải bằng cách xây dựng bảng như sau:

- Hàng 1 gồm 2 ô: $$2011$$ và $$k$$.
- Hàng 2 gồm 2 ô: $$1005$$ và $$\left[\frac{k}{2}\right]$$.
- Hàng 3 gồm 2 ô: $$502$$ và $$\left[\frac{[k/2]}{2}\right]$$.

Cứ như thế, ta có 9 hàng tiếp theo mà các số ở cột đầu tiên là $$251, 125, 62, 31, 15, 7, 3, 1, 0$$ và các số ở cột tiếp theo được xây dựng bằng cách lấy phần nguyên của một nửa số liền trước.

Ta có $$f(2011, m)$$ đúng bằng số hàng mà trong 2 số trong hàng đó khác tính chẵn lẻ (chú ý rằng với mỗi cách quy định tính chẵn lẻ cho số ở mỗi hàng thì luôn tồn tại $$k$$ thỏa mãn). Có $$C_{11}^5$$ cách chọn ra 5 hàng như thế và đây cũng là đáp số cần tìm.

b) Giả sử $$p$$ số chọn ra là $$a_1, a_2, \dots, a_p$$. Khi đó:

- $$f(a_i, a_j) = f\left(\left[\frac{a_i}{2}\right], \left[\frac{a_j}{2}\right]\right)$$ nếu $$a_i, a_j$$ có cùng tính chẵn lẻ.
- $$f(a_i, a_j) = f\left(\left[\frac{a_i}{2}\right], \left[\frac{a_j}{2}\right]\right) + 1$$ nếu $$a_i, a_j$$ khác tính chẵn lẻ.

Ta lại tiếp tục xét bảng như sau (có $$p$$ cột, và nhiều nhất là $$n + 1$$ hàng, trong đó ở hàng cuối cùng thì các số đều bằng 0).

- Hàng đầu tiên gồm $$a_p$$ và $$a_1$$ (tổng quát là $$a_1, a_2, \dots, a_p$$).
- Hàng thứ hai gồm $$\left[\frac{a_p}{2}\right]$$ và $$\left[\frac{a_1}{2}\right]$$ và cứ thế.

Xét hai số $$a_i, a_j$$, tại hàng bất kì mà hai phần tử tương ứng của $$a_i, a_j$$ khác tính chẵn lẻ thì $$f$$ của hai phần tử đó bằng $$f$$ của hai phần tử ngay dưới nó cộng 1. Hiển nhiên sau nhiều nhất $$n$$ bước thì đạt đến $$f(0, 0) = 0$$.

Do đó, $$f(a_i, a_j)$$ đúng bằng với số lượng phần tử tương ứng của hai số đó nằm trong cùng một hàng mà khác tính chẵn lẻ.

Xét 1 hàng bất kì gồm $$p$$ ô (trừ hàng cuối cùng), để có số lượng các số đôi một khác tính chẵn lẻ nhiều nhất thì sẽ có $$\frac{p - 1}{2}$$ số khác tính chẵn lẻ với $$\frac{p + 1}{2}$$ số còn lại. Khi đó qua hàng này, thì $$\sum f(a, b)$$ tăng thêm $$\frac{p^2 - 1}{4}$$. Vì có $$n$$ hàng (bước chia) như vậy nên

$$\max \sum f(a, b) = n \left(\frac{p^2 - 1}{4}\right).$$

Ta có điều phải chứng minh.

---

Bài toán tiếp theo khá điển hình cho phương pháp này xuất hiện trong kì thi chọn đội tuyển Việt Nam dự thi IMO 2001 (số 2001 xuất hiện trong bài toán có thể thay bằng một số nguyên dương bất kì nào khác).

**Bài toán 19 (VNTST, 2001).** Cho dãy số $$(a_n)$$ thỏa mãn

$$0 < a_{n+1} - a_n \leqslant 2001.$$

Chứng minh rằng tồn tại vô số cặp số nguyên dương $$(p, q)$$ thỏa mãn nếu $$p < q$$ thì $$a_p \mid a_q$$.

**Lời giải.** Từ cách xác định dãy, ta thấy rằng số hạng tiếp theo sẽ không lớn hơn số hạng liền trước nó cộng thêm 2001 đơn vị. Như thế, chỉ cần xét 2002 số nguyên dương liên tiếp thì sẽ có ít nhất một số hạng thuộc dãy, đặt số đó là $$a$$. Ta xây dựng bảng như sau (với ký hiệu $$a(i, j)$$ là số ở hàng $$i$$, cột $$j$$):

- $$a(1, 1) = a$$, $$a(1, 2) = a + 1, \dots, a(1, 2002) = a + 2001$$;
- $$a(2, 1) = \prod_{i=1}^{2002} a(1, i) + a(1, 1)$$, $$a(2, 2) = \prod_{i=1}^{2002} a(1, i) + a(1, 2), \dots$$, $$a(2, 2002) = \prod_{i=1}^{2002} a(1, i) + a(1, 2002)$$;
- ...;
- $$a(2002, 1) = \prod_{i=1}^{2002} a(2001, i) + a(2001, 1), \dots$$, $$a(2002, 2002) = \prod_{i=1}^{2002} a(2001, i) + a(2001, 2002)$$.

Bảng này có tất cả 2002 cột và 2002 hàng; trong đó, mỗi số hạng ở hàng thứ 2 trở đi bằng tích của tất cả số hạng ở hàng liền trước nó cộng với số hạng cùng cột với nó. Rõ ràng, trong mỗi hàng, có ít nhất một số hạng thuộc dãy đã cho. Từ đó theo nguyên lí Dirichlet, ta có điều phải chứng minh.

---

**Bài toán 20.** Petya và Vasya chơi trò chơi như sau: Ban đầu trên bàn có 11 đống sỏi, mỗi đống có 10 viên sỏi. Hai người thay phiên nhau đi, bắt đầu từ Petya. Mỗi một nước đi, người chơi bốc 1, 2 hoặc 3 viên sỏi, nhưng Petya mỗi lần bốc tất cả các viên sỏi từ một đống sỏi bất kỳ, còn Vasya luôn bốc các viên sỏi từ các đống khác nhau (nếu như Vasya bốc nhiều hơn một viên). Người nào đến lượt mình không đi được nữa sẽ thua. Hỏi ai là người luôn đảm bảo được thắng lợi, không phụ thuộc vào cách đi người kia?

**Lời giải.** Ta xếp 11 đống sỏi đó thành bảng $$10 \times 11$$ (11 cột tương ứng với 11 đống sỏi và mỗi đống có 10 viên sỏi) rồi gọi 10 viên sỏi ở cột đầu là bộ $$A$$, 10 viên sỏi trên đường chéo của hình vuông tạo bởi 10 cột sau là bộ $$B$$.

![Bảng 10 x 11 biểu diễn 11 đống sỏi](/public/epsilon/so-01/figures/hinh-7-5-bang-10x11.svg)

Ta sẽ chứng minh rằng Vasya có chiến lược thắng bằng cách bốc sỏi như sau: Mỗi khi Petya bốc $$x$$ viên sỏi ở $$A$$ thì Vasya sẽ bốc tương ứng $$x$$ viên sỏi ở $$B$$. Khi Petya bốc $$x$$ viên sỏi ở một trong 10 cột còn lại (theo chiều dọc) thì Vasya sẽ bốc $$x$$ viên sỏi tương ứng (đối xứng qua đường chéo theo chiều ngang).

---

Tiếp theo, ta xét bài toán trong đề thi VMO 2015 vừa qua. Một bài toán khá dài và rắc rối mà thông qua việc mô hình hóa, ta có thể xử lý một cách nhẹ nhàng hơn rất nhiều.

**Bài toán 21 (VMO, 2015).** Có $$m$$ học sinh nữ và $$n$$ học sinh nam ($$m, n \geqslant 2$$) tham gia một liên hoan song ca. Tại liên hoan song ca, mỗi buổi biểu diễn một chương trình văn nghệ. Mỗi chương trình văn nghệ bao gồm một số bài hát song ca nam-nữ mà trong đó, mỗi đôi nam-nữ chỉ hát với nhau không quá một bài và mỗi học sinh đều được hát ít nhất một bài.

Hai chương trình được coi là khác nhau nếu có một cặp nam-nữ hát với nhau ở chương trình này nhưng không hát với nhau ở chương trình kia. Liên hoan song ca chỉ kết thúc khi tất cả các chương trình khác nhau có thể có đều được biểu diễn, mỗi chương trình được biểu diễn đúng một lần.

a) Một chương trình được gọi là lệ thuộc vào học sinh $$X$$ nếu như hủy tất cả các bài song ca mà $$X$$ tham gia thì có ít nhất một học sinh khác không được hát bài nào trong chương trình đó. Chứng minh rằng trong tất cả các chương trình lệ thuộc vào $$X$$ thì số chương trình có số lẻ bài hát bằng số chương trình có số chẵn bài hát.

b) Chứng minh rằng ban tổ chức liên hoan có thể sắp xếp các buổi biểu diễn sao cho số các bài hát tại hai buổi biểu diễn liên tiếp bất kỳ không cùng tính chẵn lẻ.

**Lời giải.** a) Ta đánh số các học sinh nữ theo thứ tự từ 1 đến $$m$$ và các học sinh nam từ 1 đến $$n$$. Ứng với mỗi chương trình văn nghệ, ta biểu diễn việc ghép cặp của các cặp nam nữ song ca thành một bảng $$m \times n$$ gồm $$m$$ hàng $$n$$ cột. Bảng sẽ được đánh số 1 hoặc 0, trong đó ô nằm ở hàng $$i$$ cột $$j$$ được điền số:

- Số 1 nếu bạn học sinh nữ thứ $$i$$ và bạn học sinh nam thứ $$j$$ có hát song ca với nhau.
- Số 0 nếu bạn học sinh nữ thứ $$i$$ và bạn học sinh nam thứ $$j$$ không hát song ca với nhau.

$$\begin{array}{|c|c|c|c|c|}
\hline
0 & 0 & 1 & 0 & 1 \\
\hline
1 & 1 & 0 & 0 & 0 \\
\hline
0 & 0 & 1 & 0 & 0 \\
\hline
1 & 0 & 1 & 1 & 1 \\
\hline
1 & 0 & 1 & 1 & 1 \\
\hline
\end{array}$$

Một bảng gọi là tốt nếu trên mỗi hàng và mỗi cột đều phải có ít nhất một số 1. Rõ ràng theo đề bài thì tất cả các bảng biểu diễn cho chương trình đều là tốt vì học sinh nào cũng có biểu diễn.

Xét một học sinh $$X$$ nào đó, giả sử đó là nữ; trường hợp học sinh nam chứng minh tương tự. Chương trình nào đó lệ thuộc học sinh $$X$$ nếu như trên bảng tương ứng của nó, tồn tại ít nhất 1 cột có đúng một số 1 nằm trên hàng của $$X$$, ta gọi bảng này là lệ thuộc $$X$$ và cột như thế là cột lệ thuộc $$X$$.

Ta cần chứng minh rằng, trong các bảng lệ thuộc $$X$$, số bảng có số các số 1 chẵn bằng số bảng có số các số 1 lẻ.

Thật vậy, xét trường hợp trong bảng có $$k$$ cột lệ thuộc $$X$$ thì rõ ràng $$k < n$$ vì nếu không, ngược lại, $$k = n$$ thì toàn bộ các ô trên hàng $$X$$ đều là 1, còn tất cả các ô còn lại của bảng đều là 0. Do $$m \geqslant 2$$ nên tồn tại một dòng toàn là số 0, mâu thuẫn.

Với $$k < n$$, ta bỏ $$k$$ cột đó ra khỏi bảng thì trên bảng sẽ mất đi đúng $$k$$ số 1. Mỗi ô trong $$n - k$$ ô còn lại của hàng $$X$$ sẽ được điền số 0 hoặc 1 tùy ý vì các cột còn lại đều còn ít nhất một số 1 nữa không thuộc hàng $$X$$. Do đó, nếu ta bỏ luôn hàng $$X$$ đi thì bảng còn lại vẫn là tốt. Suy ra số bảng lệ thuộc $$X$$ trong trường hợp này sẽ là $$2^{n-k}$$ nhân với số lượng bảng tốt có kích thước $$(m - 1) \times (n - k)$$ còn lại. Trong mỗi bảng đó, ta chọn một ô bất kỳ của hàng $$X$$ và thay đổi số từ $$0 \to 1, 1 \to 0$$ thì sẽ dẫn đến thay đổi tính chẵn lẻ của số các số 1 trên bảng. Do đó, rõ ràng tồn tại một song ánh đi từ tập hợp các bảng lệ thuộc $$X$$ có số các số 1 chẵn đến tập hợp các bảng lệ thuộc $$X$$ có số các số 1 lẻ.

Do đó, số lượng hai loại bảng này là bằng nhau. Ứng với mỗi $$k = 1, \dots, n - 1$$ và các cách chọn $$k$$ cột phụ thuộc $$X$$ thì số lượng bảng có số 1 lẻ và chẵn đều bằng nhau, vì thế nên tổng số bảng có số các số 1 lẻ bằng với bảng có số các số 1 chẵn. Ta có điều phải chứng minh.

b) Tiếp theo, ta đặt $$f(m, n)$$ và $$g(m, n)$$ lần lượt là số các bảng tốt $$m \times n$$ có chẵn và lẻ các số 1. Xét một học sinh nữ tùy ý, đặt là $$X$$. Ta xét các trường hợp sau:

- Nếu tồn tại một cột nào đó lệ thuộc $$X$$ thì theo câu a, số bảng có số các 1 chẵn bằng số bảng có số các số 1 lẻ, đặt giá trị này là $$h(m, n)$$.
- Nếu không tồn tại cột nào lệ thuộc $$X$$ thì bỏ hàng tương ứng của $$X$$ đi, ta còn lại một bảng tốt có $$m - 1$$ hàng, $$n$$ cột. Mặt khác, số trường hợp mà hàng $$X$$ có số lẻ và có số chẵn ô điền số 1 lần lượt là

$$L = \sum_{a \equiv 1 \pmod 2} C_n^a \quad \text{và} \quad C = \sum_{a \equiv 0 \pmod 2,\, a > 0} C_n^a \quad (\text{do hàng } X \text{ không thể toàn là số } 0).$$

Ta biết rằng $$(1 + x)^n = C_n^0 + C_n^1 x + C_n^2 x^2 + \dots + C_n^n x^n$$ nên với $$x = -1$$, ta có ngay $$L = C + 1$$. Chú ý là tính chẵn lẻ của số các số 1 thuộc dòng $$X$$ sẽ quyết định đến tính chẵn lẻ của bảng còn lại nên ta có công thức truy hồi sau:

$$\begin{cases}
f(m, n) = h(m, n) + L \cdot g(m - 1, n) + C \cdot f(m - 1, n) \\
g(m, n) = h(m, n) + L \cdot f(m - 1, n) + C \cdot g(m - 1, n)
\end{cases}$$

Do đó:

$$f(m, n) - g(m, n) = (L - C)\left[g(m - 1, n) - f(m - 1, n)\right] = g(m - 1, n) - f(m - 1, n).$$

Lặp lại quá trình này đến khi số hàng và số cột nhỏ nhất có thể, tức là $$m = n = 2$$, ta có

$$f(m, n) - g(m, n) = (-1)^{m+n-4}\left[f(2, 2) - g(2, 2)\right].$$

Đếm trực tiếp, ta thấy có $$f(2, 2) = 3$$, $$g(2, 2) = 4$$ nên suy ra

$$f(m, n) - g(m, n) = (-1)^{m+n-3}.$$

Từ đó ta thấy rằng hiệu số lượng của hai loại bảng không vượt quá 1 và có thể sắp xếp các bảng theo thứ tự chẵn, lẻ đan xen để được điều kiện đề bài. Ta cũng có điều phải chứng minh.

Để tiến hành xử lý bài toán, ta cần phải tìm cách mô hình hóa nó thành dạng thích hợp, trong đó, mọi ràng buộc đều có thể biểu diễn được. Ở đây, việc lập thành bảng nhị phân cho một chương trình cụ thể như trên có lẽ là lựa chọn sáng sủa, đơn giản nhất. Cách này cũng quen thuộc với hầu hết các học sinh vì bài toán về tô màu bảng, điền số trên bảng cũng tương đối quen thuộc (ít nhất là trong đề kiểm tra của Viện Toán trong tháng 12 vừa qua cũng có một bài như thế).

Bên cạnh đó, ta cũng có thể dùng các cách tiếp cận khác như:

- Dùng bipartite graph hay còn gọi là đồ thị lưỡng phân, đồ thị 2 phe rồi thao tác trên các đỉnh và cạnh.
- Dùng cách chia thành các bộ (nam, nữ, chương trình) rồi đếm bằng 2 cách và tính tổng, hoặc cách nói khác là xét hàm số $$f(a, b, c) : (A \times B \times C) \to \{0, 1\}$$ với $$A, B, C$$ lần lượt là tập hợp nữ, nam và các chương trình.

Suy cho cùng, các cách này cũng là song ánh, chuyển đổi cách tiếp cận nhưng bản chất vẫn thế: bảng tốt chính là một ma trận cạnh kề của đồ thị và nó cũng chính là tổng hợp các giá trị mà hàm ở trên nhận được với cùng một giá trị $$c \in C$$.

Một nhận xét cơ bản nhưng mang tính quyết định trong cả hai ý a và b của bài toán là: Trong các tập hợp con của một tập hợp có $$n \geqslant 1$$ phần tử, số tập hợp con có lẻ phần tử bằng số tập hợp con có chẵn phần tử và cùng bằng $$2^{n-1}$$. Ý này có thể giải quyết dễ dàng bằng song ánh hoặc đếm trực tiếp và dùng nhị thức Newton.

So sánh với các bài toán trong những năm gần đây, có thể coi đây là bài toán mà phần a hỗ trợ rất tốt cho phần b với việc chia một "trường hợp lớn" thành hai trường hợp nhỏ. Phần a vừa có tác dụng gợi ý, vừa đóng góp một phần vào lập luận của phần b. Cái khó của bài toán này có lẽ ở chỗ sử dụng ý tưởng truy hồi quy nạp, và đi đến cùng.

Chúng ta sẽ đặt ra câu hỏi sau đây một cách tự nhiên: "Có tất cả bao nhiêu chương trình trong liên hoan văn nghệ?" Đây là một bài toán không dễ và không cho ra kết quả dạng tường minh nhưng có thể đã có thí sinh nào đó mà trong bài thi của mình, đã cố gắng đếm số lượng này.

Ta có thể giải quyết bằng nguyên lý bù trừ như sau (ta vẫn xét bảng có $$m$$ hàng và $$n$$ cột): Ta gọi một bảng mà mỗi hàng đều có ít nhất một số 1 là bảng "tốt theo hàng", gọi tập hợp các bảng này là $$P$$. Gọi $$A$$ là tập hợp các bảng tốt theo hàng nhưng lại có một cột nào đó không có số 1 nào, $$A_i$$ là tập hợp các bảng tốt theo hàng nhưng cột thứ $$i$$ lại không có số 1 nào. Ta thấy:

$$A = A_1 \cup A_2 \cup A_3 \cup \dots \cup A_n.$$

Rõ ràng số bảng tốt cần tìm chính là $$\lvert P\rvert - \lvert A\rvert$$. Trước hết, ta tính số bảng tốt theo hàng. Chú ý rằng mỗi ô có hai cách điền là 0 hoặc 1 nên hàng có $$n$$ ô sẽ có $$2^n$$ cách, tuy nhiên, loại trừ trường hợp tất cả các ô đều là 0 ra thì có $$2^n - 1$$ cách. Các hàng khác cũng tương tự thế nên có tổng cộng $$(2^n - 1)^m$$ bảng tốt theo hàng hay $$\lvert P\rvert = (2^n - 1)^m$$. Do các cột bình đẳng với nhau nên ta có thể đếm đại diện một trường hợp nào đó để suy ra các trường hợp còn lại.

Giả sử có $$k$$ cột nào đó trong các cột $$1, 2, 3, \dots, n$$ là không chứa số 1 nào với $$1 \leqslant k < n$$. Trên mỗi hàng sẽ còn lại $$n - k$$ ô để điền vào các số 0 hoặc 1 sao cho có ít nhất một số 1 (do $$k$$ ô thuộc các cột kia đều được điền số 0), số cách điền cho mỗi hàng là $$2^{n-k} - 1$$ và cho cả bảng là $$(2^{n-k} - 1)^m$$. Từ đó, theo nguyên lý bù trừ, ta có

$$|A| = |A_1 \cup A_2 \cup A_3 \cup \dots \cup A_n| = \sum_{k=1}^{n} C_n^k (-1)^k \left(2^{n-k} - 1\right)^m.$$

Do đó, ta được số bảng tốt cần tìm là:

$$(2^n - 1)^m - \sum_{k=1}^{n} C_n^k (-1)^k (2^{n-k} - 1)^m = \sum_{k=0}^{n} C_n^k (-1)^k (2^{n-k} - 1)^m.$$

Với tính bình đẳng của $$m, n$$, ta cũng suy ra được kết quả sau:

$$\sum_{k=0}^{n} C_n^k (-1)^k (2^{n-k} - 1)^m = \sum_{k=0}^{m} C_m^k (-1)^k \left(2^{m-k} - 1\right)^n.$$

Dưới đây là một số bài tập áp dụng:

**Bài toán 22.** Cho các số thực dương phân biệt $$x_1, x_2, x_3, \dots, x_n$$. Chứng minh rằng tồn tại số thực $$a$$ sao cho các tổng sau $$a + x_1, a + x_2, a + x_3, \dots, a + x_n$$ đều là các số vô tỉ.

**Bài toán 23 (Russia, 1996).** Ở Duma, có 1600 đại biểu tham gia vào 16000 ủy ban và mỗi ủy ban có đúng 80 người tham gia. Chứng minh rằng, trong các ủy ban trên, có 2 ủy ban nào đó mà có ít nhất 4 đại biểu tham gia chung.

**Bài toán 24 (CMO, 1996).** Có 8 ca sĩ tham gia văn nghệ với tổng cộng $$m$$ buổi hòa nhạc. Mỗi buổi có 4 ca sĩ tham gia và số lần tham gia của mỗi cặp ca sĩ là như nhau. Tính giá trị nhỏ nhất của $$m$$.

---

### 2.3. Chuyển đổi mô hình

Trên thực tế, nhiều bài toán có thể có sự chuyển đổi qua lại giữa việc phát biểu dạng tập hợp như trên và việc xây dựng mô hình. Điển hình như bài toán trong đề VMO ở trên có thể đã xuất phát từ một bài toán trong đồ thị nào đó để xây dựng theo tình huống thực tế ở trên. Việc chuyển đổi mô hình đó có tinh tế hay không tùy thuộc vào tình huống sử dụng tương đồng bao nhiêu so với bài toán gốc.

Xuất phát từ bài toán quen thuộc: "Chứng minh rằng không thể lát một nền nhà $$10 \times 10$$ bằng các viên gạch $$1 \times 4$$."

Cách giải của bài này là tô màu các ô có dạng (lẻ, lẻ) trong bảng, như thế thì tô được 25 ô. Tuy nhiên, mỗi viên gạch $$1 \times 4$$ như trên phải chiếm 2 ô được tô màu, tức là số ô được tô màu nằm trong đó phải chẵn. Điều mâu thuẫn này cho thấy ta không thể lát gạch nền nhà theo cách trên được.

Bài toán này có thể thay số 10 (số chẵn nhưng không chia hết cho 4) thành các số tương tự như $$50, 2010, 2014, \dots$$ thì vẫn cho câu trả lời tương tự với cách giải tương tự.

Ta thử thay đổi bài toán theo kiểu nối các điểm trong mặt phẳng để thu được bài toán sau:

**Bài toán 25.** Trong mặt phẳng, cho tập hợp $$A$$ gồm $$2010^2$$ điểm phân biệt được đánh số từ 1 đến $$2010^2$$ sao cho ba điểm bất kì nào trong chúng cũng không thẳng hàng. Một tứ giác (lồi hoặc lõm) được gọi là "đẹp" nếu các đỉnh của nó thuộc $$A$$ và được đánh số bằng 4 số thỏa mãn một trong hai điều kiện sau:

- Đó là 4 số tự nhiên cách nhau 2010 đơn vị.
- Đó là 4 số tự nhiên liên tiếp và nếu trong đó có chứa số chia hết cho 2010 thì số đó phải là lớn nhất.

Nối tất cả các điểm thuộc tập hợp $$A$$ lại với nhau sao cho điểm nào thuộc $$A$$ cũng thuộc đúng một tứ giác. Tìm số lớn nhất tứ giác "đẹp" được tạo thành.

Rõ ràng cách nối các điểm như trên có thể được mô phỏng bằng 4 số nằm trên một viên gạch $$1 \times 4$$ như trên. Ta có thể giải chi tiết bài toán này như sau:

**Lời giải.** Xét một bảng ô vuông gồm $$2010 \times 2010$$ ô vuông con được điền các số theo thứ tự từ trên xuống và từ trái sang như sau:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 2 & 3 & \dots & 2009 & 2010 \\
\hline
2011 & 2012 & 2013 & \dots & 4019 & 4020 \\
\hline
4021 & 4022 & 4023 & \dots & 6029 & 6030 \\
\hline
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
\hline
\dots & \dots & \dots & \dots & \dots & 2010^2 \\
\hline
\end{array}$$

Trước hết, ta sẽ chứng minh rằng không thể chia tất cả $$2010^2$$ điểm đã cho thành các tứ giác "đẹp" được. Rõ ràng 4 số trên các đỉnh của các tứ giác "đẹp" tương ứng với 4 số bị che đi trên bảng ô vuông khi đặt một mảnh bìa hình chữ nhật kích thước $$1 \times 4$$ vào đó. Ta sẽ chứng minh rằng không thể che hết toàn bộ bảng ô vuông này bằng các hình chữ nhật $$1 \times 4$$. Thật vậy, ta tô màu các ô vuông nằm ở cột chẵn và hàng chẵn. Do bảng có $$2010^2$$ ô vuông nên số ô vuông bị tô màu là $$\frac{2010^2}{4}$$, là số lẻ.

Giả sử ngược lại rằng ta có thể lấp kín được cả bảng ô vuông bằng các mảnh bìa. Khi đó, mỗi mảnh bìa sẽ che đi hoặc hai ô vuông hoặc không có ô vuông nào của bảng ô vuông, tức là luôn có một số chẵn ô vuông bị che đi; do đó, số ô vuông bị che đi trên bảng là một số chẵn. Từ đó ta thấy có mâu thuẫn. Do đó, không thể che hết bảng ô vuông này bằng các hình chữ nhật $$1 \times 4$$ được.

Bây giờ, gọi $$k$$ là số tứ giác đẹp lớn nhất cần tìm thì $$k \leqslant 1010024$$. Ta sẽ chứng minh $$k = 1010024$$ bằng cách chỉ ra cách dùng các mảnh bìa che kín bảng ô vuông. Thật vậy, chia bảng ô vuông thành hai phần:

- Phần 1 gồm 2008 cột đầu, ta xếp các mảnh bìa theo các hàng, mỗi hàng có đúng 502 mảnh bìa. Khi đó, ta sẽ có thể che kín hết phần 1 bởi các mảnh bìa.
- Phần 2 gồm 2 cột cuối, ta xếp nối tiếp các mảnh bìa từ trên xuống dưới thì cuối cùng sẽ còn lại một ô vuông $$2 \times 2$$ ở góc dưới cùng của bảng.

Như vậy, ta dùng $$1010024$$ mảnh bìa che được tối đa $$2010^2 - 4$$ ô vuông của bảng. Từ đó, ta thấy, số tứ giác "đẹp" lớn nhất cần tìm là $$k = 1010024$$.

---

Chúng ta thử xét bài toán sau: Có bao nhiêu cách lát một hình chữ nhật kích thước $$2 \times n$$ bởi các viên gạch: hình chữ I (hình chữ nhật kích thước $$1 \times 2$$) và hình chữ L (hình vuông $$2 \times 2$$ bỏ đi một ô)? Nếu thay hình chữ nhật $$2 \times n$$ bằng một hình khác thì số cách lát thu được sẽ là bao nhiêu?

Qua đó, ta thấy rằng việc chuyển đổi các mô hình, từ các điểm, các hình trong mặt phẳng đến các số trong một tập hợp và ngược lại giúp cho bài toán có một dáng vẻ mới khá thú vị. Chúng ta thử nhắc đến một bài toán trong kì thi IMO 1983: Tô tất cả các điểm nằm trên cạnh của tam giác đều bởi hai màu là xanh và đỏ. Hỏi với mọi cách tô màu như thế, có luôn tồn tại một tam giác vuông có ba đỉnh được tô cùng màu hay không?

![Tam giác đều với các điểm chia tỉ số 2 : 1](/public/epsilon/so-01/figures/hinh-7-6-tam-giac-deu-imo-1983.svg)

Bài toán này có thể giải quyết không quá khó khăn bằng cách xét các điểm chia các cạnh của tam giác $$ABC$$ theo tỉ số $$2 : 1$$, có khá nhiều tam giác vuông được tạo thành từ 6 điểm này và nhờ vậy mà ta có thể áp dụng nguyên lí Dirichlet để giải quyết bài toán. Tuy nhiên, nếu chúng ta thay đổi cách phát biểu thành tọa độ trong mặt phẳng thì bài toán sẽ thú vị hơn nhiều.

Trong mặt phẳng tọa độ $$Oxy$$, một tam giác đều $$ABC$$ có tọa độ của các đỉnh lần lượt là $$A\left(0, \sqrt{3}\right)$$, $$B(-1, 0)$$, $$C(1, 0)$$ thì phương trình đường thẳng chứa các cạnh $$AB, AC$$ có thể viết là $$\left\lvert\sqrt{3}x\right\rvert + y = \sqrt{3}$$, đường thẳng chứa cạnh $$BC$$ trùng với trục $$Ox$$. Hơn nữa, rõ ràng độ dài của $$BC$$ có thể thay bằng một số bất kì nào khác nên ta có bài toán sau:

**Bài toán 26.** Trong mặt phẳng tọa độ $$Oxy$$, xét phần mặt phẳng giới hạn bởi đồ thị của $$y = \sqrt{3}(a - \lvert x\rvert)$$, trong đó $$a > 0$$ và trục hoành. Gọi $$S$$ là tập hợp các điểm nằm trên biên của miền đó. Chứng minh rằng với mọi cách chia $$S$$ thành hai tập hợp con rời nhau thì luôn tồn tại ba điểm là đỉnh của một tam giác vuông.

Cách giải bài này cũng hoàn toàn tương tự như bài kia. Vấn đề mấu chốt ở đây là nhìn nhận được bao lồi ở trên thực chất là một tam giác đều và cách chia tập con cũng giống như việc tô các điểm bởi hai màu.

Xuất phát từ bài toán phân hoạch số nguyên: "Hỏi có bao nhiêu cách biểu diễn số nguyên dương $$n$$ thành tổng có tính thứ tự của các số nguyên dương không vượt quá $$k$$?", ta có thể phát biểu thành một bài toán khá thú vị như sau:

**Bài toán 27.** Cho một cây $$k$$-phân đầy đủ mà mỗi đỉnh không phải lá đều có đúng $$k$$ đỉnh con. Mỗi cạnh nối 1 đỉnh với các đỉnh con của nó được đánh số từ 1 đến $$k$$. Hỏi có bao nhiêu đường đi từ gốc đến lá sao cho tổng các số đánh trên các cạnh thuộc đường đi đúng bằng $$n$$?

Tất nhiên có nhiều cách để chuyển mô hình mà cách đặc sắc, thú vị nhất vẫn là chuyển đổi theo graph, tuy nhiên, đó là một câu chuyện dài khác. Ở đây, ta chỉ xét một số mô hình chuyển đổi và bài toán mô phỏng một góc độ nào đó của vấn đề này.

---

## 3. Khai thác và mở rộng bài toán

Trong phần này, ta sẽ xét một số bài toán đơn giản và từ đó phát triển lên thành các bài khó dần dần hoặc các dạng liên quan. Khai thác các bài toán luôn giúp ta chủ động hơn trong quá trình xử lý các bài toán, không sợ gặp các dạng Toán lạ và có thể tìm được các liên kết giữa bài toán mới với những hiểu biết có sẵn của mình.

**Bài toán 28 (Một số vấn đề về tô màu và điền số).**

1) Bàn cờ $$7 \times 7$$ có các ô được điền các số là $$-1, 1$$. Hỏi có xảy ra trường hợp tổng các số ở các hàng, cột và đường chéo đều phân biệt hay không?

Không thể xảy ra do giá trị của các tổng nhận được là từ $$-7$$ đến $$7$$, có 15 số; trong khi các giá trị cần phân biệt của 7 hàng, 7 cột và 2 đường chéo thì có đến 16.

2) Câu hỏi tương tự nếu không tính hai đường chéo.

Ta chứng minh được trường hợp trên cũng không thể xảy ra do các tổng trên chỉ nhận giá trị lẻ từ $$-7$$ đến $$7$$. Rõ ràng có tất cả 8 giá trị như thế là $$-7, -5, -3, -1, 1, 3, 5, 7$$.

3) Tương tự 2) nhưng tìm số giá trị phân biệt lớn nhất mà các tổng của hàng và của cột có thể nhận được.

Ta sẽ xây dựng một bảng để chỉ ra rằng tồn tại một bảng số có thể nhận 8 giá trị đã liệt kê ở trên như sau:

$$\begin{array}{|r|r|r|r|r|r|r|}
\hline
1 & 1 & 1 & 1 & 1 & 1 & -1 \\
\hline
1 & 1 & 1 & 1 & 1 & -1 & -1 \\
\hline
1 & 1 & 1 & 1 & -1 & -1 & -1 \\
\hline
1 & 1 & 1 & -1 & -1 & -1 & -1 \\
\hline
1 & 1 & -1 & -1 & -1 & -1 & -1 \\
\hline
1 & 1 & -1 & -1 & -1 & -1 & -1 \\
\hline
1 & -1 & -1 & 1 & 1 & -1 & -1 \\
\hline
\end{array}$$

Ta thấy rằng 6 cột đầu nhận các giá trị lẻ từ 7 đến $$-3$$, cột cuối nhận giá trị là $$-7$$; trong khi đó, hàng cuối nhận giá trị là $$-5$$ nên thỏa mãn.

4) Câu hỏi tương tự 3) nhưng thay bảng $$7 \times 7$$ bởi $$2015 \times 2015$$.

Từ bài toán trên, ta dự đoán kết quả là 2016. Vấn đề là phân bố các số thích hợp sao cho đảm bảo nhận đủ 2016 số. Ta có thể áp dụng ý tưởng xây dựng cho bảng $$7 \times 7$$ vào bài toán này; cụ thể là cho các cột nhận các giá trị thích hợp từ 2015 đến $$-2011$$, thêm số $$-2015$$ ở cột cuối. Chú ý rằng số còn lại là $$-2013$$ tạo thành bởi 2014 số $$-1$$ và 1 số 1 và được sắp xếp cho xuất hiện ở hàng cuối bằng cách đưa các số $$-1$$ ở mỗi cột xuống cuối là hoàn tất.

5) Vẫn là vấn đề điền số vào bảng $$7 \times 7$$ nhưng giờ ta sẽ quan tâm đến tích. Hỏi có thể xảy ra trường hợp tích các số thuộc các hàng đều là 1 và các cột đều là $$-1$$ hay không?

Không được do nếu lấy tích của các hàng nhân lại với nhau thì được $$A = -1$$ (hoặc ngược lại); còn lấy tích của các số của các cột nhân lại với nhau thì được $$B = 1$$. Tuy nhiên, $$A, B$$ lại đều là tích của tất cả các số trên bảng nên vô lý.

6) Câu hỏi tương tự 5) nhưng thay điều kiện thành tích mỗi hàng và mỗi cột đều là 1. Hỏi có bao nhiêu bảng như thế?

Ta thấy rằng trong tình huống này, bảng là tồn tại (vì ít nhất, ta có bảng gồm toàn số 1). Quan sát cách điền vào bảng với kích thước nhỏ hơn, chẳng hạn $$3 \times 3, 4 \times 4, \dots$$ ta thấy rằng việc điền số chỉ phụ thuộc vào bảng con ở góc trên bên trái; hàng cuối và cột cuối đều có thể điền một cách xác định và duy nhất (chú ý rằng ô ở cuối cùng điền được). Từ đây suy ra số bảng cần tìm là $$2^{36}$$ (do mỗi ô của bảng ở trên có hai cách điền là 1 hoặc $$-1$$).

7) (Đề thi thử VMO Viện Toán) Cho bảng $$m \times n$$ với $$m, n \in \mathbb{Z}^+$$. Hỏi có bao nhiêu cách tô màu các ô vuông của bảng sao cho số lượng ô được tô ở mỗi cột và mỗi hàng đều chẵn?

Rõ ràng bài này với bài trên là một, chẳng qua khác nhau ở cách xây dựng vấn đề. Bằng cách lặp lại lập luận tương tự, ta có đáp số là $$2^{(m-1)\times(n-1)}$$.

8) (Colombia MO) Có bao nhiêu cách điền số vào bàn cờ kích thước $$8 \times 8$$ bởi các số $$-1$$ và 1 sao cho tổng các số ở các hình vuông con $$2 \times 2$$ đều bằng 0?

Tương tự ý tưởng của hai bài trên nhưng ở đây, yếu tố quyết định không phụ thuộc vào bảng ô vuông như trên nữa mà lại là một hàng nào đó của bảng, chẳng hạn là hàng đầu tiên. Nếu hàng đó có các số $$-1, 1$$ xen kẽ nhau thì rõ ràng các hàng còn lại cũng sẽ được điền tương tự hoặc ngược lại và như thế thì mỗi hàng sẽ có hai cách điền, ta sẽ có $$2^8$$ cách điền.

Trong trường hợp tồn tại hai số giống nhau đứng cạnh nhau thì dễ thấy các số còn lại xác định duy nhất theo hàng đó, ở đây ta có $$2^8 - 2$$ cách điền (loại đi hai cách điền xen kẽ). Vậy tổng cộng có $$2^8 + 2^8 - 2 = 510$$ cách điền.

Còn lại là hai bài tập tự luyện:

9) Có bao nhiêu cách điền số vào bàn cờ $$4 \times 4$$ bởi số $$-1$$ và 1 sao cho tổng các số ở mỗi hàng và mỗi cột đều bằng 0?

10) (AIME, 2007) Có bao nhiêu cách tô màu 12 ô của bảng $$6 \times 4$$ sao cho mỗi hàng có hai ô và mỗi cột có ba ô được tô?

---

**Bài toán 29 (Về tập con và hoán vị).**

1) Cho tập hợp $$S = \{1, 2, 3, \dots, 2n\}$$. Hỏi có bao nhiêu tập con $$T$$ của $$S$$ sao cho $$T$$ không chứa hai phần tử $$a, b$$ mà $$\lvert a - b\rvert = n$$?

Ta chia các số vào bảng như bên dưới:

$$\begin{array}{|c|c|c|c|c|}
\hline
1 & 2 & 3 & \dots & n \\
\hline
n+1 & n+2 & n+3 & \dots & 2n \\
\hline
\end{array}$$

Rõ ràng mỗi cột sẽ cho ta 3 cách tạo tập con là: chỉ chọn số ở trên, chỉ chọn số ở dưới hoặc không chọn số nào cả. Chú ý thêm rằng chúng có một yếu tố quan trọng là các cột độc lập với nhau nên đáp số bài toán sẽ là $$3^n$$.

2) Câu hỏi tương tự nếu thay điều kiện là $$a + b = 2n + 1$$.

Xây dựng bảng tương tự nhưng đổi việc ghép cặp trong các cột lại (các số $$i$$ và $$2n + 1 - i$$ sẽ được ghép với nhau), đáp số bài toán vẫn là $$3^n$$.

3) Câu hỏi tương tự 1) nếu thay $$2n$$ bởi số $$n$$ tùy ý, cụ thể là: Cho tập hợp $$S = \{1, 2, 3, \dots, n\}$$. Hỏi có bao nhiêu tập con $$T$$ của $$S$$ sao cho $$T$$ không chứa hai phần tử $$a, b$$ mà $$\lvert a - b\rvert = \left[\frac{n}{2}\right]$$?

Ta xét hai trường hợp:

- Nếu $$n = 2m$$ là số chẵn thì tương tự 1, đáp số là $$3^m$$.
- Còn nếu $$n = 2m + 1$$ là số lẻ thì rõ ràng các số trong bộ $$(1, m + 1, 2m + 1)$$ sẽ có liên hệ với nhau; ta thấy có 5 cách chọn cho các số trong bộ này: chọn từng số hoặc không chọn số nào hoặc chọn số 1 và $$2m + 1$$; các số còn lại vẫn như cũ. Đáp số là $$5 \cdot 3^{m-1}$$.

4) Câu hỏi tương tự 2) nếu thay $$2n$$ bởi $$n$$ tùy ý.

Trong trường hợp chẵn, đáp số vẫn như cũ; nếu $$n = 2m + 1$$ lẻ, ta thấy số $$m + 1$$ có được chọn vào tập con hay không cũng không ảnh hưởng nên đáp số là $$2 \cdot 3^m$$.

5) Giải lại câu đầu tiên bằng cách sử dụng nguyên lý bù trừ.

Ta thấy rằng ý tưởng chia bảng như trên là một dạng xây dựng mô hình khá tốt. Tuy nhiên, ta hoàn toàn có thể sử dụng một cách đếm tự nhiên là dùng nguyên lý bù trừ để thực hiện công việc này.

Gọi $$A$$ là tập hợp các tập con chứa ít nhất một cặp số $$(a, b)$$ mà $$\lvert a - b\rvert = n$$. Gọi $$A_i$$ là tập con có chứa cặp $$(i, i + n)$$ với $$1 \leqslant i \leqslant n$$. Khi đó, ta có

$$A = A_1 \cup A_2 \cup A_3 \cup \dots \cup A_n.$$

Theo nguyên lý bù trừ thì:

$$|A| = \sum_{\text{1 tập}} |A_i| - \sum_{\text{2 tập}} |A_i \cap A_j| + \sum_{\text{3 tập}} |A_i \cap A_j \cap A_k| - \dots$$

Tuy nhiên, do tính bình đẳng nên ta chỉ cần tính đại diện một tập hợp nào đó. Ta có $$\lvert A_1\rvert = 2^{2n-2}$$ (do đã cố định hai số 1 và $$n + 1$$ vào tập con, các phần tử còn lại có 2 cách chọn là thuộc tập con hay là không). Tương tự $$\lvert A_1 \cap A_2\rvert = 2^{2n-4}$$ và cứ như thế. Khi đó, số tập hợp con cần tính sẽ là:

$$2^{2n} - |A| = 2^{2n} - C_n^1 2^{2n-2} + C_n^2 2^{2n-4} - C_n^3 2^{2n-6} + \dots + C_n^n (-1)^n 2^0.$$

Chú ý rằng tổng cuối chính là khai triển nhị thức Newton của $$(2^2 - 1)^n = 3^n$$.

6) (IMO, 1989) Câu hỏi tương tự nếu thay tập con bởi hai phần tử liên tiếp của hoán vị. Chứng minh rằng số hoán vị này nhiều hơn số hoán vị không thỏa mãn tính chất tương ứng.

Ta cũng thực hiện việc đặt tương tự trên và được kết quả là

$$C_n^1 \cdot 2 \cdot (2n - 1)! - C_n^2 \cdot 2^2 \cdot (2n - 2)! + C_n^3 \cdot 2^3 \cdot (2n - 3)! - \dots$$

Tuy nhiên, để đánh giá trực tiếp cho tổng này là không dễ. Ta có thể "cắt" tổng ngay đoạn trừ và đưa về đánh giá:

$$C_n^1 \cdot 2 \cdot (2n - 1)! - C_n^2 \cdot 2^2 \cdot (2n - 2)! > \frac{1}{2} \cdot (2n!).$$

Tuy nhiên, điều này có thể được thực hiện dễ dàng bằng các biến đổi đại số.

7) Với $$n \geqslant 2$$, tính số hoán vị của $$a_1, a_2, a_3, \dots, a_n$$ của các số $$\{1, 2, 3, \dots, n\}$$ thỏa $$a_{i+1} - a_i \leqslant 1$$ với mọi $$i = 1, 2, 3, \dots, n - 1$$.

Gọi $$S_n$$ là số các hoán vị dạng này. Giả sử $$a_i = n$$ thì do điều kiện $$a_{i+1} - a_i \leqslant 1$$ nên $$a_{i-1} = n - 1$$ và cứ thế, suy ra $$a_1 = n - i$$, các số còn lại là $$1, 2, 3, \dots, n - i - 1$$ tạo thành hoán vị thỏa mãn điều kiện đã cho nhưng có $$n - i - 1$$ phần tử và là $$S_{n-i-1}$$. Do $$1 \leqslant i \leqslant n$$ nên ta có

$$S_n = \sum_{i=0}^{n-1} S_{n-i} = S_1 + S_2 + S_3 + \dots + S_{n-1}.$$

Ta cũng có $$S_1 = 0, S_2 = 2$$ nên bằng quy nạp, ta chứng minh được $$S_n = 2^{n-1}$$ với mọi $$n \geqslant 1$$.

8) (Đề chọn đội tuyển KHTN, 2010) Câu hỏi tương tự 7) nhưng bổ sung thêm điều kiện $$a_i \neq i$$ với mọi $$i = 1, 2, 3, \dots, n$$.

Đây là một bài khó và để tìm được đáp số đúng cũng vô cùng rắc rối. Để giải quyết, ta sẽ đếm các hoán vị thỏa mãn điều kiện ở bài 7) nhưng không thỏa mãn điều kiện ở bài 8), đặt là điều kiện $$T$$, tức là trong hoán vị có ít nhất một chỉ số $$i$$ mà $$a_i = i$$.

Ta thấy rằng nếu tồn tại $$i \neq j$$ mà $$a_i = i, a_j = j$$ thì với mọi $$k$$ mà $$i \leqslant k \leqslant j$$ thì $$a_k = k$$. Gọi $$x, y$$ lần lượt là số nhỏ nhất, lớn nhất thỏa mãn $$a_i = i$$, $$1 \leqslant i \leqslant n$$ với $$1 \leqslant x < y \leqslant n$$. Ta nhận xét rằng với các số $$a_k$$ mà $$k < x$$ thì chỉ có thể nhận các giá trị từ $$y + 1$$ đến $$n$$; tương tự, với các số $$a_k$$ mà $$k > y$$ thì chỉ có thể nhận các giá trị từ 1 đến $$x - 1$$.

Khi đó, dễ thấy rằng nếu hai đại lượng $$x - 1, n - y$$ khác nhau thì không thể tồn tại cách sắp xếp nên ta phải luôn có $$x - 1 = n - y$$ hay $$x + y = n + 1$$.

Với mỗi $$x$$ mà $$1 \leqslant x \leqslant \left[\frac{n+1}{2}\right]$$, tương tự cách tính số hoán vị thỏa mãn điều kiện bài 7) ở trên, ta thấy số hoán vị thỏa mãn là $$2^{2(x-2)}$$ nếu $$x \geqslant 2$$ và bằng 1 nếu $$x = 1$$. Khi đó, số hoán vị thỏa mãn điều kiện $$T$$ là:

$$1 + \sum_{i=2}^{\left[\frac{n+1}{2}\right]} 2^{2(x-2)} = 1 + \sum_{i=2}^{\left[\frac{n+1}{2}\right]} 4^{x-2} = 1 + \frac{4^{\left[\frac{n+1}{2}\right]} - 1}{3} = \frac{4^{\left[\frac{n+1}{2}\right]} + 2}{3}.$$

Vậy số hoán vị cần tìm chính là:

$$2^{n-1} - \frac{4^{\left[\frac{n+1}{2}\right]-1} + 2}{3}.$$

9) (VMO, 2009) Cho số nguyên dương $$n > 1$$. Kí hiệu $$T$$ là tập hợp $$2n$$ số nguyên dương đầu tiên. Hỏi có bao nhiêu tập con $$S$$ của $$T$$ thỏa mãn tính chất: trong $$S$$ không tồn tại hai số $$a, b$$ mà $$\lvert a - b\rvert \in \{1, n\}$$?

Đáp số của bài toán này là:

$$\frac{\left(3 + 2\sqrt{2}\right)^n \left(1 + \sqrt{2}\right) + \left(3 - 2\sqrt{2}\right)^n \left(1 - \sqrt{2}\right) - 2(-1)^n}{4}.$$

---

**Bài toán 30 (Một số bài toán đếm hình học).**

1) Cho bảng ô vuông $$6 \times 6$$. Có bao nhiêu hình chữ nhật?

Chỉ cần chọn ra 2 hàng, 2 cột trong bảng là được hình chữ nhật, đáp số là $$\left(C_6^2\right)^2$$ (hoặc $$\left(C_7^2\right)^2$$ nếu đếm theo đường kẻ).

2) Câu hỏi tương tự nếu thay hình chữ nhật bởi hình vuông.

Đếm các loại hình vuông kích thước $$1 \times 1, 2 \times 2, \dots, 6 \times 6$$ để phát hiện ra quy luật về số lượng của chúng là $$6^2, 5^2, 4^2, \dots, 1^2$$ rồi cộng lại.

3) Câu hỏi tương tự 1) nếu hình chữ nhật thay bởi tam giác vuông, tam giác vuông cân.

Chú ý số lượng hình vuông gấp 4 lần số tam giác vuông cân và số lượng hình chữ nhật cũng gấp 4 lần số tam giác vuông thông thường.

4) Câu hỏi tương tự nếu thay bởi hình vuông có cạnh không nhất thiết song song với cạnh của hình vuông ban đầu.

Chú ý rằng sẽ có một số hình vuông nghiêng, chúng sẽ nội tiếp trong các hình vuông thông thường. Ta chỉ cần tính xem với mỗi hình vuông thông thường, có tất cả bao nhiêu hình vuông nghiêng là có được câu trả lời.

5) Cho lưới tam giác như hình vẽ bên dưới. Hỏi trong đó có bao nhiêu hình bình hành?

![Lưới tam giác và các hình bình hành](/public/epsilon/so-01/figures/hinh-7-7-luoi-tam-giac.svg)

Ta chiếu các điểm lên một đường thẳng song song với 1 trong các cạnh của tam giác đã cho, giả sử là cạnh $$BC$$. Đếm các hình bình hành có 2 cạnh song song với 2 cạnh còn lại của tam giác ban đầu, giả sử là $$AB, AC$$ bằng cách chọn ra 4 điểm theo thứ tự trên đường thẳng đã chiếu.

Rõ ràng với tam giác có cạnh được chia thành $$n$$ phần thì số cách sẽ là $$C_{n+2}^4$$ nên tổng cộng có tất cả $$3 C_{n+2}^4$$.

6) Cũng lưới tam giác trên, hỏi có bao nhiêu tam giác đều?

Đếm bằng truy hồi và bù trừ, đặt $$S_n$$ là số tam giác trong trường hợp chia cạnh thành $$n$$ phần thì ta có công thức là:

$$\begin{cases}
S(2n) = 3 \cdot S(2n - 1) - 3 \cdot S(2n - 2) + S(2n - 3) + 2 \\
S(2n + 1) = 3 \cdot S(2n) - 3 \cdot S(2n - 1) + S(2n - 2) + 1
\end{cases}$$

Công thức trên có thể hiểu dễ dàng là việc thu nhỏ số cạnh lại 1 đơn vị thì tương ứng với mỗi đỉnh, ta có 1 tam giác; khi thực hiện cộng số tam giác ở các đỉnh thì có phần chung, trừ ra, rồi lại bù vào. Sau cùng, ta cộng thêm tam giác lớn ở ngoài. Tuy nhiên, chú ý rằng trong trường hợp số chẵn, tam giác tạo bởi trung điểm 3 cạnh chưa được xét vào nên thay vì cộng 1, ta cộng thêm 2. Đáp số bài toán sẽ là:

$$\begin{cases}
S(n) = \dfrac{n(n + 2)(2n + 1)}{8}, & n \equiv 0 \pmod 2 \\[8pt]
S(n) = \dfrac{n(n + 2)(2n + 1) - 1}{8}, & n \equiv 1 \pmod 2
\end{cases}$$

7) Câu hỏi tương tự 6) nhưng cho phép vẽ thêm cạnh.

Đáp số của bài toán này khá thú vị. Số tam giác đều bằng $$\frac{1}{3}$$ số hình bình hành và là $$C_{n+2}^4$$.

8) Khi chia một đa giác lồi hoặc lõm có $$n$$ cạnh thành các tam giác thì có bao nhiêu tam giác tổng cộng?

Đáp số bài toán là $$n - 2$$. Có thể chứng minh bằng quy nạp.

9) Hỏi có bao nhiêu cách chia một đa giác lồi thành các tam giác một cách tùy ý?

Đây là một bài toán khá rắc rối, chứng minh bằng quy nạp và đáp số chính là số Catalan nổi tiếng $$\frac{1}{n+1} C_{2n}^n$$ (ứng với đa giác $$(n+2)$$ cạnh).

10) Câu hỏi tương tự 9) nhưng thay tam giác tùy ý bởi tam giác có ít nhất một cạnh là cạnh của đa giác ban đầu?
