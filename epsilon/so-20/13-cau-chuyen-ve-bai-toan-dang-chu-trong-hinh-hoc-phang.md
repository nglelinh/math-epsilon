---
layout: epsilon_article
issue_slug: "so-20"
slug: "cau-chuyen-ve-bai-toan-dang-chu-trong-hinh-hoc-phang"
section: "Hình học"
title: "Câu chuyện về bài toán đẳng chu trong hình học phẳng"
author: "Trịnh Đào Chiến"
pages: "117–129"
year: 2021
lang: vi
permalink: /epsilon/so-20/cau-chuyen-ve-bai-toan-dang-chu-trong-hinh-hoc-phang/
---

## Giới thiệu

Thuật ngữ "đẳng chu" chỉ các hình có chu vi bằng nhau (không đổi). Trong phép tính biến phân, bài toán đẳng chu tổng quát đặt mục tiêu tìm đường cong có độ dài cố định sao cho một phiếm hàm gắn với nó đạt cực trị. Riêng trong hình học phẳng, bài toán này phát biểu rằng: *trong tất cả các hình phẳng có cùng chu vi, hãy tìm hình có diện tích lớn nhất.*

Bài toán này có lịch sử hơn hai thiên niên kỷ, bắt nguồn từ thời cổ đại (khoảng thế kỷ IV TCN) và gắn liền với truyền thuyết thành lập thành Carthage của công chúa Dido xứ Tyre: dùng một dải dây cắt từ tấm da trâu để khoanh một vùng đất ven biển có diện tích lớn nhất. Khi coi bờ biển là một đường thẳng và lấy đối xứng mảnh đất qua đường thẳng đó, bài toán khoanh đất nửa mặt phẳng quy về bài toán tìm hình phẳng khép kín có chu vi cho trước với diện tích cực đại.

Trước khi đi vào chuỗi các bài toán trung gian để tìm lời giải, ta thiết lập một kết quả nền tảng giúp thu hẹp phạm vi xét về lớp các hình lồi.

**Bổ đề 1.** *Trong tất cả các hình có cùng chu vi, hình có diện tích lớn nhất phải là hình lồi.*

**Chứng minh.** Ta cần chứng minh rằng, mọi dây cung của hình đó phải hoàn toàn nằm bên trong hình. Giả sử ta có hình $$AaBC$$ với dây cung ngoài là $$AB$$ (xem hình 1).

![Hình 1](/public/epsilon/so-20/figures/fig13-1.svg)

Ta hãy thay cung $$a$$ bằng cung $$b$$ đối xứng với nó qua $$AB$$. Do phép thay thế như vậy, chu vi của hình $$ABC$$ sẽ không đổi, còn diện tích của hình rõ ràng được tăng lên. Điều này có nghĩa là hình $$AaBC$$ không thể là hình có diện tích lớn nhất.

Vậy hình có diện tích lớn nhất phải là một hình lồi.

Tiếp theo, ta có thể xác định thêm một tính chất khác nữa của hình này. Đó là, mọi dây cung chia chu vi của một hình lồi làm hai phần bằng nhau thì cũng chia diện tích của hình lồi này làm hai phần bằng nhau.

Giả sử hình $$AMBN$$ là hình phải tìm và giả sử dây cung $$MN$$ chia chu vi của hình thành hai phần bằng nhau (xem hình 2).

Ta sẽ chứng minh rằng diện tích $$AMN$$ bằng diện tích $$MBN$$. Thật vậy, nếu một trong hai phần này có diện tích lớn hơn phần kia, chẳng hạn diện tích hình $$AMN$$ lớn hơn diện tích hình $$MBN$$, thì sau khi lật hình $$AMN$$ qua dây $$MN$$ ta sẽ nhận được hình $$AMA'N$$ có diện tích lớn hơn hình $$AMBN$$ ban đầu (vẫn với chu vi không đổi).

![Hình 2](/public/epsilon/so-20/figures/fig13-2.svg)

Điều đó có nghĩa là hình $$AMBN$$, trong đó dây cung chia cắt chu vi làm hai phần bằng nhau nhưng lại chia diện tích làm hai phần không bằng nhau, không thể là hình phải tìm (nghĩa là không thể có diện tích lớn nhất với điều kiện chu vi không đổi cho trước). $$\square$$

---

Bây giờ, ta giải các bài toán sau:

**Bài toán 1.** *Trong số những tam giác có hai cạnh cho trước, tìm tam giác có diện tích lớn nhất.*

**Lời giải.** Ta có công thức tính diện tích tam giác theo hai cạnh $$a, b$$ và góc $$C$$ xen giữa chúng là $$S = \frac{1}{2} \cdot ab \cdot \sin C$$. Rõ ràng, với hai cạnh cho trước, biểu thức này sẽ đạt giá trị lớn nhất khi $$\sin C$$ đạt giá trị lớn nhất, tức $$\sin C = 1$$ hay $$C$$ là góc vuông. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 2.** *Trong số những tam giác có hai cạnh cho trước, tam giác có diện tích lớn nhất là tam giác mà hai cạnh này tạo thành một góc vuông.*

**Bài toán 2.** *Cho biết chiều dài tất cả các cạnh liên tiếp của một đa giác, trừ một cạnh. Tìm cực đại của diện tích đa giác đó.*

**Lời giải.** Xét đa giác $$ABC\dots KL$$ với độ dài các cạnh $$AB, BC, \dots, KL$$ cho trước, còn chiều dài cạnh $$LA$$ chưa cho trước và các góc ở các đỉnh $$B, C, \dots, F, K$$ biến đổi (xem hình 3).

![Hình 3](/public/epsilon/so-20/figures/fig13-3.svg)

Với các giả thiết này, ta phải làm cho diện tích $$ABC\dots KLA$$ cực đại.

Giả sử bài toán được giải quyết, khi đó diện tích $$ABC\dots KLA$$ đạt cực đại. Ta đã có được các giá trị cần tìm của tất cả các góc, trừ một góc. Trên hình 4, ta coi góc tại $$F$$ biến đổi, còn các góc khác tại các đỉnh $$B, C, \dots, K$$ cố định. Ta nối $$A$$ và $$L$$ với $$F$$. Các độ dài $$AF$$ và $$LF$$ không đổi.

![Hình 4](/public/epsilon/so-20/figures/fig13-4.svg)

Toàn bộ đa giác $$ABC\dots F\dots KLA$$ bây giờ được chia ra làm ba phần, trong đó có hai phần cố định là các đa giác $$ABC\dots FA$$, $$LK\dots FL$$ và chỉ có phần thứ ba là có thể thay đổi. Tam giác $$AFL$$ có hai cạnh $$FA, FL$$ đã cho và góc tại $$F$$ biến đổi. Theo kết quả của Bài toán 1, diện tích tam giác này và, cùng với nó, diện tích của toàn bộ đa giác $$ABC\dots F\dots KLA$$ đạt cực đại khi góc $$AFL$$ là góc vuông. $$\square$$

Tất nhiên, lập luận này có thể áp dụng cho các góc tại các đỉnh khác của đa giác, như $$B, C, \dots, K$$. Như thế, ta thấy rằng: Diện tích đa giác $$ABC\dots KLA$$ không thể cực đại nếu cạnh $$AL$$ (chưa cho ban đầu) không được nhìn dưới một góc vuông, tại mỗi đỉnh $$B, C, \dots, F, K, \dots$$ không nằm trên cạnh đó.

Nếu diện tích cực đại của đa giác $$ABC\dots KLA$$ tồn tại, thì nó phải đạt được trong tình huống vừa mô tả. Việc chứng minh sự tồn tại diện tích cực đại của đa giác này vượt ra ngoài giới hạn của chương trình phổ thông, khi ta phải nhờ đến sự "hỗ trợ" của Định lí Weierstrass về "sự tồn tại của giá trị lớn nhất và giá trị nhỏ nhất của một hàm liên tục xác định trên một compact" của Toán học cao cấp.

Vậy, ta có kết quả sau:

**Bổ đề 3.** *Cho biết chiều dài tất cả các cạnh liên tiếp của một đa giác, trừ một cạnh. Diện tích của đa giác đã cho đạt cực đại khi và chỉ khi đa giác đó nội tiếp nửa hình tròn có đường kính là cạnh chưa cho ban đầu.*

**Bài toán 3.** *Hãy so sánh diện tích một đa giác nội tiếp trong một hình tròn với diện tích của mọi đa giác khác có cùng các cạnh như vậy (nghĩa là, các cạnh dài bằng nhau và sắp xếp theo cùng thứ tự như nhau).*

**Lời giải.** Ta hãy so sánh hai đa giác $$ABC\dots KL$$ và $$A'B'C'\dots K'L'$$ (xem hình 5) có các cạnh tương ứng bằng nhau $$AB = A'B', BC = B'C', \dots, KL = K'L', LA = L'A'$$ nhưng một số góc lại khác nhau. Ngoài ra, đa giác $$ABC\dots KL$$ nội tiếp đường tròn, còn đa giác $$A'B'C'\dots K'L'$$ thì không.

![Hình 5](/public/epsilon/so-20/figures/fig13-5.svg)

Ta nối đỉnh $$J$$ của đa giác $$ABC\dots KL$$ với tâm đường tròn ngoại tiếp và kẻ đường kính $$JM$$.

- Nếu $$M$$ trùng với đỉnh của đa giác $$ABC\dots KL$$ thì, theo kết quả của Bài toán 2, ta có điều phải chứng minh.
- Nếu $$M$$ không trùng với đỉnh của đa giác $$ABC\dots KL$$ thì $$M$$ nằm trên đường tròn, ở giữa hai đỉnh kề nhau của đa giác nội tiếp, chẳng hạn như $$A$$ và $$B$$. Ta kẻ $$MA, MB$$ và xét tam giác $$AMB$$ và dựng tam giác $$A'M'B'$$ trên đáy $$A'B'$$ bằng tam giác $$AMB$$.

Cuối cùng, ta kẻ $$J'M'$$. Đường thẳng $$JM$$ chia đa giác $$AMBC\dots KL$$ ra hai phần (xem hình 5) và đường thẳng $$J'M'$$ cũng chia đa giác tương ứng như vậy. Ta áp dụng kết quả của Bổ đề 2 cho cả hai phần này. Khi đó, diện tích đa giác $$MBC\dots J$$ (nội tiếp trong nửa hình tròn) không nhỏ hơn diện tích của đa giác $$M'B'C'\dots J'$$. Thật vậy, tất cả các cạnh tương ứng, trừ $$MJ$$ và $$M'J'$$, đều bằng nhau và chỉ riêng cạnh $$MJ$$, là đường kính của nửa hình tròn, là có thể khác với $$M'J'$$.

Tương tự, ta có diện tích đa giác $$MALK\dots J$$ không nhỏ hơn diện tích $$M'A'L'K'\dots J'$$. Suy ra, diện tích đa giác $$AMBC\dots KL$$ lớn hơn diện tích đa giác $$A'M'B'C'\dots K'L'$$. Nhưng vì diện tích tam giác $$AMB$$ lớn hơn diện tích tam giác $$A'M'B'$$, nên ta có diện tích đa giác $$ABC\dots KL$$ lớn hơn diện tích đa giác $$A'B'C'\dots K'L'$$. Bài toán đã được giải quyết. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 4.** *Diện tích một đa giác nội tiếp trong một hình tròn lớn hơn diện tích của mọi đa giác khác có cùng các cạnh như vậy (nghĩa là, các cạnh dài bằng nhau và sắp xếp theo cùng thứ tự như nhau).*

**Bài toán 4.** *Trong các đa giác có số cạnh cho trước và chu vi cho trước, hãy tìm đa giác có diện tích lớn nhất.*

**Lời giải.** Trước hết, bởi Bổ đề 4, nếu có một đa giác như thế thì nó phải nội tiếp hình tròn.

Bây giờ, giả sử bài toán đã được giải quyết và ta đã biết các vị trí đúng của các đỉnh, trừ một điểm mà ta gọi là $$X$$, còn $$n - 1$$ đỉnh khác, ta gọi là $$U, \dots, W, Y$$ và $$Z$$ đã được cố định (hình 6).

![Hình 6](/public/epsilon/so-20/figures/fig13-6.svg)

Toàn bộ đa giác $$U\dots WXYZ$$ gồm hai phần: đa giác $$U\dots WYZ$$ với $$n - 1$$ đỉnh đã cố định, không phụ thuộc vào $$X$$, và tam giác $$WXY$$ phụ thuộc vào $$X$$. Đối với tam giác $$WXY$$, ta biết cạnh đáy $$WY$$ và tổng hai cạnh kia là $$WX + XY$$. Thật vậy, $$n - 2$$ cạnh còn lại của đa giác mà được giả thiết là đã biết, và trên thực tế ta đã biết tổng của tất cả $$n$$ cạnh. Diện tích tam giác $$WXY$$ phải là lớn nhất. Tuy nhiên, diện tích tam giác $$WXY$$, với cạnh đáy và chu vi đã biết, đạt cực đại khi tam giác là cân. Khi đó $$WX = XY$$, hai cạnh kề của đa giác phải tìm là bằng nhau. Do đó, theo tính chất đối xứng của các điều kiện và lược đồ biến đổi từng phần, hai cạnh kề bất kỳ là bằng nhau. Suy ra rằng, đa giác cần tìm phải có các cạnh bằng nhau.

Đa giác cần tìm nội tiếp hình tròn, đồng thời lại có các cạnh bằng nhau, nên là đa giác đều. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 5.** *Trong các đa giác có số cạnh cho trước và chu vi cho trước, đa giác đều có diện tích lớn nhất.*

**Bài toán 5.** *Cho hai đa giác đều, một đa giác có $$n$$ cạnh, còn đa giác kia có $$n + 1$$ cạnh, có cùng chu vi. Đa giác nào có diện tích lớn hơn?*

**Lời giải.** Theo Bổ đề 5, ta thấy rằng, đa giác đều có $$n + 1$$ cạnh có diện tích lớn hơn diện tích của đa giác không đều có $$n + 1$$ cạnh khi chúng có cùng chu vi. Nhưng đa giác đều với $$n$$ cạnh, mỗi cạnh bằng $$a$$ chẳng hạn, có thể xem như một đa giác không đều có $$n + 1$$ cạnh, trong đó $$n - 1$$ cạnh có độ dài là $$a$$, còn hai cạnh còn lại có chiều dài là $$\frac{a}{2}$$ và một góc bằng $$180^\circ$$. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 6.** *Một đa giác đều với $$n + 1$$ cạnh có diện tích lớn hơn diện tích đa giác đều có $$n$$ cạnh, khi chúng có cùng chu vi.*

**Bài toán 6.** *Một hình tròn và một đa giác đều có cùng chu vi. Hình nào có diện tích lớn hơn?*

**Lời giải.** Ta xét các đa giác đều có $$n$$ cạnh. Ta lần lượt cho $$n = 3, 4, \dots$$ Áp dụng kết quả của Bổ đề 6, ta thấy rằng:

- Khi chuyển từ tam giác đều sang hình vuông có cùng chu vi, ta thấy diện tích tăng lên;
- Khi chuyển từ hình vuông sang hình ngũ giác đều có cùng chu vi, ta thấy diện tích cũng tăng lên;

Tiếp tục như vậy, khi chuyển từ một đa giác đều sang một đa giác đều tiếp theo (từ $$n$$-giác đều sang $$n + 1$$-giác đều) ta thấy rằng diện tích đa giác cứ mỗi bước lại được tăng lên, khi chu vi của chúng không đổi.

Cuối cùng, đến giới hạn, ta có được hình tròn. Chu vi của hình tròn cũng vẫn như thế, nhưng diện tích của nó hiển nhiên là vượt diện tích mọi đa giác đều, mà giới hạn của một dãy vô hạn các đa giác đều này chính là hình tròn đó. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 7.** *Diện tích hình tròn lớn hơn diện tích mọi đa giác đều có cùng chu vi.*

**Bài toán 7.** *Một hình tròn và một đa giác tùy ý có cùng chu vi, hình nào có diện tích lớn hơn?*

**Lời giải.** Áp dụng kết quả của Bổ đề 5 và Bổ đề 7, ta dễ dàng suy ra, đó là hình tròn. $$\square$$

Vậy, ta có kết quả sau:

**Bổ đề 8.** *Một hình tròn và một đa giác tùy ý có cùng chu vi, hình tròn có diện tích lớn hơn.*

**Bài toán 8.** *Một hình tròn và một hình bất kỳ có cùng chu vi, hình nào có diện tích lớn hơn?*

**Lời giải.** Áp dụng kết quả của Bổ đề 8, ta dễ dàng suy ra, đó là hình tròn, vì mọi hình đều là giới hạn của các đa giác. $$\square$$

Vậy, ta có kết quả sau:

**Định lý 1 (Định lí đẳng chu).** *Trong tất cả các hình phẳng có chu vi bằng nhau thì hình tròn có diện tích lớn nhất.*

---

Như trên ta đã biết, Định lí đẳng chu đã được chứng minh sau một quá trình suy luận khá dài và phức tạp. Tuy nhiên, định lí này cũng có thể được chứng minh từ bổ đề sau đây (bổ đề này có nhiều cách chứng minh, trong đó cách chứng minh sau đây rất độc đáo vì chỉ dùng những kiến thức hết sức sơ cấp!).

**Bổ đề 9.** *Với mọi đa giác có chu vi $$L$$ và diện tích $$A$$, ta có bất đẳng thức sau*

$$L^2 \geqslant 4\pi A.$$

**Lời giải.** Ta chỉ cần chứng minh bất đẳng thức đối với đa giác lồi là đủ. Giả sử $$ABM\dots Z$$ là một đa giác lồi (xem hình 7).

![Hình 7](/public/epsilon/so-20/figures/fig13-7.svg)

Từ đỉnh $$A$$ của đa giác, ta kẻ đường thẳng $$AQ$$ chia đa giác này thành hai đa giác sao cho

1. $$AB + BM + \dots + PQ = \frac{L}{2}$$, và
2. Diện tích $$S_1$$ của đa giác $$ABM\dots PQA$$ thỏa mãn $$S_1 \geqslant \frac{A}{2}$$.

Gọi $$O$$ là trung điểm của $$AQ$$ và $$M$$ là đỉnh cách xa $$O$$ nhất của đa giác $$ABM\dots PQA$$. Đặt $$OM = R$$. Dựng đường tròn $$(O, R)$$. Từ $$A$$ và $$Q$$ kẻ các đường thẳng vuông góc với $$OM$$, cắt đường tròn lần lượt tại $$A'$$ và $$Q'$$.

Do tính chất của phép đối xứng, phần của hình tròn $$AA'MQ'QA$$ có diện tích $$F$$ bằng một nửa của diện tích hình tròn, tức là $$F = \frac{1}{2}\pi R^2$$.

Bắt đầu từ cạnh $$AB$$, dựng ra phía ngoài đa giác $$ABM\dots PQ$$ một hình bình hành sao cho cạnh đối của cạnh $$AB$$ tiếp xúc với đường tròn, còn cặp cạnh đối còn lại vuông góc với đường thẳng $$OM$$, tức là cùng phương với các đường thẳng $$AA'$$ và $$QQ'$$. Tiếp theo, từ cạnh $$BM$$, tiếp tục dựng các hình bình hành như thế, cho đến hình bình hành cuối cùng có một cạnh là $$PQ$$.

Đặt $$AB = a_1, BM = a_2, \dots, MN = a_i$$. Nếu $$h_i$$ là đường cao của tam giác $$OMN$$ và $$d_i$$ là chiều cao của hình bình hành $$MM'N'N$$, thì $$h_i + d_i = R$$.

Gọi $$S_1$$ là tổng diện tích của các tam giác $$OAB, \dots, OMN, \dots, OPQ$$, tức là

$$S_1 = \frac{1}{2} \sum_i a_i h_i.$$

Gọi $$S_2$$ là tổng diện tích của các hình bình hành, ta có

$$S_2 = \sum_i a_i d_i = \sum_i a_i (R - h_i) = R \cdot \frac{L}{2} - 2S_1.$$

Vì $$S_1 + S_2 \geqslant F$$, nên ta có

$$R \cdot \frac{L}{2} - S_1 \geqslant F = \frac{1}{2}\pi R^2.$$

Do đó

$$\pi R^2 - LR + 2S_1 \leqslant 0$$

hay

$$\frac{L^2}{4\pi} - 2S_1 \geqslant \pi \left(R - \frac{L}{2\pi}\right)^2 \geqslant 0.$$

Điều này suy ra rằng

$$L^2 \geqslant 4\pi \cdot 2S_1 \geqslant 4\pi A.$$

Bổ đề được chứng minh. $$\square$$

Áp dụng Bổ đề 9, ta có thể chứng minh Định lí đẳng chu, cách 2, như sau:

Từ bất đẳng thức $$L^2 \geqslant 4\pi S$$ trong Bổ đề 9, ta suy ra

$$S \leqslant \frac{L^2}{4\pi} = \pi \left(\frac{L}{2\pi}\right)^2 = \pi r^2,$$

trong đó $$r$$ là bán kính của một đường tròn có chu vi bằng chu vi $$L$$ của đa giác.

Vì mỗi đường cong khép kín đều là giới hạn của các đa giác, khi số cạnh của đa giác dần ra vô cùng, nên bất đẳng thức

$$S \leqslant \pi r^2$$

được suy rộng thành nội dung của Định lí đẳng chu. Ta có được cách chứng minh thứ hai của Định lí đẳng chu.

---

Sau đây là cách chứng minh cổ điển của Định lí đẳng chu, với phương pháp thuần túy Giải tích, và do đó đây là cách chứng minh khá chặt chẽ khi không sử dụng những hình vẽ cụ thể và những suy luận "cảm tính" mỗi khi một đa giác nào đó được chuyển qua giới hạn để trở thành một đường cong.

Trước hết, trong [2], các kết quả cổ điển và quan trọng sau đây đã được chứng minh:

**Bổ đề 10 (Bất đẳng thức Wirtinger, dạng liên tục).** *Nếu $$x(t)$$ là một hàm thực liên tục tuyệt đối trên đoạn $$[0, 2\pi]$$ và thỏa mãn*

$$x(0) = x(2\pi), \quad \int_0^{2\pi} x(t)\, dt = 0,$$

*thì*

$$\int_0^{2\pi} (x'(t))^2\, dt \geqslant \int_0^{2\pi} x^2(t)\, dt.$$

*Đẳng thức xảy ra khi và chỉ khi tồn tại các hằng số thực $$A$$ và $$B$$ sao cho*

$$x(t) = A \cdot \cos t + B \cdot \sin t, \quad t \in [0, 2\pi].$$

**Bổ đề 11 (Bất đẳng thức Wirtinger, dạng rời rạc).** *Giả sử $$x_1, x_2, \dots, x_n$$, $$x_{n+1} = x_1$$ là các số thực thỏa mãn*

$$\sum_{k=1}^{n} x_k = 0.$$

*Thế thì, ta có*

$$\sum_{k=1}^{n} (x_{k+1} - x_k)^2 \geqslant 4 \sin^2 \frac{\pi}{n} \cdot \sum_{k=1}^{n} x_k^2.$$

*đẳng thức xảy ra khi và chỉ khi tồn tại các hằng số thực $$A$$ và $$B$$ sao cho*

$$x_k = A \cos\left(\frac{2\pi}{n}(k - 1)\right) + B \sin\left(\frac{2\pi}{n}(k - 1)\right), \quad k = 1, 2, \dots, n.$$

Áp dụng các bổ đề trên, ta có thể chứng minh Định lí 1 với phương pháp hoàn toàn Giải tích như đã nêu trên.

Thật vậy, nếu $$C$$ là một đường cong trơn đóng cho trước theo tham số, thì độ dài cung $$L$$ của nó có thể được biểu thị bằng công thức

$$L = \int_a^b \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2}\, dt.$$

Khi đó, diện tích hình $$A$$ tạo bởi đường cong $$C$$ được tính bởi công thức tích phân đường loại hai

$$A = \int_C y\, dx = \int_a^b y \frac{dx}{dt}\, dt,$$

với việc chọn hướng của đường cong $$C$$ là hướng dương.

Bây giờ, ta nên chọn một tham số $$s$$ phù hợp để loại bỏ căn bậc hai trong tích phân biểu diễn độ dài cung $$L$$. Thuận tiện nhất là chọn $$t = \frac{2\pi}{L} \cdot s$$ hay $$s = \frac{L}{2\pi} \cdot t$$. Thế thì

$$\int_0^{2\pi} \left(\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2\right) dt = \int_0^{2\pi} \left(\frac{ds}{dt}\right)^2 dt = \frac{L^2}{2\pi}$$

và

$$\begin{aligned}
L^2 - 4\pi A &= 2\pi \int_0^{2\pi} \left(\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2 + 2y \cdot \frac{dx}{dt}\right) dt \\
&= 2\pi \int_0^{2\pi} \left(\frac{dx}{dt} + y\right)^2 dt + 2\pi \int_0^{2\pi} \left(\left(\frac{dy}{dt}\right)^2 - y^2\right) dt.
\end{aligned}$$

Ngoài ra, bởi Bổ đề 10, ta có

$$\int_0^{2\pi} \left(\frac{dy}{dt}\right)^2 dt \geqslant \int_0^{2\pi} y^2\, dt.$$

Do đó

$$2\pi \int_0^{2\pi} \left(\frac{dx}{dt} + y\right)^2 dt + 2\pi \int_0^{2\pi} \left(\left(\frac{dy}{dt}\right)^2 - y^2\right) dt \geqslant 0.$$

Vậy $$L^2 \geqslant 4\pi A$$.

Suy rộng kết quả vừa đạt được, ta thu được chứng minh bằng phương pháp Giải tích (cách thứ ba) của Định lí đẳng chu.

---

Ở Định lí 1, ta đã diễn đạt Định lí đẳng chu theo nghĩa xét các hình phẳng có cùng chu vi. Đó là nội dung "cổ truyền" của cách diễn đạt thứ nhất. Tuy nhiên, theo nghĩa rộng hơn, Định lí đẳng chu còn có cách diễn đạt thứ hai như sau:

**Định lý 2 (Định lí đẳng chu thứ hai).** *Trong tất cả các hình phẳng có diện tích bằng nhau thì hình tròn có chu vi nhỏ nhất.*

Rõ ràng, hai cách diễn đạt của hai định lí là khác nhau và khác nhau không chỉ về lời văn. Ta có thể gọi hai cách diễn đạt này là hai cách diễn đạt liên hợp. Ta sẽ chứng minh rằng hai điều khẳng định liên hợp này tương đương với nhau, bằng cách chứng minh rằng chúng cùng tương đương với một cách diễn đạt thứ ba, được hình thành từ suy luận dưới đây:

Giả sử $$A$$ là diện tích, còn $$L$$ là chu vi của hình đã cho. Ta giả thiết rằng hình đã cho và hình tròn bán kính $$r$$ là đẳng chu, nghĩa là cùng bằng $$L = 2\pi r$$. Khi đó, dạng thứ nhất của Định lí đẳng chu khẳng định rằng $$A \leqslant \pi r^2$$. Ta thay $$r$$ bằng biểu thức của nó theo $$L$$, nghĩa là $$r = \frac{L}{2\pi}$$. Khi đó, bất đẳng thức trên tương đương với bất đẳng thức $$\frac{4\pi A}{L^2} \leqslant 1$$.

Ta gọi bất đẳng thức này là Bất đẳng thức đẳng chu, còn thương ở vế trái là *thương đẳng chu*. Thương này chỉ phụ thuộc vào hình chứ không phụ thuộc vào kích thước của hình. Thật vậy, nếu ta tăng các kích thước bậc nhất của hình theo tỉ số $$1 : 2$$ chẳng hạn mà không thay đổi hình dạng của hình, thì chu vi sẽ bằng $$2L$$, còn diện tích là $$4A$$, nhưng thương $$\frac{A}{L^2}$$ không thay đổi và điều đó vẫn đúng với $$\frac{4\pi A}{L^2}$$, dù có tăng theo một tỉ số nào cũng vậy. Lưu ý rằng, thương đẳng chu sẽ bằng $$1$$ đối với trường hợp hình tròn.

Với khái niệm thương đẳng chu vừa được hình thành, theo nghĩa rộng hơn, Định lí đẳng chu còn có cách diễn đạt thứ ba như sau:

**Định lý 3 (Định lí đẳng chu thứ ba).** *Trong tất cả các hình phẳng thì hình tròn có thương đẳng chu lớn nhất.*

Như vậy, xuất phát từ các hình có chu vi bằng nhau, ta đã đi đến dạng thứ ba của Định lí đẳng chu. Bây giờ, ta sẽ bắt đầu từ khẳng định của Định lí 3 và chuyển sang các hình có diện tích bằng nhau.

Ta giả thiết rằng, hình có diện tích $$A$$ và chu vi $$L$$ có cùng diện tích với hình tròn bán kính $$r$$, nghĩa là $$A = \pi r^2$$. Thay $$A$$ bằng biểu thức này, ta dễ dàng biến đổi bất đẳng thức đẳng chu thành $$L \geqslant 2\pi r$$. Điều đó có nghĩa là chu vi của hình này lớn hơn chu vi của hình tròn có cùng diện tích. Ta đã đi tới dạng liên hợp thứ hai của Định lí đẳng chu thứ hai.

Tương tự, ta có thể nêu lập luận trên đây theo hướng ngược lại và từ Định lí 2 có thể suy ra Định lí 1, bằng cách áp dụng Định lí 3. Và như thế, ta có thể thấy được rằng cả ba dạng phát biểu của Định lí đẳng chu là tương đương.

---

## Tài liệu tham khảo

1. Nikolaos Dergiades, *An Elementary Proof of the Isoperimetric Inequality*, Forum Geometricorum, Volume 2 (2002) 129–130. [https://forumgeom.fau.edu/FG2002volume2/FG200215index.html](https://forumgeom.fau.edu/FG2002volume2/FG200215index.html)
2. G. H. Hardy, J. E. Littlewood, G. Pólya, *Inequalities*, Cambridge at The University Press 1934, p. 185.
3. Robert Osserman, *The isoperimetric inequality*, Bulletin of The American Mathematical Society, Volume 84, Number 6, November 1978. [https://www.ams.org/journals/bull/1978-84-06/](https://www.ams.org/journals/bull/1978-84-06/)
4. G. Pólya, *Toán học và những suy luận có lý*. Quyển 1, tập 2, Nhà xuất bản Giáo dục, 1977.
