---
layout: epsilon_article
issue_slug: "so-07"
slug: "16-bai-toan-hay-loi-giai-dep"
section: "Chuyên mục"
title: "Bài toán hay lời giải đẹp"
author: "Trần Nam Dũng"
pages: "171–174"
year: 2016
lang: vi
permalink: /epsilon/so-07/bai-toan-hay-loi-giai-dep/
---

**Trần Nam Dũng** *(Đại học Khoa học Tự nhiên — ĐHQG TP.HCM)*

## Lời giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở Epsilon số 3 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập “Bài toán hay – Lời giải đẹp – Đam mê toán học”. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng tôi sẽ giới thiệu với bạn đọc về một bài toán kinh điển với nhiều lời giải hết sức bất ngờ.

---

**Bài toán 1.** *Chứng minh rằng với mọi số nguyên dương $$n$$ ta có đẳng thức:*

$$1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2.$$

Đây là một kết quả tuyệt đẹp. Tổng lập phương của $$n$$ số nguyên dương đầu tiên bằng bình phương của tổng các số đó. Tất cả chúng ta đều biết cách giải của Gauss khi tính tổng $$n$$ số nguyên dương đầu tiên $$1 + 2 + \dots + n = \frac{n(n+1)}{2}$$, do cấp số cộng có tính chất: Tổng của số hạng đầu tiên và số hạng cuối cùng bằng tổng của số hạng thứ hai và số hạng kế cuối... Nhưng để tính tổng lập phương của $$n$$ số nguyên dương đầu tiên thì tính chất “đầu - cuối” như thế không còn đúng nữa. Thật bất ngờ khi ta phát hiện được quy luật tuyệt đẹp nói trên. Và tất nhiên là nếu đó là một quy luật đúng thì ta có thể chứng minh được nó.

**Cách chứng minh thứ nhất** là cách chứng minh kinh điển. Dùng quy nạp toán học ta có thể dễ dàng chứng minh được rằng:

$$1^3 + 2^3 + \dots + n^3 = \left[\frac{n(n+1)}{2}\right]^2.$$

Vì cách này quá kinh điển và đơn giản nên ta sẽ bỏ qua.

**Cách chứng minh thứ hai**, cũng là cách có thể tổng quát hóa để tính các tổng lũy thừa bậc khác của $$n$$ số nguyên dương đầu tiên là dùng sai phân và “lũy thừa rời rạc”.

*Lời giải.* Với một hàm số $$f(x)$$, ta đặt $$\Delta f(x) = f(x) - f(x - 1)$$. Khi đó, nếu muốn tính tổng $$f(1) + f(2) + \dots + f(n)$$, ta chỉ cần tìm được hàm $$F(x)$$ sao cho $$\Delta F(x) = f(x)$$ thì:

$$f(1) + f(2) + \dots + f(n) = F(n) - F(0).$$

Ta gọi nôm na $$F(x)$$ là “nguyên hàm rời rạc” của $$f(x)$$.

Xét lũy thừa rời rạc $$x^{[n]} = x(x + 1)\cdots(x + n - 1)$$. Dễ dàng thấy rằng:

$$\Delta x^{[n+1]} = x(x + 1)\cdots(x + n) - (x - 1)x\cdots(x + n - 1) = (n + 1)x^{[n]}.$$

Từ đó suy ra “nguyên hàm” của $$x^{[n]}$$ chính là $$\frac{x^{[n+1]}}{n + 1}$$. Vì phép lấy nguyên hàm cộng tính nên để tìm nguyên hàm của $$x^3$$, ta chỉ cần tìm cách phân tích $$x^3$$ thành tổng của các lũy thừa rời rạc.

Rõ ràng là:

$$x^3 = x(x + 1)(x + 2) - 3x(x + 1) + x = x^{[3]} - 3x^{[2]} + x^{[1]}.$$

Do đó nguyên hàm của $$x^3$$ là $$\frac{x^{[4]}}{4} - x^{[3]} + \frac{x^{[2]}}{2} = \frac{x^2(x + 1)^2}{4}$$, suy ra điều phải chứng minh. $$\square$$

---

Hai cách chứng minh đại số này dù ít hơn hay nhiều hơn nhưng cũng đều là những cách chứng minh khá quen thuộc. Bây giờ ta sẽ chuyển sang một cách chứng minh thú vị khác “dùng tổ hợp”. Lời giải này xuất phát từ một bài toán tưởng chừng như không liên quan sau đây:

**Bài toán 2.** *Cho hình vuông $$n \times n$$ tạo bởi $$n^2$$ hình vuông nhỏ xếp gần nhau (như hình vẽ là hình vuông $$4 \times 4$$):*

![Hình vuông 4x4](/public/epsilon/so-07/figures/fig16-01.svg)

*Hỏi có bao nhiêu hình chữ nhật tạo thành từ các hình vuông nhỏ liền nhau?*

Việc đếm bằng phương pháp liệt kê là khá tốn công sức và không thể tổng quát hóa được. Tuy nhiên, ta vẫn cần phải thực hiện điều đó với một số giá trị đầu tiên của $$n$$.

*Lời giải.* Với $$n = 1$$ có $$1$$ hình chữ nhật, với $$n = 2$$ có $$9$$ hình chữ nhật, với $$n = 3$$ có $$36$$ hình chữ nhật và với $$n = 4$$ có $$100$$ hình chữ nhật. Có thể nhận thấy quy luật là số hình chữ nhật bằng $$(1 + 2 + \dots + n)^2$$. Ta có thể chứng minh chặt chẽ điều này bằng lý luận sau:

Đánh số các đường thẳng tạo nên lưới vuông từ trái sang phải và từ trên xuống dưới là $$1, 2, \dots, n + 1$$ và $$1, 2, \dots, n + 1$$. Khi đó một hình chữ nhật bất kỳ tạo bởi các hình vuông con kề nhau được xác định hoàn toàn bởi số thứ tự của hai cạnh ngang và số thứ tự của hai cạnh dọc. Ví dụ hình chữ nhật màu cam trong hình dưới

![Hình chữ nhật màu cam trong lưới 4x4](/public/epsilon/so-07/figures/fig16-02.svg)

được xác định bởi hai cặp số $$(2, 3)$$ và $$(2, 4)$$. Từ đó suy ra số các hình chữ nhật bằng số bộ 4 số $$(i, j, k, l)$$ với $$1 \leqslant i < j \leqslant n + 1$$ và $$1 \leqslant k < l \leqslant n + 1$$. Suy ra đáp số chính là $$\left(C_{n+1}^2\right)^2$$. $$\square$$

Bài toán có lẽ đã kết thúc tại đây nếu ta không đặt câu hỏi: Kết quả bài toán là $$(1 + 2 + \dots + n)^2$$. Vậy liệu có cách nào liên hệ nó với đẳng thức ở bài 1 không? Hay nói cách khác, có cách nào tính số các hình chữ nhật để ra đáp số là $$1^3 + 2^3 + \dots + n^3$$, từ đó theo nguyên lý đếm bằng hai cách, suy ra đẳng thức $$1^3 + 2^3 + \dots + n^3 = \left[\frac{n(n+1)}{2}\right]^2$$ không?

Câu trả lời là có, bây giờ ta gọi số hình chữ nhật có trong hình vuông $$n \times n$$ là $$S(n)$$. Khi ta bổ sung vào cột thứ $$n + 1$$ và hàng thứ $$n + 1$$, ta muốn đếm xem có bao nhiêu hình chữ nhật mới được hình thành.

Ta thấy đỉnh góc trên phía bên trái của một hình chữ nhật như vậy sẽ có tọa độ là $$(i, j)$$ với $$1 \leqslant i, j \leqslant n + 1$$. Ứng với mỗi đỉnh như vậy, sẽ có một số cách chọn đỉnh góc dưới bên phải khác nhau (góc dưới bên phải phải nằm ở cột thứ $$n + 2$$ hoặc hàng thứ $$n + 2$$). Tuy nhiên, ta có thể thấy rằng ứng với 2 điểm xuyên tâm đối đối với hình vuông $$n \times n$$ thì tổng số cách chọn đỉnh góc dưới bên phải cho hai điểm này bằng $$2(n + 1)$$. Do có $$\frac{(n + 1)^2}{2}$$ cặp (trường hợp $$n$$ chẵn sẽ có 1 điểm đi cặp với chính nó), mỗi cặp tương ứng với $$2(n + 1)$$ hình chữ nhật mới nên ta suy ra có tất cả $$(n + 1)^3$$ hình chữ nhật mới, tức là $$S(n + 1) = S(n) + (n + 1)^3$$.

Cách này tuy lý giải được một cách tổ hợp đẳng thức đã cho nhưng vẫn còn quá rắc rối, vả lại cũng dùng đến tư tưởng quy nạp. Đúng là chưa thật đẹp.

Nhưng cách giải “không lời” dưới đây thì chắc chắn sẽ làm chúng ta sửng sốt và thú vị. Thiết nghĩ bạn đọc có thể tự giải thích được mà không cần bất cứ lời bình dẫn nào. Đây là hình minh họa cho trường hợp $$n = 4$$ và đẳng thức $$1^3 + 2^3 + 3^3 + 4^3 = (1 + 2 + 3 + 4)^2$$ (hình vẽ minh họa tổng quát tới $$n = 5$$). Hơi khác với cách giải trước, ở đây bài toán đếm là đơn giản: Đếm các ô vuông con trong hình vuông $$(1 + 2 + \dots + n) \times (1 + 2 + \dots + n)$$ bằng hai cách.

![Chứng minh không lời](/public/epsilon/so-07/figures/fig16-03.svg)
