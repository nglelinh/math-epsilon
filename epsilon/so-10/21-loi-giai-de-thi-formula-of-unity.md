---
layout: epsilon_article
issue_slug: "so-10"
slug: "21-loi-giai-de-thi-formula-of-unity"
section: "Toán học & Olympic"
title: "Lời giải đề thi Toán quốc tế Formula of Unity - The Third Millennium (tiếp theo)"
author: "Ban Biên tập"
pages: "209–218"
year: 2016
lang: vi
permalink: /epsilon/so-10/loi-giai-de-thi-formula-of-unity/
---

**Tác giả:** Ban biên tập Epsilon

Tiếp theo Epsilon số 9, Ban biên tập xin giới thiệu với bạn đọc lời giải của đề thi của kỳ thi Formula of Unity. Phần 2 gồm các đề của khối lớp 9, 10, 11.

---

## 1. Đề thi dành cho Khối lớp R9

**Bài 1.** Các đỉnh của một đa giác đều 12 cạnh được tô màu xanh và đỏ. Biết rằng trong 3 đỉnh bất kì tạo thành một tam giác đều, có ít nhất 2 đỉnh màu đỏ. Chứng minh rằng ta có thể chọn 4 đỉnh tạo thành một hình vuông với ít nhất 3 đỉnh đỏ.

*Lời giải.*

![Hình minh họa đa giác đều 12 cạnh](/public/epsilon/so-10/figures/fig21-01.svg)

Ta thấy có tất cả 4 tam giác đều rời nhau và 3 hình vuông rời nhau trong đa giác đã cho.

Giả sử rằng không tồn tại hình vuông nào thỏa mãn đề bài thì với mỗi hình vuông, có không quá 2 đỉnh đỏ. Do đó, tổng cộng có không quá 6 đỉnh đỏ.

Trong khi đó, mỗi tam giác đều đóng góp ít nhất 2 đỉnh đỏ nên sẽ có tổng cộng ít nhất 8 đỉnh đỏ. Điều mâu thuẫn này cho ta điều phải chứng minh.

**Bài 2.** Ta nói một số nguyên dương là *đẹp* nếu nó là tích các giai thừa của các số nguyên tố (không nhất thiết phải phân biệt). Ta gọi một số hữu tỉ dương là *tốt* nếu nó là tỉ số giữa hai số nguyên dương đẹp. Chứng minh rằng tất cả các số hữu tỉ dương đều tốt.

*Lời giải.* Trước hết, ta thấy rằng nếu một số hữu tỉ dương là tốt thì tích và thương của chúng cũng đều tốt.

Ngoài ra, mỗi số nguyên dương $$n$$ đều có thể viết thành $$\frac{n!}{(n-1)!}$$.

Từ đó, ta đưa bài toán về chứng minh mọi số nguyên dương đều tốt và ta sẽ thực hiện điều này bằng quy nạp.

- Với $$n = 1$$, ta có $$1 = \frac{2!}{2!}$$ là số tốt.
- Với $$n = 2$$, ta có $$2 = \frac{2!2!}{2!}$$ cũng là số tốt.
- Với $$n = 3$$, ta có $$3 = \frac{3!}{2!}$$ cũng là số tốt.

Khi đó, với $$n \geqslant 4$$, nếu nó là hợp số, ta có thể viết nó thành tích của các số nguyên tố nhỏ hơn và theo giả thiết quy nạp, nó cũng là số tốt.

Nếu $$n \geqslant 4$$ là số nguyên tố, ta viết $$n = \frac{n!}{(n-1)!}$$ và $$n - 1$$ là hợp số, khi đó $$n - 1$$ cũng là số tốt nên suy ra $$n$$ là số tốt.

Theo nguyên lý quy nạp thì nhận xét được chứng minh. Bài toán được giải quyết.

Chẳng hạn $$5 = \frac{5!}{4!} = \frac{5!}{2 \cdot 3 \cdot 4} = \frac{5!}{2^3 \cdot 3} = \frac{5! \cdot 2!}{(2!)^3 \cdot 3!}$$.

**Bài 3.** Có 27 con gián tham gia một cuộc chạy đua. Trong mỗi vòng sẽ có ba con gián chạy. Mỗi con gián chạy với tốc độ cố định, không đổi giữa các vòng đua, và tốc độ của các con gián là đôi một khác nhau. Sau mỗi vòng, người ta ghi lại thứ tự về đích của các con gián tham gia vòng đua đó. Hỏi 14 vòng đua có đủ để xác định chính xác theo thứ tự hai con gián chạy nhanh nhất không?

*Lời giải.* Câu trả lời là khẳng định.

Ta dùng 9 vòng đầu để tìm ra 9 con đứng đầu mỗi nhóm (loại các con còn lại). 3 vòng tiếp theo chọn ra 3 con nhanh nhất trong 9 con đó. Vòng 13 chọn ra con nhanh nhất (vô địch) trong 3 con nhanh nhất. Lúc này chỉ còn 3 con có thể đứng nhì là: con đứng nhì ở vòng 13, con đứng nhì trong cuộc đua với con vô địch ở vòng 3 trận (vòng 10–12), và con đứng nhì ở cuộc đua với con vô địch ở 9 vòng đầu. Dùng trận 14 để tìm ra con thứ nhì từ 3 con này.

**Bài 4.** Cho tam giác $$ABC$$ với $$\angle B = 30^\circ, \angle C = 105^\circ$$ và $$D$$ là trung điểm đoạn thẳng $$BC$$. Tìm góc $$\angle BAD$$?

*Lời giải.* Hạ $$CH$$ vuông góc với $$AB$$ thì suy ra $$CHD$$ là tam giác đều và $$AHC$$ là tam giác vuông cân tại $$H$$. Từ đây suy ra tam giác $$AHD$$ cân tại $$H$$ và:

$$\angle BAD = \angle HAD = 15^\circ.$$

**Bài 5.** John có 12 que gỗ với độ dài mỗi que là một số nguyên dương không vượt quá 56. Chứng minh rằng John có 3 que có thể tạo thành một tam giác.

*Lời giải.* Giả sử ngược lại, không có 3 que tạo thành tam giác. Xếp thứ tự chiều dài các que gỗ $$a_1 \leqslant a_2 \leqslant \dots \leqslant a_{12}$$ thì từ giả thiết, ta sẽ suy ra $$a_{n+2} \geqslant a_{n+1} + a_n$$. Từ đây lần lượt suy ra:

$$a_3 \geqslant a_2 + a_1 \geqslant 2, \quad a_4 \geqslant a_3 + a_2 \geqslant 3, \quad a_5 \geqslant a_4 + a_3 \geqslant 5.$$

Cứ như thế:

$$a_6 \geqslant 8, \quad a_7 \geqslant 13, \quad a_8 \geqslant 21, \quad a_9 \geqslant 34, \quad a_{10} \geqslant 55, \quad a_{11} \geqslant 89.$$

Điều này mâu thuẫn, suy ra John sẽ luôn tạo được tam giác.

**Bài 6.** Hãy tìm một số nguyên dương sao cho tích các ước tự nhiên của nó là $$10^{90}$$.

*Lời giải.* Ta tìm số dưới dạng $$2^m 5^n$$. Các ước của số này có dạng:

$$2^a \cdot 5^b \quad \text{với } 0 \leqslant a \leqslant m, \; 0 \leqslant b \leqslant n.$$

Từ đó tích các ước bằng $$10^{\frac{mn(m+1)(n+1)}{4}}$$ nên ta đưa về:

$$mn(m + 1)(n + 1) = 360.$$

Chọn $$m = 3, n = 5$$ thì ta được một số thỏa mãn yêu cầu bài toán là $$2^3 \cdot 5^5 = 25000$$.

**Bài 7.** Tất cả chúng ta đều biết $$3^2 + 4^2 = 5^2$$. Bên cạnh đó, không phải ai cũng biết rằng $$10^2 + 11^2 + 12^2 = 13^2 + 14^2$$. Liệu có tồn tại hay không 2015 số nguyên dương liên tiếp sao cho tổng bình phương của 1008 số đầu tiên bằng tổng bình phương của 1007 số sau đó?

*Lời giải.* Câu trả lời là khẳng định, khi thay $$1007, 1008$$ bởi các số liên tiếp tùy ý.

Giả sử số đầu tiên của dãy là $$n + 1$$. Ta có:

$$\sum_{i=1}^{1008} (n + i)^2 = 1008n^2 + 2n \sum_{i=1}^{1008} i + \sum_{i=1}^{1008} i^2 \quad \text{và} \quad \sum_{i=1009}^{2015} (n + i)^2 = 1007n^2 + 2n \sum_{i=1009}^{2015} i + \sum_{i=1009}^{2015} i^2.$$

Để có đẳng thức $$\sum_{i=1}^{1008} (n + i)^2 = \sum_{i=1009}^{2015} (n + i)^2$$, ta cần xét phương trình:

$$\begin{aligned}
&1008n^2 + 2n \sum_{i=1}^{1008} i + \sum_{i=1}^{1008} i^2 = 1007n^2 + 2n \sum_{i=1009}^{2015} i + \sum_{i=1009}^{2015} i^2 \\
&\iff n^2 + 2n \left(\sum_{i=1}^{1008} i - \sum_{i=1009}^{2015} i\right) + \sum_{i=1}^{1008} i^2 - \sum_{i=1009}^{2015} i^2 = 0 \\
&\iff n^2 - 2n \left(\sum_{i=1}^{2015} i - 2 \sum_{i=1}^{1008} i\right) - \left(\sum_{i=1}^{2015} i^2 - 2 \sum_{i=1}^{1008} i^2\right) = 0.
\end{aligned}$$

Thay $$1008 = a$$, ta có:

$$\sum_{i=1}^{2a-1} i - 2 \sum_{i=1}^a i = \frac{(2a - 1)2a - 2a(a + 1)}{2} = a(a - 2)$$

và

$$\sum_{i=1}^{2a-1} i^2 - 2 \sum_{i=1}^a i^2 = \frac{(2a - 1)2a(4a - 1) - 2a(a + 1)(2a + 1)}{6} = a^2(2a - 3).$$

Do đó, ta có phương trình $$n^2 - a(2a - 4)n - a^2(2a - 3) = 0$$. Phương trình này có 2 nghiệm cố định là $$n = -a, n = 2a^2 - 3a$$. Vậy ta tìm được nghiệm dương là $$n = 2029104$$.

---

## 2. Đề thi dành cho Khối lớp R10

**Bài 1.** Hai chú thỏ Bugs và Roger cá cược xem ai nhanh hơn. Để xác định người chiến thắng, hai bạn quyết định tổ chức một cuộc thi. Mỗi bạn thỏ sẽ nhảy 50 mét theo một hướng và sau đó quay lại để nhảy ngược lại. Biết rằng, độ dài mỗi bước nhảy của Bugs là 50 cm và của Roger là 60 cm, nhưng thỏ Bugs nhảy được 6 bước trong khi Roger chỉ nhảy được 5 bước. Hỏi ai sẽ giành được chiến thắng?

*Lời giải.* Giả sử rằng thời gian nhảy một bước của thỏ Bugs là $$5$$ thì theo giả thiết, thời gian để nhảy được một bước của thỏ Roger là $$6$$.

Để nhảy được hết $$50 \times 2 = 100$$ mét (đổi ra là $$10000\text{ cm}$$) trong hai lượt, Bugs cần thời gian là:

$$10000 : 50 \times 5 = 1000.$$

Trong khi đó, thỏ Roger cần phải thực hiện $$\left\lceil \frac{10000}{60} \right\rceil = 168$$ bước (vì $$10000$$ không chia hết cho $$60$$ nên thỏ cần nhảy thêm 1 bước). Thời gian thỏ Roger cần dùng là $$168 \times 6 = 1008$$.

Do đó, thỏ Bugs chiến thắng.

**Bài 2.** Với những giá trị nào của $$n$$ thì ta có thể chia một hình vuông thành $$n$$ hình chữ nhật đồng dạng sao cho có ít nhất hai trong số chúng là không bằng nhau?

*Lời giải.* Rõ ràng $$n = 2$$ không thỏa mãn. Ta sẽ chứng minh rằng mọi $$n \geqslant 3$$ đều thỏa mãn.

![Hình minh họa chia hình vuông thành n hình chữ nhật đồng dạng](/public/epsilon/so-10/figures/fig21-02.svg)

Trước hết, ta chia hình vuông thành 2 phần, một phần hình chữ nhật lớn bên phải (hoặc bên trái) và phần còn lại chia thành $$n - 1$$ hình chữ nhật nhỏ đồng dạng với nhau.

Tỷ lệ cạnh của hình chữ nhật màu vàng là $$\frac{x + y}{x}$$, tỷ lệ cạnh của hình chữ nhật màu xanh là $$\frac{x + y}{(n - 1)y}$$ (theo chiều ngược lại). Để các hình chữ nhật đồng dạng thì phải có:

$$\frac{x + y}{x} = \frac{x + y}{(n - 1)y} \iff x = (n - 1)y.$$

Tỷ lệ này chọn được nên luôn tồn tại cách chia thỏa mãn đề bài.

**Bài 3.** Có tồn tại hay không các số nguyên dương $$a$$ và $$b$$ sao cho:

$$\operatorname{lcm}(a, b) = \operatorname{lcm}(a + 2015, b + 2016)?$$

Ở đây, $$\operatorname{lcm}(a, b)$$ được kí hiệu cho bội chung nhỏ nhất của hai số $$a$$ và $$b$$.

*Lời giải.* Câu trả lời là khẳng định. Chẳng hạn, ta chọn $$a = 2015$$ thì cần tìm $$b$$ sao cho:

$$\operatorname{lcm}(2015, b) = \operatorname{lcm}(4030, b + 2016).$$

Ta thấy rằng $$2015 = 5 \cdot 13 \cdot 31$$ và $$2016 = 2^5 \cdot 3^2 \cdot 7$$ nên có thể chọn $$b$$ là ước của $$2016$$ với dạng $$2^a 3^b 7$$ để có tổng $$b + 2016$$ cũng chỉ có ước nguyên tố thuộc $$\{5, 13, 31, 2, 3, 7\}$$.

Ta chọn được $$b = 168$$. Khi đó bội chung nhỏ nhất của cả hai cặp số đều là $$338520$$.

**Bài 4.** Cho tam giác $$ABC$$ với $$\angle B = 30^\circ, \angle C = 105^\circ$$ và $$D$$ là trung điểm đoạn thẳng $$BC$$. Tìm góc $$\angle BAD$$?

*Lời giải.* Xem lời giải ở phần trước.

**Bài 5.** Người ta điền vào các ô của bảng vuông $$10 \times 10$$ các số nguyên dương phân biệt sao cho tổng các số trên mỗi hàng, mỗi cột là bằng nhau và nhỏ nhất có thể. Biết rằng, các số $$1, 2, \dots, 9$$ và $$2015$$ đã được điền trước trên một đường chéo. Hỏi tổng đó có thể nhỏ nhất là bao nhiêu?

*Lời giải.* Ta xét mô hình sau:

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| $$1$$ | | | | | | | | | $$b_1$$ |
| | $$2$$ | | | | | | | | $$b_2$$ |
| | | $$3$$ | | | | | | | $$b_3$$ |
| | | | $$4$$ | | | | | | $$b_4$$ |
| | | | | $$5$$ | | | | | $$b_5$$ |
| | | | | | $$6$$ | | | | $$b_6$$ |
| | | | | | | $$7$$ | | | $$b_7$$ |
| | | | | | | | $$8$$ | | $$b_8$$ |
| | | | | | | | | $$9$$ | $$b_9$$ |
| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ | $$a_9$$ | $$2015$$ |

Đặt các số ở hàng cuối (trừ $$2015$$) là $$a_1, a_2, \dots, a_9$$ và các số ở cột cuối (trừ $$2015$$) là $$b_1, b_2, \dots, b_9$$.

Ta cần có:

$$\sum_{i=1}^9 a_i = \sum_{i=1}^9 b_i.$$

Chú ý rằng:

$$\sum_{i=1}^9 a_i + \sum_{i=1}^9 b_i \geqslant 10 + 11 + 12 + \dots + 27 = 333.$$

Tuy nhiên, tổng này phải chẵn nên ta có thể chọn:

$$\sum_{i=1}^9 a_i + \sum_{i=1}^9 b_i = 334 \quad \text{và} \quad \sum_{i=1}^9 a_i = \sum_{i=1}^9 b_i = 167.$$

Ta xây dựng được trường hợp:

$$\sum_{i=1}^9 a_i = 10 + 11 + 12 + 13 + 24 + 25 + 26 + 28 + 18 = 167$$

còn:

$$\sum_{i=1}^9 b_i = 14 + 15 + 16 + 17 + 19 + 20 + 21 + 22 + 23 = 167.$$

Tổng của hàng cuối và cột cuối là $$167 + 2015 = 2182$$. Khi đó, ta có thể không quá khó khăn để điền thêm vào các ô còn lại các số lớn hơn $$28$$ và thỏa mãn điều kiện bài toán.

Vậy tổng nhỏ nhất là $$2182$$.

**Bài 6.** Đường tròn nội tiếp tam giác $$ABC$$ tiếp xúc với các cạnh $$AB, BC$$ và $$AC$$ tại các điểm $$C_1, A_1$$ và $$B_1$$ tương ứng. Chứng minh rằng:

$$\frac{CB}{AB_1} + \frac{BA}{CA_1} + \frac{AC}{BC_1} > 4.$$

*Lời giải.* Đặt $$BC = a, CA = b, AB = c$$ thì $$AB_1 = \frac{b + c - a}{2}, CA_1 = \frac{a + b - c}{2}, BC_1 = \frac{c + a - b}{2}$$. Ta cần chứng minh rằng:

$$\frac{2b}{b + c - a} + \frac{2a}{a + b - c} + \frac{2c}{c + a - b} > 4 \iff \frac{b}{b + c - a} + \frac{a}{a + b - c} + \frac{c}{c + a - b} > 2.$$

Theo BĐT Cauchy-Schwarz thì:

$$\frac{b^2}{b(b + c - a)} + \frac{a^2}{a(a + b - c)} + \frac{c^2}{c(c + a - b)} \geqslant \frac{(a + b + c)^2}{a^2 + b^2 + c^2}.$$

Ta cần có:

$$\frac{(a + b + c)^2}{a^2 + b^2 + c^2} > 2 \iff 2(ab + bc + ca) > a^2 + b^2 + c^2.$$

BĐT cuối đúng vì có thể viết thành $$a(b + c - a) + b(c + a - b) + c(a + b - c) > 0$$.

**Bài 7.** Tất cả chúng ta đều biết $$3^2 + 4^2 = 5^2$$. Bên cạnh đó, không phải ai cũng biết rằng $$10^2 + 11^2 + 12^2 = 13^2 + 14^2$$. Khẳng định sau đúng hay sai: Với mọi số nguyên dương $$k$$, có $$2k + 1$$ số nguyên dương liên tiếp sao cho tổng bình phương của $$k + 1$$ số đầu tiên bằng tổng bình phương của $$k$$ số còn lại?

*Lời giải.* Xem lời giải ở phần trước.

---

## 3. Đề thi dành cho Khối lớp R11

**Bài 1.** Hai chú thỏ Bugs và Roger cá cược xem ai nhanh hơn. Để xác định người chiến thắng, hai bạn quyết định tổ chức một cuộc thi. Mỗi bạn thỏ sẽ nhảy 50 mét theo một hướng và sau đó quay lại để nhảy ngược lại. Biết rằng, độ dài mỗi bước nhảy của Bugs là 50 cm và của Roger là 60 cm, nhưng thỏ Bugs nhảy được 6 bước trong khi Roger chỉ nhảy được 5 bước. Hỏi ai sẽ giành được chiến thắng?

*Lời giải.* Xem lời giải ở phần trước.

**Bài 2.** Với những giá trị nào của $$n$$ thì ta có thể chia một hình vuông thành $$n$$ hình chữ nhật đồng dạng sao cho có ít nhất hai trong số chúng là không bằng nhau?

*Lời giải.* Xem lời giải ở phần trước.

**Bài 3.** Có tồn tại hay không các số nguyên dương $$a$$ và $$b$$ sao cho:

$$\operatorname{lcm}(a, b) = \operatorname{lcm}(a + 2015, b + 2016)?$$

Ở đây, $$\operatorname{lcm}(a, b)$$ được kí hiệu cho bội chung nhỏ nhất của hai số $$a$$ và $$b$$.

*Lời giải.* Xem lời giải ở phần trước.

**Bài 4.** Cho tam giác $$ABC$$ với $$\angle B = 30^\circ, \angle C = 105^\circ$$ và $$D$$ là trung điểm đoạn thẳng $$BC$$. Tìm góc $$\angle BAD$$?

*Lời giải.* Xem lời giải ở phần trước.

**Bài 5.** Tại mỗi điểm có tọa độ nguyên trên mặt phẳng tọa độ trồng một cây với đường kính $$10^{-6}$$. Một bác tiều phu đốn cây tại gốc tọa độ $$(0, 0)$$ và đứng trên gốc cây. Hỏi phần mặt phẳng mà anh ta nhìn thấy có bị giới hạn hay không? Ở đây, các cây được coi như là một cột hình trụ vô hạn với các trục chứa các điểm nguyên của mặt phẳng tọa độ.

*Lời giải.* Giả sử anh tiều phu nhìn theo hướng của đường thẳng $$\Delta : y = mx$$ với $$m \in (0; +\infty)$$ (trường hợp còn lại chứng minh tương tự).

Khoảng cách từ một điểm $$K(a, b)$$ với $$a, b \in \mathbb{Z}^+$$ đến $$\Delta$$ là:

$$d(K, \Delta) = \frac{\lvert b - ma \rvert}{\sqrt{1^2 + m^2}}.$$

Do đó, nếu như hướng nhìn bị che bởi gốc cây tại $$K$$ thì:

$$\frac{\lvert b - ma \rvert}{\sqrt{1 + m^2}} < \frac{1}{10^6} \iff \lvert b - ma \rvert < \frac{\sqrt{1 + m^2}}{10^6}.$$

Ta có bổ đề sau: Với mọi số vô tỷ dương $$m$$ và với số $$\varepsilon > 0$$ nhỏ tùy ý, luôn tồn tại hai số nguyên dương $$a, b$$ sao cho $$\lvert b - ma \rvert < \varepsilon$$.

Do đó, nếu $$m$$ là số vô tỷ thì sẽ luôn tồn tại điểm $$K$$ che hướng nhìn ở trên.

Xét $$m$$ là số hữu tỷ và đặt $$m = \frac{p}{q}$$ với $$p, q \in \mathbb{Z}^+, (p, q) = 1$$. Khi đó đường thẳng này sẽ đi qua điểm $$K(q, p)$$, cũng không thỏa.

Vậy phần mặt phẳng mà anh ta nhìn thấy luôn bị giới hạn.

**Bài 6.** Hãy chỉ ra một bộ 4 số dương không thể là bán kính của bốn hình cầu đôi một tiếp xúc.

*Lời giải.* Gọi $$R_1, R_2, R_3, R_4$$ là bán kính của các hình cầu. Trước hết, ta chọn $$R_1 = R_2 = R_3 = 1$$ thì các hình cầu đều phải đôi một tiếp xúc ngoài.

Mặt phẳng đi qua các tâm của 3 hình cầu cắt chúng tạo thành mô hình như bên dưới:

![Hình minh họa ba đường tròn tiếp xúc ngoài và đường tròn nội tiếp](/public/epsilon/so-10/figures/fig21-03.svg)

Hình cầu thứ 4 muốn tiếp xúc được với các hình cầu đã có thì chỉ có hai khả năng là tiếp xúc về bên ngoài hoặc tiếp xúc phía trong. Ta sẽ chọn $$R_4$$ đủ nhỏ để nó không thể tiếp xúc trong.

Dễ dàng tính được tỷ số giữa bán kính đường tròn nhỏ so với các đường tròn lớn là $$\frac{2\sqrt{3}}{3} - 1 \approx 0{,}155$$. Ta chọn $$R_4 = \frac{1}{10}$$ thì bộ $$(R_1, R_2, R_3, R_4)$$ thỏa mãn bài toán.

**Bài 7.** Tất cả chúng ta đều biết $$3^2 + 4^2 = 5^2$$. Bên cạnh đó, không phải ai cũng biết rằng $$10^2 + 11^2 + 12^2 = 13^2 + 14^2$$. Khẳng định sau đúng hay sai: Với mọi số nguyên dương $$k$$, có $$2k + 1$$ số nguyên dương liên tiếp sao cho tổng bình phương của $$k + 1$$ số đầu tiên bằng tổng bình phương của $$k$$ số còn lại?

*Lời giải.* Xem lời giải ở phần trước.
