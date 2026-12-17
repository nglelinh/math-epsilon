---
layout: epsilon_article
issue_slug: "so-16"
slug: "14-ma-va-cac-ky-thi-olympic-toan-ii"
section: "Toán học & Olympic"
title: "Mã và các kỳ thi Olympic toán (II)"
author: "S.B. Gashkov"
pages: "159–167"
year: 2019
lang: vi
permalink: /epsilon/so-16/ma-va-cac-ky-thi-olympic-toan-ii/
---

*S.B. Gashkov*

*(Tiếp theo kỳ trước, xem phần mở đầu và các mục 1, 2, 3 ở Epsilon số 15)*

## 4. Ví dụ đơn giản nhất về mã sửa một lỗi

> *Cần làm mọi thứ trở nên đơn giản nhất có thể, nhưng không đơn giản hơn.*
> — Albert Einstein

Claude Shannon[^21] đưa ra ý tưởng mã sửa sai. Ta xét ví dụ về mã sửa được một lỗi (trường hợp riêng đơn giản nhất của mã Hamming). Giả sử ta phải truyền từ nhị phân $$(x_1, x_2, x_3, x_4)$$ ta bổ sung các ký tự kiểm tra $$x_5 = x_1 + x_3 + x_4$$, $$x_6 = x_1 + x_2 + x_4$$, $$x_7 = x_1 + x_2 + x_3$$ (dấu $$+$$ ở đây là phép cộng theo modulo $$2$$; các ký tự $$x_1, x_2, x_3, x_4$$ được gọi là ký tự thông tin). Quy trình tính theo các ký tự thông tin ra các ký tự kiểm tra và thiết lập từ mã (bản tin được mã hóa) được gọi là mã hóa (và chính ánh xạ từ bản tin ban đầu thành từ mã cũng được gọi là mã hóa).

Trên ngôn ngữ ma trận trong ví dụ đang xét việc mã hóa quy về việc nhân ma trận $$M$$ với ma trận chuyển vị $$(x_1, x_2, x_3, x_4)^T$$, tức là vector cột

$$
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
1 & 0 & 1 & 1 \\
1 & 1 & 0 & 1 \\
1 & 1 & 1 & 0
\end{pmatrix}
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4
\end{pmatrix}
=
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \\ x_6 \\ x_7
\end{pmatrix}.
$$

Ta truyền bản tin mã hóa $$c = (x_1, x_2, \ldots, x_7)$$ và thu được bản tin nhiễu $$r = c + e$$ với $$e = (e_1, e_2, \ldots, e_7)$$ là vector lỗi. Trong trường hợp của chúng ta nó có trọng bằng $$1$$, vì theo giả thiết, lỗi chỉ xảy ra (nếu thực sự có lỗi) ở một vị trí. Giả sử, có thể là $$e = e_3 = (0, 0, 1, 0, 0, 0, 0)$$.

Khi đó

$$
r = c + e = (c_1, c_2, c_3 + 1, c_4, c_5, c_6, c_7) = (c_1, c_2, \overline{c_3}, c_4, c_5, c_6, c_7),
$$

trong đó $$\overline{0} = 1, \overline{1} = 0$$. Trong trường hợp đang xét, số $$3$$ được gọi là vị trí lỗi. Để xác định vị trí lỗi, có thể tính các tổng kiểm tra

$$
\begin{aligned}
S_1 &= r_1 + r_3 + r_4 + r_5, \\
S_2 &= r_1 + r_2 + r_4 + r_6, \\
S_3 &= r_1 + r_2 + r_3 + r_7.
\end{aligned}
$$

![Minh họa trực quan các tổng kiểm tra S1, S2, S3](/public/epsilon/so-16/figures/fig14-1.svg)

Một cách trực quan, tất cả các tổng này được minh họa trên hình 1.

Mỗi một tổng được chứa trong vòng tròn của mình. Trên ngôn ngữ ma trận, quá trình này tương đương với việc nhân ma trận cho vector

$$
\begin{pmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 0 & 1 & 0 \\
1 & 1 & 1 & 0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
r_1 \\ r_2 \\ r_3 \\ r_4 \\ r_5 \\ r_6 \\ r_7
\end{pmatrix}
=
\begin{pmatrix}
S_1 \\ S_2 \\ S_3
\end{pmatrix}.
$$

Ma trận $$H$$ được chỉ ra ở trên được gọi là ma trận kiểm tra của mã. Trong cách viết gọn, phép nhân ma trận $$H$$ cho vector $$r^T$$ được viết là $$S = H r^T$$, trong đó $$S$$ là vector cột $$(S_1, S_2, S_3)^T$$.

Chú ý rằng ma trận $$H$$ được chọn sao cho $$H c^T = 0$$ (trong đó $$0$$ là vector $$0$$ dạng cột) với mọi vector mã $$c$$. Điều này có thể kiểm tra trực tiếp (và cũng không cần phải sử dụng ngôn ngữ ma trận, chỉ cần trong các tổng $$S_i$$ ở trên thay $$x_5, x_6, x_7$$ bởi các giá trị của chúng tính qua $$(x_1, x_2, x_3, x_4)$$). Trên ngôn ngữ ma trận điều này cũng kiểm chứng dễ dàng. Chú ý rằng ma trận $$M$$ được viết dưới dạng $$\begin{pmatrix} E \\ A \end{pmatrix}$$, trong đó $$E$$ là ma trận đơn vị[^22] kích thước $$4 \times 4$$ và $$A$$ là ma trận kích thước $$3 \times 4$$. Ma trận $$H$$ cũng được tạo thành từ ma trận con $$A$$ và ma trận đơn vị kích thước $$3 \times 3$$, vì vậy

$$
H c^T = A \cdot (x_1, x_2, x_3, x_4)^T + E \cdot (x_5, x_6, x_7)^T = A \cdot (x_1, x_2, x_3, x_4)^T + (x_5, x_6, x_7)^T = 0^T,
$$

vì từ đẳng thức

$$
M \cdot (x_1, x_2, x_3, x_4)^T = (x_1, x_2, x_3, x_4, x_5, x_6, x_7)^T,
$$

ta có

$$
A \cdot (x_1, x_2, x_3, x_4)^T = (x_5, x_6, x_7)^T.
$$

Sử dụng các tính chất dễ kiểm tra của phép nhân và cộng ma trận, ta được

$$
S = H r^T = H(c^T + e^T) = H e^T = H_i,
$$

trong đó $$e$$ là vector với một số $$1$$ duy nhất ở vị trí thứ $$i$$, $$H_i$$ là cột thứ $$i$$ của ma trận $$H$$ (đẳng thức này có thể kiểm tra trực tiếp, thay $$r_j$$ trong các tổng $$S_i$$ bởi $$c_j + e_j = x_j + e_j$$). Bây giờ chú ý là tất cả các cột của ma trận $$H$$ đều khác nhau và khác $$0$$[^23]. Do đó theo cột $$H_i$$ ta có thể xác định một cách chính xác số thứ tự của nó, và có nghĩa là vị trí lỗi. Nếu như không có lỗi, thì hiển nhiên là $$S = H r^T = H c^T = 0$$, và đẳng thức này có thể kiểm tra bằng cách so sánh $$S$$ với vector $$0$$ dạng cột (nếu như $$S$$ khác $$0$$ thì tất nhiên là đã xảy ra lỗi). Để xác định vị trí lỗi theo vector $$S$$ đã tính được (được gọi là hội chứng) ta có thể lập bảng có chứa vị trí lỗi, ví dụ dưới cách viết nhị phân. Bảng này bao gồm $$8$$ dòng, đánh số bởi các bộ số nhị phân độ dài $$3$$. Nếu như không có lỗi thì số thứ tự của nó có thể cho là bằng $$0$$. Nếu như ma trận kiểm tra có dạng

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 1 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 & 0 & 1
\end{pmatrix},
$$

thì bảng này không cần thiết, bởi vì hội chứng $$S$$ trong trường hợp này trùng với thứ tự nhị phân của vị trí lỗi. Dĩ nhiên, ma trận $$M$$ cũng phải được thay đổi.

Mã vừa được xây dựng là trường hợp riêng của mã Hamming, sẽ được nói đến ở các phần tiếp theo. Trong trường hợp chiều dài từ mã bằng $$31$$, ý tưởng xây dựng mã rất gần với bài toán 5, được đề xuất bởi nhà toán học Pháp Lucas ngay từ thế kỷ XIX (điều này sẽ trở nên rõ ràng sau khi đọc phần 5). Và 3 bài toán dưới đây cũng rất gần với bài toán đó.

**Bài toán 23.** *(Từ cơ sở dữ liệu các bài toán của Olympic toán Matxcova)*. Trong một tập hợp $$n$$ phần tử ta chọn $$5n$$ tập con phân biệt gồm $$2$$ phần tử. Chứng minh rằng bằng cách hợp chúng lại đôi một, ta có thể thu được không ít hơn $$45n$$ tập con $$3$$ phần tử.

**Bài toán 24.** Hãy tìm ra đồng tiền giả từ $$63$$ đồng tiền, sử dụng chỉ $$6$$ lần cân, biết rằng đồng tiền giả nhẹ hơn đồng tiền thật. Mỗi một lần cân có thể cân nhiều đồng tiền một lúc. Kế hoạch cần phải được thiết lập từ trước.

**Bài toán 25 (MMO 1990, 8.5).** Bảng điện bao gồm $$64$$ bóng đèn, được điều khiển bởi $$64$$ chiếc công tắc, mỗi bóng đèn bởi công tắc của mình. Mỗi một lần thực hiện có thể đồng thời nhấn một bộ công tắc bất kỳ và ghi lại những bóng nào sáng. Hỏi cần bao nhiêu lần thực hiện để có thể biết về tất cả các bóng đèn của bảng: Bóng đèn nào được điều khiển bởi công tắc nào?

Lưu ý một số tính chất của mã được xây dựng ở trên. Nó có $$2^4 = 16$$ từ mã, tổng hai từ mã bất kỳ theo modulo $$2$$ lại là từ mã (tức là mã này tuyến tính), khoảng cách mã bằng $$3$$. Khoảng cách này không thể nhỏ hơn $$3$$, vì nếu không thì nó không thể sửa lỗi, nhưng ta có thể tính tường minh khoảng cách này với chú ý rằng $$d(a, b) = d(a + b, 0)$$. Vì mã chứa từ mã có trọng $$0$$ (từ $$0$$) và khoảng cách mã bằng $$3$$ nên trong mã không có từ có trọng $$1$$ hay $$2$$. Với mỗi từ mã ta xét hình cầu bán kính $$1$$ với tâm tại từ này. Hình cầu này chứa, ngoài tâm ra còn $$7$$ bộ nhị phân (đỉnh của lập phương nhị phân $$7$$ chiều), thu được bằng cách thay trong bộ trung tâm đúng một trong $$7$$ ký tự thành ký tự đối.

Các hình cầu này với tâm tại các từ mã không giao nhau[^24] (không có đỉnh chung) và do đó trong tổng thể chứa $$2^4 \cdot 8 = 2^7$$ đỉnh khác nhau của hình lập phương, tức là tất cả các đỉnh của nó (hình cầu $$7$$ chiều có $$2^7$$ đỉnh). Những phép phủ đúng hình lập phương nhiều chiều bởi các hình cầu như thế được gọi là hoàn hảo, và mã tương ứng được gọi là mã hoàn hảo.

Trong [4], xuất phát từ tính chất hoàn hảo của mã đã xét đã giải thích cách xác định số đỉnh mã trên lớp thứ ba của hình lập phương $$7$$ chiều[^25], xem hình 2.

![Hình 2: Hình lập phương 7 chiều](/public/epsilon/so-16/figures/fig14-2.svg)

Ở đó đã tìm được phổ trọng lượng của nó, chính là số lượng từ của mỗi trọng lượng đã cho. Nó có dạng

$$
a_0 = 1, \quad a_1 = 0, \quad a_2 = 0, \quad a_3 = 7, \quad a_4 = 7, \quad a_5 = 0, \quad a_6 = 0, \quad a_7 = 1.
$$

Ở đó cũng đã giải thích rằng các từ mã trọng lượng $$3$$ xác định một cấu hình tổ hợp thú vị — hệ thống bộ ba Steiner[^26], và chứng tỏ rằng hệ thống bộ ba này đẳng cấu với cấu hình $$7$$ đường thẳng đi qua $$3$$ điểm trong mặt phẳng xạ ảnh trên $$7$$ điểm — gọi là mặt phẳng Fano[^27] (hình 3).

![Hình 3: Mặt phẳng Fano](/public/epsilon/so-16/figures/fig14-3.svg)

Các mã mà đỉnh của chúng nằm trên một lớp của hình lập phương, được gọi là mã đồng trọng. Như vậy, mã cực đại trọng lượng $$3$$ với độ dài khối bằng $$7$$ cũng có lực lượng là $$7$$. Các từ mã trọng lượng $$4$$ cũng tạo thành một cấu hình tổ hợp thú vị. Mỗi một từ khóa cho ta một tập con $$4$$ phần tử của tập hợp $$\{1, 2, 3, 4, 5, 6, 7\}$$ là các số thứ tự vị trí của $$1$$ trong từ này. Hệ thống $$7$$ bộ $$4$$ này tạo thành một ví dụ của sơ đồ khối, mà trong đó mỗi một cặp phần tử thuộc đúng hai bộ $$4$$[^28].

Các cấu hình nói trên (sơ đồ khối) của các lớp thứ ba và thứ tư còn có một tính chất thú vị nữa. Chúng đối ngẫu với nhau, cụ thể là: Bộ $$4$$ của sơ đồ khối thứ hai là phần bù của các bộ ba của sơ đồ khối thứ nhất trong tập hợp $$\{1, 2, 3, 4, 5, 6, 7\}$$.

---

## 5. Mã Hamming

> *Hai ngày nghỉ liền tôi đến phòng máy và nhận ra rằng tất cả các dữ liệu đã được tải lên nhưng không có điều gì được thực hiện. Tôi giận tím người vì tôi cần câu trả lời, và hai ngày nghỉ đã trôi qua một cách vô ích. Khi đó tôi nói với bản thân: “Quỷ thật, nếu như máy tính có thể phát hiện ra lỗi thì điều gì ngăn cản nó xác định lỗi xảy ra ở chỗ nào và sửa nó?”*
> — Richard Hamming theo John MacCormick, *“Chín thuật toán thay đổi thế giới”*

Chúng ta bắt đầu từ mã nhị phân Hamming. Mã này có thể xây dựng như sau. Xét $$n = 2^m - 1$$, $$k = n - m$$, và giả sử $$x_1, x_2, \ldots, x_k$$ là vector thông tin mà chúng ta cần mã hóa. Ta sẽ bổ sung vào vector này các ký tự kiểm tra $$x_{k+1}, \ldots, x_n$$ mà để tính chúng, ta nhân vector cột $$X = (x_1, x_2, \ldots, x_k)^T$$ với ma trận bậc $$(m, k)$$ $$M_n$$ (với $$m$$ hàng và $$k$$ cột) mà các cột của nó là tất cả các bộ độ dài $$m$$ gồm các số $$0$$ và $$1$$, có chứa ít nhất $$2$$ số $$1$$ (có tất cả $$2^m - 1 - m = n - m = k$$ bộ như vậy). Ta bổ sung vào ma trận này thêm $$m$$ cột, mỗi cột chứa đúng một số $$1$$ (có thể coi là chúng tạo thành ma trận vuông với các phần tử trên đường chéo chính bằng $$1$$), và thu được ma trận bậc $$(m, n)$$ $$H_n$$, có các cột là tất cả các bộ độ dài $$m$$, khác $$0$$ gồm các số $$0$$ và $$1$$. Cũng như ở phần 4, ta có thể kiểm tra được rằng với mọi từ mã $$x = (x_1, x_2, \ldots, x_n)$$ đẳng thức ma trận sau đây được thỏa mãn $$H_n x^T = 0$$.

Ma trận $$H$$ (tiếp theo ta sẽ bỏ chỉ số $$n$$ đi) được gọi là ma trận kiểm tra của mã này. Ma trận này cho phép chúng ta không chỉ kiểm tra được từ $$c$$ đã cho có phải là từ mã không, mà nó còn cho phép tìm được lỗi, nếu chỉ có một lỗi xảy ra.

Thật vậy, cũng như ở phần 4, ta có $$S = H r^T = H(c^T + e^T) = H e^T = H_i$$, trong đó $$e$$ là vector lỗi, có một số $$1$$ ở vị trí thứ $$i$$, còn $$H_i$$ là cột của ma trận $$H$$ với số thứ tự $$i$$. Vì tất cả các cột của $$H$$ là khác nhau và khác $$0$$ nên theo vector hội chứng $$S$$ ta có thể tìm được một cách chính xác vị trí lỗi.

Cũng như ở phần 4, ta xét một số tính chất của mã đã được xây dựng. Mã này có $$2^k$$ phần tử, nó tuyến tính, số chiều của nó như một không gian vector trên trường hai phần tử bằng $$k$$ (bởi vì nếu cơ sở của không gian gồm $$k$$ vector, thì không gian sẽ bao gồm tất cả các tổng của chúng, tức là $$2^k$$ tổng (tính cả tổng rỗng tương ứng với $$0$$ theo định nghĩa)), khoảng cách mã bằng $$3$$ (khoảng cách này không thể nhỏ hơn $$3$$, vì nếu thế thì nó không thể sửa lỗi). Vì mã chứa từ mã có trọng $$0$$ (từ $$0$$) và khoảng cách mã bằng $$3$$ nên trong mã không có từ có trọng $$1$$ hay $$2$$. Với mỗi từ mã ta xét hình cầu bán kính $$1$$ với tâm tại từ này. Hình cầu này chứa, ngoài tâm ra còn $$n$$ bộ nhị phân (đỉnh của lập phương nhị phân $$n$$ chiều). Các hình cầu này với tâm tại các từ mã không giao nhau và do đó trong tổng thể chứa $$2^k \cdot (n + 1) = 2^{k+m} = 2^n$$ đỉnh khác nhau của hình lập phương, tức là tất cả các đỉnh của nó. Vì vậy mã Hamming là hoàn hảo (và có thể xếp kín). Cũng hiển nhiên là mọi mã cực đại với khoảng cách $$3$$ sẽ có các tham số giống với mã Hamming.

Thật vậy, nếu như cận của đánh giá $$m(n, 3) \leqslant \frac{2^n}{n+1}$$ đạt được thì $$n + 1 = 2^m$$ (nếu không thì phân số đã cho không phải là số nguyên), từ đó $$m(n, 3) = 2^{n-m}$$. Như vậy bài toán 3 được giải quyết hoàn toàn, và bây giờ thì ta dễ dàng giải được bài toán dưới đây:

**Bài toán 26.** Hỏi có thể tìm được một số từ $$1$$ đến $$2048$$ với $$15$$ câu hỏi dạng (có/không) hay không, nếu ta có quyền trả lời sai ở một câu hỏi nào đó? Các câu hỏi phải được chọn trước.

Và một bài toán nữa theo chủ đề này:

**Bài toán 27 (19, trang 120).** Ba nhà thông thái có những chiếc mũ màu đen hoặc màu trắng. Người dẫn chương trình sẽ đội cho các nhà thông thái những chiếc mũ, sao cho mỗi người sẽ nhìn thấy mũ của hai người kia nhưng không nhìn thấy mũ của mình và không biết màu mũ của mình. Theo hiệu lệnh, các nhà thông thái sẽ đồng loạt đoán màu mũ. Mỗi một nhà thông thái sẽ dự đoán màu mũ dựa vào các màu mũ mà ông ta nhìn thấy ở hai người còn lại, nhưng họ được quyền bỏ qua, nghĩa là từ chối không đoán. Các nhà thông thái sẽ thắng nếu như ít nhất một người trong họ đoán đúng màu mũ đồng thời không có ai trong họ đoán sai. Trước khi cuộc chơi diễn ra các nhà thông thái đã được thông báo luật chơi và cho phép họ thảo luận trước chiến thuật chơi. Chiến thuật tối ưu là chiến thuật mà với tất cả cách sắp xếp mũ có thể cho nhiều trường hợp chiến thắng nhất.

a) Hãy đề xuất chiến thuật của các nhà thông thái sao cho họ chiến thắng trong nhiều hơn một nửa trường hợp.

b) Hãy đề xuất chiến thuật tối ưu và chứng minh là chiến thuật đó là tối ưu.

### 5.1. Mã Hamming $$q$$-phân

> *Tôi là cô gái tội nghiệp, rất kém về số học! Lớn hơn 2 đối với tôi đã là toán cao cấp rồi.*
> — Dmitry Emetz, *“Tanhia Grotter”*

Trong một số trường hợp cũng tồn tại cả mã $$q$$-phân hoàn hảo. Cận Hamming có thể đạt được chẳng hạn khi $$1 + (q - 1)n = q^m$$. Khi đó số phần tử của mã sẽ bằng $$q^{n-m}$$, trong đó $$n$$ là độ dài khối. Các mã như vậy có thể xây dựng trong trường hợp tồn tại trường hữu hạn $$q$$ phần tử[^29].

Trường là mọi tập hợp mà trên đó có thể định nghĩa hai phép toán cộng và nhân sao cho các phép toán này thỏa mãn các tính chất y như phép tính cộng và nhân các số hữu tỷ, cụ thể là tính giao hoán: $$a + b = b + a$$, $$a \cdot b = b \cdot a$$; tính kết hợp: $$(a + b) + c = a + (b + c)$$, $$(ab)c = a(bc)$$; tính phân phối: $$a(b + c) = ab + ac$$ và thỏa mãn các hằng đẳng thức $$a + 0 = a$$, $$a \cdot 1 = a$$, và có thể định nghĩa một cách duy nhất các phép toán ngược là phép trừ $$a - b$$ và phép chia $$a / b$$ thỏa mãn tính chất $$(a - b) + b = a$$, $$(a / b)b = a$$.

Từ đại số ta biết rằng số phần tử $$q$$ của mọi trường hữu hạn phải là lũy thừa của một số nguyên tố $$p$$, $$q = p^n$$, hơn nữa với mọi số $$q$$ như vậy tồn tại duy nhất một trường[^30] bậc $$q$$, gọi là trường Galois[^31] và ký hiệu là $$GF(q)$$. Ví dụ $$GF(2) = (\{0, 1\}, \oplus, \cdot)$$.

Ta xây dựng trên trường $$GF(q)$$ mã, là mở rộng của mã Hamming. Với mọi vector $$v$$ khác $$0$$ độ dài $$m$$ trên trường $$GF(q)$$ ta xét tập hợp các vector song song với nó $$\lambda v$$, trong đó $$\lambda \in GF(q) \setminus \{0\}$$. Tập hợp này tạo thành một đường thẳng trong không gian $$GF(q)^m$$, đi qua gốc tọa độ. Ta chọn trên mỗi một đường thẳng như vậy (số đường thẳng bằng $$n = (q^m - 1)/(q - 1)$$, vì chúng chỉ có một điểm chung là gốc tọa độ) một điểm bất kỳ khác với gốc tọa độ, ví dụ có thể chọn điểm mà tọa độ cuối cùng bằng $$1$$. Điều này luôn có thể thực hiện ngoại trừ trường hợp tất cả các điểm của đường thẳng có tọa độ cuối cùng bằng $$0$$. Trong trường hợp này có thể chọn điểm mà tọa độ gần cuối bằng $$1$$. Nếu lại không có điểm nào như vậy và tọa độ gần cuối bằng $$0$$ thì ta lại chọn điểm có tọa độ thứ ba kể từ cuối bằng $$1$$, ... Điểm như thế trên đường thẳng (và vector bán kính tương ứng) sẽ được xác định một cách duy nhất. Tất cả các vector khác sẽ thu được bằng cách nhân các vector được chọn cho các phần tử của trường (khi nhân với $$0$$ ta được vector $$0$$). Hiển nhiên là mọi vector khác $$0$$ của không gian $$GF(q)^m$$ sẽ thu được từ một trong các vector đã cho $$v_1, v_2, \ldots, v_n$$ bằng cách nhân với một phần tử khác $$0$$ của trường, hơn nữa biểu diễn như vậy là duy nhất.

Xét ma trận $$(m, n)$$ $$H_n$$ trên trường $$GF(q)$$, có cột là các vector $$v_1, v_2, \ldots, v_n$$ đã cho. Định nghĩa mã là tập hợp các vector $$c$$, sao cho $$H c^T = 0$$ (tức là không gian $$0$$ của ma trận đã cho). Khi đó $$H_n$$ là ma trận kiểm tra của mã đã cho. Mã này sửa một lỗi, bởi vì, cũng như ở phần 4, ta có

$$
S = H r^T = H(c^T + e^T) = H e^T = e_i H_i,
$$

trong đó $$e$$ là vector lỗi, có đúng một ký tự khác $$0$$, $$e_i$$ ở vị trí thứ $$i$$, còn $$H_i$$ là cột thứ $$i$$ của ma trận $$H$$. Bởi vì tất cả các cột đều khác nhau và khác cột $$0$$, và tích của chúng với các phần tử khác $$0$$ của trường cũng khác nhau nên theo vector $$S$$ có thể xác định một cách duy nhất cả vị trí $$i$$ của lỗi, cả giá trị $$e_i$$ của nó. Vì ma trận $$H_n$$ (sau khi đổi chỗ các cột một cách thích hợp) chứa ma trận con đơn vị bậc $$(m, m)$$, chiều của mã (chiều của không gian con $$0$$) bằng $$n - m$$, và có nghĩa là số phần tử của mã bằng $$q^{n-m}$$ (tập hợp tất cả các tổ hợp tuyến tính các vector cơ sở trên trường $$GF(q)$$ có lực lượng $$q^{n-m}$$), nghĩa là mã nằm chính xác ở cận của sắp xếp cầu và do đó là mã hoàn hảo. Như vậy phần d) của bài toán 4 đã được giải quyết. Lời giải phần b) độc giả có thể xem ở [2, trang 165–166].

---

## Ghi chú

[^21]: Claude Elwood Shannon (1916–2001), nhà toán học và kỹ sư người Mỹ, cha đẻ của lý thuyết thông tin.
[^22]: Ma trận vuông được gọi là đơn vị, nếu trên đường chéo chính là các số $$1$$, còn ở những vị trí khác là $$0$$. Đường chéo chính là đường chéo đi từ góc trên bên trái xuống góc dưới bên phải. Khi nhân ma trận đơn vị với một vector thì kết quả thu được là chính vector đó.
[^23]: Điều này xảy ra là vì có $$8$$ cột nhị phân khác nhau có chiều cao $$3$$.
[^24]: Nếu như các mặt cầu với tâm $$a, b$$ có điểm chung $$c$$ thì $$d(a, b) \leqslant d(a, c) + d(c, b) \leqslant 2$$, là điều không thể xảy ra.
[^25]: Lớp $$k$$ của hình lập phương bao gồm các đỉnh có trọng lượng $$k$$ và hiển nhiên bao gồm $$\binom{7}{k}$$ đỉnh.
[^26]: Jakov Steiner (1796–1863), nhà hình học nổi tiếng người Thụy Sĩ.
[^27]: Gino Fano (1871–1951), nhà toán học nổi tiếng người Ý.
[^28]: Về các sơ đồ khối xem trong [4, 14, 16].
[^29]: Có giả thuyết cho rằng với $$q$$ không phải là lũy thừa của số nguyên tố, các mã hoàn hảo như vậy sẽ không tồn tại.
[^30]: Chính xác đến đẳng cấu trường.
[^31]: Évariste Galois (1811–1832), nhà toán học vĩ đại người Pháp.

## Tài liệu

1. Берлекэмп Э. Р. *Алгебраическая теория кодирования*. М.: Мир, 1971.
2. Васильев Н. Б., Егоров А. А. *Задачи Всесоюзных математических олимпиад*. М.: Наука, 1988.
3. Гальперин Г. А., Толпыго А. К. *Московские математические олимпиады*. М.: Просвещение, 1986.
4. Гашков С. Б. Разностные множества, конечные геометрии, матрицы Заранкевича и экстремальные графы // *Математическое просвещение*. Сер. 3. Вып. 21. М.: МЦНМО, 2017. С. 145–185.
5. Гашков С. Б. Графы-расширители и их применения в теории кодирования // *Математическое просвещение*. Сер. 3. Вып. 13. М.: МЦНМО, 2009. С. 104–126.
6. Левенштейн В. И. Элементы теории кодирования // *Дискретная математика и математическая кибернетика*. Т. 1. М.: Наука, 1974.
7. Мак-Вильямс Ф. Дж., Слоэн Н. Дж. А. *Теория кодов, исправляющих ошибки*. М.: Связь, 1979.
8. Прасолов В. В. и др. *Московские математические олимпиады 1935–1957 гг.* М.: МЦНМО, 2010.
9. Прасолов В. В. и др. *Московские математические олимпиады 1958–1967 гг.* М.: МЦНМО, 2013.
10. Бегунц А. В. и др. *Московские математические олимпиады 1981–1992 гг.* М.: МЦНМО, 2017.
11. Фёдоров Р. М. и др. *Московские математические олимпиады 1993–2005 гг.* / 3-е изд. М.: МЦНМО, 2017.
12. Садовничий В. А., Григорьян А. А., Конягин С. В. *Задачи студенческих математических олимпиад*. М.: МГУ, 1987.
13. Сидельников В. М. *Теория кодирования*. М.: Физматлит, 2008.
14. Таранников Ю. В. *Комбинаторные свойства дискретных структур и приложения к криптологии*. М.: МЦНМО, 2011.
15. Фейеш Тот Л. *Расположения на плоскости, на сфере и в пространстве*. М.: Физматгиз, 1958.
16. Холл М. *Комбинаторика*. М.: Мир, 1970.
17. Чашкин А. В. *Дискретная математика*. М.: Академия, 2012.
18. Guruswami V., Sudan M. Improved decoding of Reed–Solomon and algebraic-geometric codes // *IEEE Trans. Inform. Theory*. 1999. Vol. 45. P. 1757–1767.
19. Winkler P. *Mathematical puzzles: a connoisseur’s collection*. Natick, USA: Taylor and Francis Inc., 2004.
