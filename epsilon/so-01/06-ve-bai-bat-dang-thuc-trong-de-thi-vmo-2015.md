---
layout: epsilon_article
issue_slug: "so-01"
slug: "06-ve-bai-bat-dang-thuc-trong-de-thi-vmo-2015"
section: "Chuyên đề VMO 2015"
title: "Về bài bất đẳng thức trong đề thi VMO 2015"
author: "Võ Quốc Bá Cẩn (Hà Nội)"
pages: "57–100"
year: 2015
lang: vi
permalink: /epsilon/so-01/ve-bai-bat-dang-thuc-trong-de-thi-vmo-2015/
---

## Tóm tắt

Trong kỳ thi chọn học sinh giỏi Quốc gia môn Toán năm 2015, đề thi ngày thứ nhất có bài toán bất đẳng thức sau:

**Bài toán 1.** *Cho $$a, b, c \geqslant 0$$. Chứng minh rằng*

$$3(a^2 + b^2 + c^2) \geqslant P \geqslant (a + b + c)^2,$$

*với $$P = (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right) + (a - b)^2 + (b - c)^2 + (c - a)^2$$.*

Bài viết này chúng tôi trình bày các ý kiến của mình về bài toán cũng như nêu ra các hướng tiếp cận khác nhau để đi đến lời giải. Bên cạnh các phân tích bình luận, chúng tôi cũng sẽ đề xuất một số bài toán với ý tưởng tương tự cho từng hướng tiếp cận để bạn đọc có thể tự rèn luyện thêm. Ở cuối bài viết, chúng tôi sẽ giới thiệu nguồn gốc, phát biểu và giải bài toán tổng quát của bài VMO nói trên.

## 1. Nhận xét chung

Với ý kiến chủ quan của mình, chúng tôi cho rằng đây là một bài toán khá hợp lý tương xứng với vị trí của nó trong đề thi. Trong thời gian 180 phút, các thí sinh phải làm 4 bài toán với các thể loại: Giải tích, Đại số, Tổ hợp và Hình học. Số lượng câu hỏi khá nhiều nhưng thời gian làm bài lại hạn chế, thế nên các bài toán đầu tiên không thể ra quá khó vì như thế sẽ tạo áp lực cho thí sinh.

Bài toán này ở mức độ trung bình, không dễ cũng không khó. Hình thức phát biểu cũng gọn gàng, đơn giản chứ không cồng kềnh phức tạp so với đề VMO năm 2014. Ngoài ra, bài toán này cũng có khá nhiều hướng để tiếp cận chứ không mẹo mực phức tạp như đề thi năm ngoái. Chính vì thế, việc chọn nó làm bài số 2 là khá phù hợp.

Tuy nhiên, điều đó không có nghĩa là bài toán này thực sự tốt. Ý tưởng của nó không mới nếu không muốn nói là đã khá quen thuộc với các em học sinh. Vì vậy, do quen dạng nên nhiều em "trúng tủ" có thể nhìn vào ngay và giải mà không cần phải nghĩ suy nhiều. Rõ ràng điều này sẽ khiến cho việc đánh giá chất lượng cũng như kết quả sẽ không được khách quan. Sẽ thật tuyệt nếu đề thi là những bài toán với ý tưởng mới mẻ nhưng lại nhẹ nhàng, tinh tế và không mẹo mực. Mong rằng các đề VMO sắp tới sẽ đáp ứng được điều này.

## 2. Các hướng tiếp cận cho bài toán

Vế trái của bất đẳng thức khá đơn giản. Dạng phát biểu của nó với tổng các bình phương gợi cho ta nghĩ đến đồng nhất thức Lagrange – một hằng đẳng thức quen thuộc được dùng để chứng minh bất đẳng thức Cauchy-Schwarz:

$$\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{i=1}^n b_i^2\right) - \left(\sum_{i=1}^n a_i b_i\right)^2 = \sum_{1 \leqslant i < j \leqslant n} (a_i b_j - a_j b_i)^2 \geqslant 0.$$

Cụ thể hơn, ta có đẳng thức sau:

$$3(a^2 + b^2 + c^2) - (a + b + c)^2 = (a - b)^2 + (b - c)^2 + (c - a)^2.$$

Do đó, bất đẳng thức vế trái có thể được viết dưới dạng:

$$(a + b + c)^2 \geqslant (a + b + c)\left(\sqrt{ab} + \sqrt{bc} + \sqrt{ca}\right).$$

Đến đây thì có lẽ bạn nào cũng sẽ nghĩ đến việc sử dụng bất đẳng thức quen thuộc $$x^2 + y^2 + z^2 \geqslant xy + yz + zx$$ (áp dụng cho $$x = \sqrt{a}$$, $$y = \sqrt{b}$$ và $$z = \sqrt{c}$$) để hoàn tất phép chứng minh.

Ở đây, ta sẽ dành sự quan tâm nhiều hơn cho bất đẳng thức vế phải. Nhận xét ban đầu cho thấy đây là một bất đẳng thức tương đối chặt vì dấu bằng xảy ra tại hai trường hợp $$a = b = c$$ và $$a = b, c = 0$$ (cùng các hoán vị tương ứng). Do đó, ta cần phải rất cẩn trọng trong các đánh giá của mình.

Ngoài ra, ta cũng thấy rằng chỗ khó của bài toán chính là ở các căn thức. Nếu ta có thể phá được dấu căn đưa bất đẳng thức về dạng đơn giản hơn thì chắc chắn bài toán cũng sẽ trở nên sáng sủa hơn. Đến đây, có hai ý tưởng chính như sau:

1. Đặt ẩn phụ để khử căn: Đây là một hướng đi khá tự nhiên vì các căn thức ở đây cũng đơn giản, các biểu thức dưới dấu căn chỉ có dạng bậc một. Do đó, chỉ cần một lần đặt ẩn phụ $$x = \sqrt{a}$$, $$y = \sqrt{b}$$, $$z = \sqrt{c}$$ là ta có thể khử được hết các căn thức và đưa về xét một bất đẳng thức thuần nhất bậc 4 đối với $$x, y, z$$. Bậc của bất đẳng thức mới cũng không quá cao nên đây là hướng đi hoàn toàn khả thi.
2. Sử dụng đánh giá để khử căn: Đây là ý tưởng thường thấy khi xử lý các bài toán có căn. Vấn đề được đặt ra ở đây là ta phải lựa chọn đánh giá đủ chặt sao cho các điều kiện dấu bằng phải được đảm bảo.

Các hướng tiếp cận được trình bày dưới đây hầu hết đều sử dụng hai ý tưởng trên làm tư tưởng chủ đạo:

### 2.1. Hướng 1: Khai triển trực tiếp

Đây có lẽ là hướng đi tự nhiên nhất cho bài toán này. Ta chỉ việc đặt $$x = \sqrt{a}$$, $$y = \sqrt{b}$$, $$z = \sqrt{c}$$ rồi nhân tung hết ra. Khi đó, bất đẳng thức cần chứng minh có thể được viết lại dưới dạng:

$$\sum x^4 + xyz \sum x + \sum xy(x^2 + y^2) \geqslant 4 \sum x^2 y^2. \tag{1}$$

Đến đây, nếu bạn nào có tìm hiểu sẽ nghĩ ngay đến bất đẳng thức Schur bậc 4:

$$x^2(x - y)(x - z) + y^2(y - z)(y - x) + z^2(z - x)(z - y) \geqslant 0.$$

Dạng khai triển của nó chính là:

$$\sum x^4 + xyz \sum x \geqslant \sum xy(x^2 + y^2). \tag{2}$$

Sự tương đồng giữa hai bất đẳng thức $$(1)$$ và $$(2)$$ gợi cho ta nghĩ đến việc dùng $$(2)$$ để đánh giá cho $$(1)$$. Ngoài ra, $$(2)$$ cũng có dấu bằng tại $$x = y = z$$ và $$x = y, z = 0$$ (cùng các hoán vị) tương ứng với trường hợp đẳng thức của $$(1)$$. Do đó, đây sẽ là một đánh giá khá ổn và ta có thể yên tâm về độ an toàn của nó. Thật vậy, sau khi đánh giá, ta chỉ cần xét bất đẳng thức:

$$2 \sum xy(x^2 + y^2) \geqslant 4 \sum x^2 y^2 \iff \sum xy(x^2 + y^2) \geqslant 2 \sum x^2 y^2$$

và nó chỉ là một hệ quả trực tiếp của bất đẳng thức AM-GM:

$$\sum xy(x^2 + y^2) \geqslant \sum (xy \cdot 2xy) = 2 \sum x^2 y^2.$$

**Lời bình.** Đặt ẩn phụ là một trong những kỹ năng cơ bản cần có trong bất đẳng thức. Nhiều bài toán có hình thức cồng kềnh phức tạp, tuy nhiên sau những bước đặt ẩn phụ đơn giản, ta có thể đưa bài toán trở về dạng mới mà ở đó nhiều ý tưởng (mà trong đó cũng có thể là gốc của bài toán) sẽ được phơi bày ra. Có nhiều kiểu đặt ẩn phụ, trong đó có ba kiểu sau rất thông dụng: Đặt ẩn phụ để làm đơn giản hình thức bài toán, đặt ẩn phụ để thuần nhất hóa hoặc đối xứng hóa, và đặt ẩn phụ lượng giác dựa vào dấu hiệu từ điều kiện giả thiết.

Dưới đây là một số ví dụ:

**Bài toán 2.** *Cho $$x, y, z$$ là các số thực dương. Chứng minh rằng*

$$\sum \sqrt{(x + y)(x + z)} \geqslant x + y + z + \sqrt{3(xy + yz + zx)}.$$

*Lời giải.* Đặt $$a = \sqrt{y + z}$$, $$b = \sqrt{z + x}$$ và $$c = \sqrt{x + y}$$. Khi đó, ta dễ thấy $$a, b, c$$ là ba cạnh của một tam giác và:

$$x = \frac{b^2 + c^2 - a^2}{2}, \quad y = \frac{c^2 + a^2 - b^2}{2}, \quad z = \frac{a^2 + b^2 - c^2}{2}.$$

Thay vào, ta viết được bất đẳng thức dưới dạng:

$$2\sum ab - \sum a^2 \geqslant \sqrt{3\left(2\sum a^2 b^2 - \sum a^4\right)},$$

hay

$$2\sum ab - \sum a^2 \geqslant \sqrt{3(a + b + c)(b + c - a)(c + a - b)(a + b - c)}.$$

Đến đây, ta lại đặt $$a = n + p$$, $$b = p + m$$ và $$c = m + n$$ với $$m, n, p > 0$$. Bất đẳng thức được viết lại thành:

$$mn + np + pm \geqslant \sqrt{3mnp(m + n + p)}.$$

Một kết quả đã quá quen thuộc. $$\square$$

**Bài toán 3 (IMO, 2001).** *Cho $$a, b, c > 0$$. Chứng minh rằng*

$$\frac{a}{\sqrt{a^2 + 8bc}} + \frac{b}{\sqrt{b^2 + 8ca}} + \frac{c}{\sqrt{c^2 + 8ab}} \geqslant 1.$$

*Lời giải.* Đặt $$x = \frac{a}{\sqrt{a^2 + 8bc}}$$, $$y = \frac{b}{\sqrt{b^2 + 8ca}}$$ và $$z = \frac{c}{\sqrt{c^2 + 8ab}}$$. Khi đó, bằng các biến đổi đơn giản, ta dễ thấy $$0 < x, y, z < 1$$ và:

$$\frac{8bc}{a^2} = \frac{1 - x^2}{x^2}, \quad \frac{8ca}{b^2} = \frac{1 - y^2}{y^2}, \quad \frac{8ab}{c^2} = \frac{1 - z^2}{z^2}.$$

Từ đó suy ra

$$512x^2 y^2 z^2 = (1 - x^2)(1 - y^2)(1 - z^2).$$

Theo yêu cầu của bài toán, ta cần chứng minh $$x + y + z \geqslant 1$$. Nếu điều này không đúng, tức $$x + y + z < 1$$, thì ta có

$$1 - x^2 > (x + y + z)^2 - x^2 = (y + z)(2x + y + z).$$

Đánh giá tương tự cho các biểu thức còn lại, ta thu được

$$512x^2 y^2 z^2 > \left[\prod (y + z)\right]\left[\prod (2x + y + z)\right].$$

Bằng cách sử dụng bất đẳng thức quen thuộc:

$$(m + n)(n + p)(p + m) \geqslant 8mnp, \quad \forall m, n, p > 0$$

lần lượt cho các bộ $$(x, y, z)$$ và $$(x + y, y + z, z + x)$$, ta có

$$\prod (2x + y + z) \geqslant 8 \prod (x + y) \geqslant 64xyz.$$

Từ đó suy ra

$$\left[\prod (y + z)\right]\left[\prod (2x + y + z)\right] \geqslant 8xyz \cdot 64xyz = 512x^2 y^2 z^2.$$

Mâu thuẫn nhận được cho ta kết quả bài toán. $$\square$$

**Bài toán 4.** *Cho $$a, b, c$$ là các số thực thỏa mãn điều kiện $$abc = 1$$. Chứng minh rằng*

$$\frac{1}{1 + a + a^2} + \frac{1}{1 + b + b^2} + \frac{1}{1 + c + c^2} \geqslant 1.$$

*Lời giải.* Do $$abc = 1$$ nên ta có thể chứng minh được tồn tại các số thực $$x, y, z$$ thỏa mãn $$a = \frac{yz}{x^2}$$, $$b = \frac{zx}{y^2}$$ và $$c = \frac{xy}{z^2}$$ (chẳng hạn, ta có thể chọn $$x = \frac{1}{\sqrt[3]{a}}$$, $$y = \frac{1}{\sqrt[3]{b}}$$, $$z = \frac{1}{\sqrt[3]{c}}$$). Khi đó, bất đẳng thức cần chứng minh có thể được viết lại thành:

$$\frac{x^4}{x^4 + x^2 yz + y^2 z^2} + \frac{y^4}{y^4 + y^2 zx + z^2 x^2} + \frac{z^4}{z^4 + z^2 xy + x^2 y^2} \geqslant 1.$$

Đến đây, bằng cách sử dụng bất đẳng thức Cauchy-Schwarz:

$$\text{VT} \geqslant \frac{(x^2 + y^2 + z^2)^2}{(x^4 + y^4 + z^4) + xyz(x + y + z) + (x^2 y^2 + y^2 z^2 + z^2 x^2)},$$

ta đưa được bài toán về xét một kết quả đã quá quen thuộc:

$$x^2 y^2 + y^2 z^2 + z^2 x^2 \geqslant xyz(x + y + z). \quad \square$$

**Bài toán 5.** *Cho $$x, y, z$$ là các số thực dương thỏa mãn điều kiện $$xy + yz + zx + 2xyz = 1$$. Giả sử $$z = \max\{x, y, z\}$$, chứng minh rằng*

$$\frac{1}{x} + \frac{1}{y} + \frac{1}{z} - 4(x + y + z) \geqslant \frac{(2z - 1)^2}{z(2z + 1)}.$$

*Lời giải.* Giả thiết $$xy + yz + zx + 2xyz = 1$$ có thể được viết lại dưới dạng $$\frac{1}{x + 1} + \frac{1}{y + 1} + \frac{1}{z + 1} = 2$$. Từ đó, ta dễ dàng chứng minh được tồn tại các số dương $$a, b, c$$ sao cho:

$$x = \frac{a}{b + c}, \quad y = \frac{b}{c + a}, \quad z = \frac{c}{a + b}.$$

Ngoài ra, do $$z = \max\{x, y, z\}$$ nên ta có $$c = \max\{a, b, c\}$$. Bất đẳng thức cần chứng minh được viết lại thành:

$$\frac{b + c}{a} + \frac{c + a}{b} + \frac{a + b}{c} - 4\left(\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b}\right) \geqslant \frac{(2c - a - b)^2}{c(2c + a + b)}.$$

Do $$\frac{a}{b} + \frac{a}{c} - \frac{4a}{b + c} = \frac{a(b - c)^2}{bc(b + c)}$$ nên bất đẳng thức tương đương với:

$$\frac{a(c - b)^2}{bc(b + c)} + \frac{b(c - a)^2}{ca(c + a)} + \frac{c(a - b)^2}{ab(a + b)} \geqslant \frac{(2c - a - b)^2}{c(2c + a + b)}.$$

Và ta sẽ chứng minh bất đẳng thức mạnh hơn là:

$$\frac{a(c - b)^2}{bc(b + c)} + \frac{b(c - a)^2}{ca(c + a)} \geqslant \frac{(2c - a - b)^2}{c(2c + a + b)},$$

hay

$$\frac{a(c - b)^2}{b(b + c)} + \frac{b(c - a)^2}{a(c + a)} \geqslant \frac{(2c - a - b)^2}{2c + a + b}.$$

Sử dụng bất đẳng thức Cauchy-Schwarz dạng cộng mẫu, ta có

$$\text{VT} \geqslant \frac{\left[\sqrt{\frac{a}{b}}(c - b) + \sqrt{\frac{b}{a}}(c - a)\right]^2}{2c + a + b}.$$

Từ đó, bài toán được đưa về chứng minh

$$\sqrt{\frac{a}{b}}(c - b) + \sqrt{\frac{b}{a}}(c - a) \geqslant 2c - a - b,$$

hay

$$\left(\sqrt{\frac{a}{b}} + \sqrt{\frac{b}{a}} - 2\right)c + a + b - 2\sqrt{ab} \geqslant 0.$$

Bất đẳng thức này hiển nhiên đúng theo AM-GM. $$\square$$

**Bài toán 6 (Việt Nam TST, 2001).** *Cho $$x, y, z$$ là các số thực dương thỏa mãn $$2x + 4y + 7z = 2xyz$$. Tìm giá trị nhỏ nhất của:*

$$P = x + y + z.$$

*Lời giải.* Đặt $$x = \sqrt{7}a$$, $$y = \frac{\sqrt{7}}{2}b$$, $$z = \frac{2\sqrt{7}}{7}c$$, ta có $$a + b + c = abc$$ và:

$$P = \frac{\sqrt{7}}{14}(14a + 7b + 4c).$$

Do $$a, b, c > 0$$ và $$a + b + c = abc$$ nên tồn tại $$A, B, C \in \left(0, \frac{\pi}{2}\right)$$ thỏa mãn $$A + B + C = \pi$$ và $$a = \tan A$$, $$b = \tan B$$, $$c = \tan C$$, suy ra

$$P = \frac{\sqrt{7}}{14}(14\tan A + 7\tan B + 4\tan C).$$

Biểu thức $$P$$ có dạng tổng hàm. Điều này gợi cho ta nhớ đến bất đẳng thức tiếp tuyến như sau: Nếu hàm số $$f(x)$$ khả vi bậc hai và lồi trên khoảng $$(a, b)$$ thì với mọi $$x, y \in (a, b)$$, ta đều có

$$f(x) \geqslant f(y) + f'(y) \cdot (x - y).$$

Do hàm số $$f(x) = \tan x$$ khả vi bậc hai và lồi trên $$\left(0, \frac{\pi}{2}\right)$$ nên theo bất đẳng thức trên, với mọi $$x, y \in \left(0, \frac{\pi}{2}\right)$$, ta có

$$\tan x \geqslant \tan y + (\tan y)'(x - y) = \tan y + (\tan^2 y + 1)(x - y).$$

Trong bất đẳng thức trên, lần lượt thay cặp số $$(x, y)$$ bởi các cặp $$\left(A, \arctan\frac{3}{\sqrt{7}}\right)$$, $$\left(B, \arctan\frac{5}{\sqrt{7}}\right)$$ và $$\left(C, \arctan\sqrt{7}\right)$$, ta thu được

$$\begin{aligned}
\tan A &\geqslant \frac{3}{\sqrt{7}} + \frac{16}{7}\left(A - \arctan\frac{3}{\sqrt{7}}\right), \\
\tan B &\geqslant \frac{5}{\sqrt{7}} + \frac{32}{7}\left(B - \arctan\frac{5}{\sqrt{7}}\right), \\
\tan C &\geqslant \sqrt{7} + 8\left(C - \arctan\sqrt{7}\right).
\end{aligned}$$

Từ đó suy ra (chú ý rằng $$\arctan\frac{3}{\sqrt{7}} + \arctan\frac{5}{\sqrt{7}} + \arctan\sqrt{7} = \pi$$):

$$\begin{aligned}
P &\geqslant \frac{\sqrt{7}}{14}\left[15\sqrt{7} + 32\left(\sum A - \arctan\frac{3}{\sqrt{7}} - \arctan\frac{5}{\sqrt{7}} - \arctan\sqrt{7}\right)\right] \\
&= \frac{\sqrt{7}}{14}\left[15\sqrt{7} + 32(A + B + C - \pi)\right] = \frac{15}{2}.
\end{aligned}$$

Đẳng thức xảy ra khi và chỉ khi $$x = 3$$, $$y = \frac{5}{2}$$, $$z = 2$$. $$\square$$

**Nhận xét.** Bất đẳng thức tiếp tuyến là một trong những kết quả quan trọng của hàm lồi. Nó là mấu chốt để xây dựng nên bất đẳng thức Karamata, một công cụ rất mạnh để xử lý các bất đẳng thức dạng tổng hàm. Bạn đọc có thể tìm đọc thêm về hai kết quả thú vị này trong bài viết chuyên đề của chúng tôi ở *Tài liệu Chuyên Toán, Giải tích 12* (Nhà xuất bản Giáo Dục, 2011).

Các số $$\arctan\frac{3}{\sqrt{7}}$$, $$\arctan\frac{5}{\sqrt{7}}$$, $$\arctan\sqrt{7}$$ được sử dụng ở trên không phải là những số ngẫu nhiên "mò" được. Vì yêu cầu bài toán là tìm min nên ta cần phải đánh giá $$P$$ lớn hơn hoặc bằng một hằng số nào đó. Do đó, khi sử dụng bất đẳng thức tiếp tuyến để đánh giá, ta cần chọn các hằng số thích hợp sao cho hệ số của $$A, B, C$$ phải bằng nhau để có thể tận dụng được giả thiết $$A + B + C = \pi$$ và biến đổi vế bé thành hằng số.

Như vậy, các số được sử dụng trong lời giải trên thực chất chính là nghiệm thu được từ hệ phương trình:

$$\begin{cases}
0 < x, y, z < \dfrac{\pi}{2}, \quad x + y + z = \pi \\
14(\tan^2 x + 1) = 7(\tan^2 y + 1) = 4(\tan^2 z + 1)
\end{cases}$$

**Bài toán 7 (Kiên Giang, 2014).** *Cho $$2014$$ số thực $$x_1, x_2, \ldots, x_{2014}$$ thuộc đoạn $$[-1, 1]$$ thỏa mãn $$\sum_{i=1}^{2014} x_i > 1$$. Chứng minh rằng tồn tại một số nguyên dương $$k$$ sao cho:*

$$\left\lvert \sum_{i=1}^k x_i - \sum_{i=k+1}^{2014} x_i \right\rvert \leqslant 1.$$

*Lời giải.* Ta thay $$2014$$ bởi một số $$n > 2$$ tổng quát hơn. Với mỗi $$1 \leqslant k \leqslant n$$, ta đặt $$a_k = \sum_{i=1}^k x_i$$, khi đó từ giả thiết suy ra

$$\lvert a_k - a_{k-1}\rvert \leqslant 1 < \lvert a_n\rvert, \quad \forall k = 1, \ldots, n \quad (\text{ở đây } a_0 = 0).$$

Theo yêu cầu đề bài, ta cần chứng minh tồn tại $$k \in \mathbb{N}^*$$ sao cho

$$\lvert a_n - 2a_k\rvert \leqslant 1. \tag{3}$$

Nếu có số $$1 \leqslant k \leqslant n - 1$$ sao cho $$(a_n - 2a_k)(a_n - 2a_{k+1}) \leqslant 0$$ thì

$$\lvert a_n - 2a_k\rvert + \lvert a_n - 2a_{k+1}\rvert = \lvert (a_n - 2a_k) - (a_n - 2a_{k+1})\rvert = 2\lvert a_{k+1} - a_k\rvert \leqslant 2.$$

Từ đó suy ra số nhỏ nhất trong hai số $$\lvert a_n - 2a_k\rvert$$, $$\lvert a_n - 2a_{k+1}\rvert$$ sẽ có giá trị không vượt quá $$1$$ và bài toán được chứng minh.

Xét trường hợp $$(a_n - 2a_k)(a_n - 2a_{k+1}) > 0$$ với mọi $$1 \leqslant k \leqslant n - 1$$. Ta chứng minh $$(3)$$ bằng phản chứng. Giả sử không tồn tại số $$k$$ nói trên, khi đó ta có

$$\lvert a_n - 2a_k\rvert > 1, \quad \forall 1 \leqslant k \leqslant n - 1. \tag{4}$$

Nếu $$a_n > 2a_{n-1}$$ thì do $$(a_n - 2a_{n-1})(a_n - 2a_n) > 0$$ nên ta suy ra $$a_n < 0$$. Mặt khác, do $$\lvert a_n\rvert > 1$$ nên ta có $$a_n < -1$$.

Do $$a_n - 2a_k$$ và $$a_n - 2a_{k+1}$$ có cùng dấu với mọi $$1 \leqslant k \leqslant n - 1$$ nên từ bất đẳng thức $$a_n > 2a_{n-1}$$, ta cũng suy ra $$a_n > 2a_1$$ và do đó $$1 + 2a_1 < a_n < -1$$ (theo $$(4)$$), tức $$a_1 < -1$$. Kết quả này đưa đến $$\lvert a_1\rvert > 1$$, mâu thuẫn với giả thiết bài toán.

Lý luận tương tự, trường hợp $$a_n < 2a_{n-1}$$ cũng không thể xảy ra. Những mâu thuẫn thu được cho ta kết quả của bài toán. $$\square$$

Sau đây là một số bài toán khác dành cho bạn đọc tự luyện:

**Bài toán 8 (VMO, 2005).** *Xét các số thực $$x, y$$ thỏa mãn điều kiện:*

$$x - 3\sqrt{x + 1} = 3\sqrt{y + 2} - y.$$

*Hãy tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức $$P = x + y$$.*

**Bài toán 9 (Olympic Nữ sinh Trung Quốc, 2004).** *Cho $$a, b, c$$ là các số thực dương. Tìm giá trị nhỏ nhất của biểu thức:*

$$P = \frac{4b}{a + 2b + c} + \frac{8c}{a + b + 2c} - \frac{a + 3c}{a + b + 3c}.$$

**Bài toán 10 (Thổ Nhĩ Kỳ, 2006).** *Cho $$x, y, z$$ là các số thực dương thỏa mãn $$xy + yz + zx = 1$$. Chứng minh rằng*

$$\frac{27}{4}(x + y)(y + z)(z + x) \geqslant \left(\sqrt{x + y} + \sqrt{y + z} + \sqrt{z + x}\right)^2 \geqslant 6\sqrt{3}.$$

**Bài toán 11.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\frac{a}{4a + 4b + c} + \frac{b}{4b + 4c + a} + \frac{c}{4c + 4a + b} \leqslant \frac{1}{3}.$$

**Bài toán 12 (IMO, 1983).** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng*

$$a^2 b(a - b) + b^2 c(b - c) + c^2 a(c - a) \geqslant 0.$$

**Bài toán 13 (Chọn đội tuyển Moldova, 2006).** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Gọi $$p$$ là nửa chu vi của tam giác đó, chứng minh bất đẳng thức sau:*

$$a\sqrt{\frac{(p - b)(p - c)}{bc}} + b\sqrt{\frac{(p - c)(p - a)}{ca}} + c\sqrt{\frac{(p - a)(p - b)}{ab}} \geqslant p.$$

**Bài toán 14 (IMO, 2008).** *Cho $$x, y, z \neq 1$$ là các số thực thỏa mãn điều kiện $$xyz = 1$$. Chứng minh rằng*

$$\left(\frac{x}{x - 1}\right)^2 + \left(\frac{y}{y - 1}\right)^2 + \left(\frac{z}{z - 1}\right)^2 \geqslant 1.$$

**Bài toán 15.** *Cho $$a, b, c$$ là các số dương thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$\frac{1}{(1 + a)^2} + \frac{1}{(1 + b)^2} + \frac{1}{(1 + c)^2} + \frac{2}{(1 + a)(1 + b)(1 + c)} \geqslant 1.$$

**Bài toán 16.** *Cho $$a, b, c$$ là các số thực dương thỏa mãn $$abc = 1$$. Chứng minh rằng*

*a) $$\frac{1}{\sqrt{5a + 4}} + \frac{1}{\sqrt{5b + 4}} + \frac{1}{\sqrt{5c + 4}} \leqslant 1$$.*

*b) $$\frac{1}{\sqrt{1 + 3a} + 1} + \frac{1}{\sqrt{1 + 3b} + 1} + \frac{1}{\sqrt{1 + 3c} + 1} \leqslant 1$$.*

**Bài toán 17.** *Cho $$x_1, x_2, \ldots, x_n$$ là các số thực dương thỏa mãn:*

$$\frac{1}{1 + x_1} + \frac{1}{1 + x_2} + \cdots + \frac{1}{1 + x_n} = 1.$$

*Chứng minh rằng*

$$\sqrt{x_1} + \sqrt{x_2} + \cdots + \sqrt{x_n} \geqslant (n - 1)\left(\frac{1}{\sqrt{x_1}} + \frac{1}{\sqrt{x_2}} + \cdots + \frac{1}{\sqrt{x_n}}\right).$$

**Bài toán 18.** *Cho $$x_1, x_2, \ldots, x_n$$ là các số thực dương thỏa mãn:*

$$\frac{1}{1 + x_1} + \frac{1}{1 + x_2} + \cdots + \frac{1}{1 + x_n} = \frac{n}{2}.$$

*Tìm giá trị nhỏ nhất của biểu thức:*

$$P = \sum_{i=1}^n \sum_{j=1}^n \frac{1}{x_i + x_j}.$$

**Bài toán 19 (Nga, 2004).** *Cho số tự nhiên $$n > 3$$. Xét các số thực dương $$x_1, x_2, \ldots, x_n$$ có tích bằng $$1$$. Chứng minh rằng*

$$\frac{1}{1 + x_1 + x_1 x_2} + \frac{1}{1 + x_2 + x_2 x_3} + \cdots + \frac{1}{1 + x_n + x_n x_1} > 1.$$

**Bài toán 20 (Trung Quốc, 2004).** *Cho $$a, b, c, d$$ là các số thực dương thỏa mãn $$abcd = 1$$. Chứng minh rằng*

$$\frac{1}{(1 + a)^2} + \frac{1}{(1 + b)^2} + \frac{1}{(1 + c)^2} + \frac{1}{(1 + d)^2} \geqslant 1.$$

**Bài toán 21.** *Cho $$a, b, c > 0$$ thỏa mãn $$abc = 1$$. Chứng minh rằng*

$$\frac{a}{a + b + 1} + \frac{b}{b + c + 1} + \frac{c}{c + a + 1} \geqslant 1.$$

**Bài toán 22.** *Cho $$x, y, z$$ là các số thực dương thỏa mãn điều kiện $$x^2 + y^2 + z^2 + 2xyz = 1$$. Chứng minh các bất đẳng thức sau:*

*a) $$xyz \leqslant \frac{1}{8}$$.*

*b) $$x + y + z \leqslant \frac{3}{2}$$.*

*c) $$xy + yz + zx \leqslant \frac{3}{4} \leqslant x^2 + y^2 + z^2$$.*

*d) $$xy + yz + zx \leqslant \frac{1}{2} + 2xyz$$.*

**Bài toán 23.** *Cho $$x, y, z$$ là các số thực dương thỏa mãn điều kiện $$xyz = x + y + z + 2$$. Chứng minh các bất đẳng thức sau:*

*a) $$xy + yz + zx \geqslant 2(x + y + z)$$.*

*b) $$\sqrt{x} + \sqrt{y} + \sqrt{z} \leqslant \frac{3}{2}\sqrt{xyz}$$.*

**Bài toán 24 (APMO, 2004).** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$(a^2 + 2)(b^2 + 2)(c^2 + 2) \geqslant 9(ab + bc + ca).$$

**Bài toán 25 (Trung Quốc, 1996).** *Cho $$n \in \mathbb{N}^*$$, $$x_0 = 0$$, $$x_i > 0$$ với mọi $$i = 1, 2, \ldots, n$$ và $$x_1 + x_2 + \cdots + x_n = 1$$. Chứng minh rằng*

$$1 \leqslant \sum_{i=1}^n \frac{x_i}{\sqrt{1 + x_0 + x_1 + \cdots + x_{i-1}}\sqrt{x_i + \cdots + x_n}} < \frac{\pi}{2}.$$

**Bài toán 26 (Trung Quốc, 2003).** *Cho $$a_1, a_2, \ldots, a_{2n}$$ là các số thực thỏa mãn $$\sum_{i=1}^{2n-1} (a_i - a_{i+1})^2 = 1$$. Tìm giá trị lớn nhất của:*

$$P = (a_{n+1} + a_{n+2} + \cdots + a_{2n}) - (a_1 + a_2 + \cdots + a_n).$$

**Bài toán 27 (IMO, 2006).** *Tìm số $$M$$ nhỏ nhất để bất đẳng thức:*

$$ab(a^2 - b^2) + bc(b^2 - c^2) + ca(c^2 - a^2) \leqslant M(a^2 + b^2 + c^2)^2$$

*đúng với mọi số thực $$a, b, c$$.*

Trước khi kết thúc phần này, xin được nói thêm một chút về bất đẳng thức Schur bậc 4:

$$\sum x^4 + xyz\sum x \geqslant \sum xy(x^2 + y^2).$$

Đây là một bất đẳng thức rất chặt (chặt hơn cả bất đẳng thức Schur bậc 3), nó đúng với mọi bộ số thực $$x, y, z$$ chứ không đòi hỏi các biến phải không âm. Thật vậy, bằng cách sử dụng phương pháp SOS được trình bày ở phần sau, ta viết được

$$\sum x^2(x - y)(x - z) = \frac{1}{2}\sum (x - y)^2 (x + y - z)^2 \geqslant 0.$$

Chính vì điều này, bất đẳng thức có thể được dùng để xử lý rất hiệu quả cho các bài toán đối xứng ba biến với dấu bằng biên, đặc biệt là các bất đẳng thức thuần nhất bậc 4.

Dưới đây là một số ví dụ:

**Bài toán 28.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\frac{(b + c)^2}{a^2 + bc} + \frac{(c + a)^2}{b^2 + ca} + \frac{(a + b)^2}{c^2 + ab} \geqslant 6.$$

*Lời giải.* Sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\text{VT} \geqslant \frac{\left[(b + c)^2 + (c + a)^2 + (a + b)^2\right]^2}{(b + c)^2(a^2 + bc) + (c + a)^2(b^2 + ca) + (a + b)^2(c^2 + ab)}.$$

Từ đó, bài toán được đưa về chứng minh

$$2(a^2 + b^2 + c^2 + ab + bc + ca)^2 \geqslant 3\sum (b + c)^2(a^2 + bc).$$

Sau khi khai triển và rút gọn, bất đẳng thức trên có dạng:

$$2\sum a^4 + \sum ab(a^2 + b^2) + 2abc\sum a \geqslant 6\sum a^2 b^2,$$

hay

$$2\left[\sum a^4 + abc\sum a - \sum ab(a^2 + b^2)\right] + 3\sum ab(a^2 + b^2) \geqslant 6\sum a^2 b^2.$$

Đến đây, bằng cách sử dụng bất đẳng thức Schur bậc 4 và một số đánh giá đơn giản, ta dễ có điều phải chứng minh. $$\square$$

**Bài toán 29.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{1}{2a^2 + bc} + \frac{1}{2b^2 + ca} + \frac{1}{2c^2 + ab} \geqslant \frac{8}{(a + b + c)^2}.$$

*Lời giải.* Sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\text{VT} \geqslant \frac{4(a + b + c)^2}{(b + c)^2(2a^2 + bc) + (c + a)^2(2b^2 + ca) + (a + b)^2(2c^2 + ab)}.$$

Từ đó, bài toán được đưa về chứng minh

$$(a + b + c)^4 \geqslant 2\left[(b + c)^2(2a^2 + bc) + (c + a)^2(2b^2 + ca) + (a + b)^2(2c^2 + ab)\right].$$

Sau khi khai triển và rút gọn, bất đẳng thức trên có dạng:

$$\sum a^4 + 2\sum ab(a^2 + b^2) + 4abc\sum a \geqslant 6\sum a^2 b^2.$$

Đến đây, bằng cách sử dụng bất đẳng thức Schur bậc 4, ta đưa được về xét một bất đẳng thức mới là:

$$3\sum ab(a^2 + b^2) + 3abc\sum a \geqslant 6\sum a^2 b^2.$$

Một kết quả khá hiển nhiên. $$\square$$

**Nhận xét.** Cách đánh giá bằng bất đẳng thức Cauchy-Schwarz có một kỹ thuật riêng của nó chứ không phải ta ngẫu nhiên chọn thêm các đại lượng $$(b + c)^2$$, $$(c + a)^2$$, $$(a + b)^2$$ để nhân vào. Chú ý rằng bất đẳng thức đã cho có dấu bằng tại trường hợp $$a = b, c = 0$$ (và các hoán vị) nên nếu đánh giá theo lối thông thường (chẳng hạn như $$\sum \frac{1}{2a^2 + bc} \geqslant \frac{9}{\sum (2a^2 + bc)}$$), ta sẽ không đảm bảo được dấu bằng. Thế nên, ta cần phải có sự điều chỉnh. Để thu được lời giải như trên, chúng tôi đã sử dụng Cauchy-Schwarz với kèm thêm tham số phụ:

$$\left(\sum \frac{1}{2a^2 + bc}\right)\left[\sum (2a^2 + bc)(ma + nb + nc)^2\right] \geqslant (m + 2n)^2(a + b + c)^2$$

rồi chọn $$m, n$$ sao cho hệ tỉ lệ khi xét dấu bằng cũng thỏa mãn tại trường hợp $$a = b, c = 0$$ (và các hoán vị). Kỹ thuật này giống như một phép cân bằng hệ số cho các bất đẳng thức mà ta đã đoán trước được dấu bằng.

Giống như ở trên, chúng tôi cũng xin đưa ra một số bài tập để bạn đọc tự rèn luyện thêm kỹ năng này:

**Bài toán 30.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\sum \frac{1}{a^2 + ab + b^2} \geqslant \frac{21}{2(a^2 + b^2 + c^2) + 5(ab + bc + ca)}.$$

**Bài toán 31.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\sum \frac{1}{4a^2 - ab + 4b^2} \geqslant \frac{9}{7(a^2 + b^2 + c^2)}.$$

**Bài toán 32.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{1}{22a^2 + 5bc} + \frac{1}{22b^2 + 5ca} + \frac{1}{22c^2 + 5ab} \geqslant \frac{1}{(a + b + c)^2}.$$

**Bài toán 33.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{2a^2 - bc}{b^2 - bc + c^2} + \frac{2b^2 - ca}{c^2 - ca + a^2} + \frac{2c^2 - ab}{a^2 - ab + b^2} \geqslant 3.$$

**Bài toán 34.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{a^2 - bc}{2b^2 - 3bc + 2c^2} + \frac{b^2 - ca}{2c^2 - 3ca + 2a^2} + \frac{c^2 - ab}{2a^2 - 3ab + 2b^2} \geqslant 0.$$

### 2.2. Hướng 2: Phương pháp SOS

Đây là hướng đi tự nhiên thứ hai sau phương pháp khai triển. Trước hết, ta cũng sẽ đặt ẩn phụ $$x, y, z$$ như hướng 1 ở trên để khử căn tiện cho việc quan sát. Ta đưa bài toán về chứng minh:

$$(x^2 + y^2 + z^2)(xy + yz + zx) + \sum (x^2 - y^2)^2 \geqslant (x^2 + y^2 + z^2)^2.$$

Trong bất đẳng thức trên, có hai số hạng cùng chứa nhân tử $$x^2 + y^2 + z^2$$. Một cách tự nhiên, ta nghĩ đến việc ghép hai số hạng đó với nhau. Lúc này, bất đẳng thức được viết lại thành:

$$\sum (x^2 - y^2)^2 \geqslant (x^2 + y^2 + z^2)(x^2 + y^2 + z^2 - xy - yz - zx).$$

Sự xuất hiện của tổng bình phương $$\sum (x^2 - y^2)^2$$ bên vế trái và phân tích đã quá quen thuộc:

$$\sum x^2 - \sum xy = \frac{1}{2}\sum (x - y)^2$$

gợi cho ta nghĩ ngay đến việc dùng phương pháp phân tích bình phương SOS để xử lý bài toán. Cụ thể, ta viết được bất đẳng thức cần chứng minh dưới dạng:

$$S_x(y - z)^2 + S_y(z - x)^2 + S_z(x - y)^2 \geqslant 0,$$

trong đó $$S_x = f(x, y, z) = 2(y + z)^2 - (x^2 + y^2 + z^2) = y^2 + z^2 + 4yz - x^2$$, còn $$S_y = f(y, z, x)$$, $$S_z = f(z, x, y)$$ được định nghĩa tương tự.

Đến đây, ta chỉ việc sử dụng các tiêu chuẩn của phương pháp là được. Giả sử $$x \geqslant y \geqslant z$$, khi đó ta có

$$S_y = z^2 + x^2 + 4zx - y^2 \geqslant 0, \quad S_z = x^2 + y^2 + 4xy - z^2 \geqslant 0$$

và

$$S_x + S_y = 2z^2 + 4zx + 4yz \geqslant 0.$$

Do $$x - z \geqslant y - z \geqslant 0$$ nên $$(z - x)^2 \geqslant (y - z)^2$$. Từ đó suy ra

$$S_x(y - z)^2 + S_y(z - x)^2 + S_z(x - y)^2 \geqslant (S_x + S_y)(y - z)^2 \geqslant 0.$$

**Lời bình.** Một điều cần chú ý là khi sử dụng phương pháp SOS, các bạn cần phải chứng minh lại các tiêu chuẩn của nó. Nhiều bạn cẩu thả chỉ ghi gọn là $$S_x + S_y \geqslant 0$$, $$S_y + S_z \geqslant 0$$ rồi suy ra điều phải chứng minh. Như thế là chưa được.

Ngoài cách sử dụng các tiêu chuẩn SOS như trên, ta cũng có cách biến đổi mà không phải sử dụng tiêu chuẩn nào dựa trên đồng nhất thức đơn giản:

$$\sum (x - y)^2(x - z)(y - z) = 0. \tag{3}$$

Có thể thấy điểm mấu chốt gây khó khăn trong việc xử lý tổng:

$$\sum (x - y)^2(x^2 + y^2 + 4xy - z^2) \geqslant 0$$

chính là phần số âm ở mỗi số hạng, chẳng hạn như $$-z^2$$ trong số hạng $$(x - y)^2(x^2 + y^2 + 4xy - z^2)$$. Nếu ta đem cộng với tổng $$\sum (x - y)^2(x - z)(y - z)$$ với một số lượng thích hợp vào sẽ làm tăng số lượng $$z^2$$ lên ở số hạng này và rất có thể sẽ thu được một đại lượng không âm. Cụ thể, ta hy vọng sẽ có số $$k$$ sao cho:

$$x^2 + y^2 + 4xy - z^2 + k(x - z)(y - z) \geqslant 0$$

$$\iff (x + y)^2 + (2 + k)xy - kz(x + y) + (k - 1)z^2 \geqslant 0.$$

Quan sát một chút, có thể thấy ngay nếu chọn $$k = 2$$ thì ta sẽ viết được biểu thức $$(x + y)^2 - kz(x + y) + (k - 1)z^2$$ dưới dạng bình phương. Từ đó, ta thu được một lời giải ngắn gọn thú vị sau:

Bất đẳng thức cần chứng minh tương đương với

$$\sum (x - y)^2(x^2 + y^2 + 4xy - z^2) + 2\sum (x - y)^2(x - z)(y - z) \geqslant 0,$$

hay

$$\sum (x - y)^2\left[(x + y - z)^2 + 4xy\right] \geqslant 0.$$

Đồng nhất thức $$(3)$$ đã giúp chúng ta xử lý được bài toán theo một lối SOS rất thú vị để đưa đến một bất đẳng thức hiển nhiên. Đây cũng là một kinh nghiệm của chúng tôi tích lũy được khi tìm hiểu về phương pháp SOS. Tất nhiên, đồng nhất $$(3)$$ chỉ hiệu quả ở các bất đẳng thức đối xứng bậc 4. Với các bất đẳng thức bậc cao, chúng ta cần một đồng nhất thức tổng quát hơn để tăng cường tính hiệu quả. Chúng ta có một kết quả thú vị sau (bạn đọc có thể tự chứng minh): Cho $$f(x, y, z)$$ là một đa thức đối xứng với hai biến $$x, y$$. Khi đó, ta có thể phân tích:

$$\sum \left[(x - y)^2(x - z)(y - z) \cdot f(x, y, z)\right] = (x - y)^2(y - z)^2(z - x)^2 \cdot g(x, y, z)$$

trong đó $$g(x, y, z)$$ là một đa thức đối xứng với ba biến $$x, y, z$$.

Nhờ vào đồng nhất thức trên mà chúng tôi đã xử lý thành công rất nhiều bất đẳng thức bằng phương pháp SOS rất đơn giản chứ không cần phải dùng tiêu chuẩn phức tạp nào.

Dưới đây là một số ví dụ:

**Bài toán 35.** *Cho $$a, b, c > 0$$ có tổng bằng $$3$$. Chứng minh rằng*

$$9\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c} - 3\right) \geqslant 8(a^2 + b^2 + c^2 - 3).$$

*Lời giải.* Ta có các biến đổi quen thuộc sau:

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} - 3 = \frac{1}{3}(a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) - 3 = \frac{1}{3}\sum \frac{(a - b)^2}{ab},$$

$$a^2 + b^2 + c^2 - 3 = a^2 + b^2 + c^2 - \frac{1}{3}(a + b + c)^2 = \frac{1}{3}\sum (a - b)^2.$$

Do đó, bất đẳng thức có thể được viết lại dưới dạng:

$$\sum (a - b)^2\left(\frac{9}{ab} - 8\right) \geqslant 0,$$

hay

$$\sum c(a - b)^2(9 - 8ab) \geqslant 0.$$

Đến đây, ta có để ý rằng:

$$\begin{aligned}
9 - 8ab &= (a + b + c)^2 - 8ab \\
&= (a + b)^2 - 8ab + 2c(a + b) + c^2 \\
&= (a + b)^2 - 6c(a + b) + 9c^2 - 8(a - c)(b - c) \\
&= (a + b - 3c)^2 - 8(a - c)(b - c).
\end{aligned}$$

Từ đó, ta có thể viết lại bất đẳng thức như sau:

$$\sum c(a - b)^2(a + b - 3c)^2 - 8\sum c(a - b)^2(a - c)(b - c) \geqslant 0.$$

Vì $$\sum c(a - b)^2(a - c)(b - c) = 0$$ và $$\sum c(a - b)^2(a + b - 3c)^2 \geqslant 0$$ nên bất đẳng thức cuối hiển nhiên đúng. $$\square$$

**Bài toán 36 (Iran, 1996).** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$(ab + bc + ca)\left[\frac{1}{(a + b)^2} + \frac{1}{(b + c)^2} + \frac{1}{(c + a)^2}\right] \geqslant \frac{9}{4}.$$

*Lời giải.* Bất đẳng thức cần chứng minh tương đương với

$$\sum \left[\frac{4(ab + bc + ca)}{(a + b)^2} - 3\right] \geqslant 0.$$

Ta có

$$\begin{aligned}
\text{VT} &= \sum \frac{4bc + 4ca - 3a^2 - 3b^2 - 2ab}{(a + b)^2} \\
&= \sum \frac{(c - a)(3a + b) - (b - c)(a + 3b)}{(a + b)^2} \\
&= \sum \frac{(c - a)(3a + b)}{(a + b)^2} - \sum \frac{(b - c)(a + 3b)}{(a + b)^2} \\
&= \sum (a - b)\left[\frac{3b + c}{(b + c)^2} - \frac{3a + c}{(a + c)^2}\right] \\
&= \sum \frac{(a - b)^2(3ab + ac + bc - c^2)}{(a + c)^2(b + c)^2}.
\end{aligned}$$

Từ đó, bất đẳng thức được đưa về chứng minh

$$\sum (a^2 - b^2)^2(3ab + ac + bc - c^2) \geqslant 0.$$

Do $$3ab + ac + bc - c^2 = 4ab - (a - c)(b - c)$$ nên bất đẳng thức trên có thể được viết lại thành:

$$4\sum ab(a^2 - b^2)^2 - \sum (a^2 - b^2)^2(a - c)(b - c) \geqslant 0.$$

Mặt khác, ta lại có

$$\sum (a^2 - b^2)^2(a - c)(b - c) = (a - b)^2(b - c)^2(c - a)^2$$

nên bất đẳng thức trên tương đương với

$$4\sum ab(a^2 - b^2)^2 \geqslant (a - b)^2(b - c)^2(c - a)^2.$$

Đến đây, sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\begin{aligned}
\text{VT} &\geqslant \frac{4\left[ab(a^2 - b^2) + bc(b^2 - c^2) + ca(c^2 - a^2)\right]^2}{ab + bc + ca} \\
&= \frac{4(a + b + c)^2(a - b)^2(b - c)^2(c - a)^2}{ab + bc + ca} \\
&\geqslant 12(a - b)^2(b - c)^2(c - a)^2,
\end{aligned}$$

từ đó dễ dàng suy ra kết quả cần chứng minh. $$\square$$

**Bài toán 37.** *Cho $$a, b, c$$ là các số thực. Chứng minh rằng*

$$\frac{ab}{a^2 + b^2 + 3c^2} + \frac{bc}{b^2 + c^2 + 3a^2} + \frac{ca}{c^2 + a^2 + 3b^2} \leqslant \frac{3}{5}.$$

*Lời giải.* Bất đẳng thức cần chứng minh tương đương với

$$\sum \left(1 - \frac{5ab}{a^2 + b^2 + 3c^2}\right) \geqslant 0.$$

Đến đây, bằng cách tách SOS tương tự như trên, ta viết được bất đẳng thức dưới dạng:

$$\sum (a - b)^2(9a^2 + 9b^2 + 5c^2 - 2ab - 10ac - 10bc)(a^2 + b^2 + 3c^2) \geqslant 0.$$

Ta có

$$9a^2 + 9b^2 + 5c^2 - 2ab - 10c(a + b) = (3a + 3b - 5c)^2 - 20(a - c)(b - c)$$

và

$$\sum (a - b)^2(a - c)(b - c)(a^2 + b^2 + 3c^2) = 2(a - b)^2(b - c)^2(c - a)^2,$$

do đó bất đẳng thức trên tương đương với

$$\sum (a - b)^2(3a + 3b - 5c)^2(a^2 + b^2 + 3c^2) \geqslant 40(a - b)^2(b - c)^2(c - a)^2.$$

Sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\begin{aligned}
\text{VT} &\geqslant \frac{1}{5}\sum (a - b)^2(3a + 3b - 5c)^2(a + b - 3c)^2 \\
&\geqslant \frac{1}{15}\left[\sum (a - b)(3a + 3b - 5c)(a + b - 3c)\right]^2 \\
&= \frac{1024}{15}(a - b)^2(b - c)^2(c - a)^2,
\end{aligned}$$

từ đó dễ dàng suy ra kết quả cần chứng minh. $$\square$$

Chú ý rằng mỗi một bất đẳng thức trong ba ví dụ nêu trên đều có những hai trường hợp dấu bằng. Điều này chứng tỏ chúng là những bất đẳng thức khá chặt. Thế nhưng, với phương pháp tách SOS mới này, công việc xử lý lại trở nên khá nhẹ nhàng.

Dưới đây, chúng tôi xin được nêu thêm một số bài toán áp dụng khác để bạn đọc thử sức và so sánh với phương pháp cũ.

**Bài toán 38 (Việt Nam TST, 2006).** *Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng*

$$(a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) \geqslant 6\left(\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b}\right).$$

**Bài toán 39.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{1}{2a^2 + bc} + \frac{1}{2b^2 + ca} + \frac{1}{2c^2 + ab} \geqslant \frac{6}{a^2 + b^2 + c^2 + ab + bc + ca}.$$

**Bài toán 40.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} \geqslant \frac{3(a^2 + b^2 + c^2)}{(a + b + c)^2} + \frac{1}{2}.$$

**Bài toán 41 (Làm chặt Việt Nam TST 1996).** *Cho $$a, b, c$$ là các số thực. Chứng minh bất đẳng thức sau:*

$$\frac{4}{7}\left[(a + b)^4 + (b + c)^4 + (c + a)^4\right] \geqslant a^4 + b^4 + c^4 + (a + b + c)^4.$$

**Bài toán 42 (Tổng quát đề chọn Olympic Iran 2009).** *Cho các số thực $$a, b, c$$ có tổng bằng $$3$$. Chứng minh rằng với mọi $$k \geqslant \frac{5}{8}$$, ta có*

$$\frac{1}{a^2 + b^2 + k} + \frac{1}{b^2 + c^2 + k} + \frac{1}{c^2 + a^2 + k} \leqslant \frac{3}{2 + k}.$$

*(Trường hợp $$k = 2$$ kèm thêm điều kiện $$a, b, c > 0$$ chính là bài bất đẳng thức trong đề chọn đội tuyển Iran năm 2009).*

**Bài toán 43 (Tổng quát đề Olympic Toán Ba Lan 1996).** *Cho $$a, b, c$$ là các số thực có tổng bằng $$1$$. Chứng minh rằng với mọi số thực $$k$$ thỏa mãn $$9k^2 - 26k + 1 \leqslant 0$$, ta đều có*

$$\frac{a}{a^2 + k} + \frac{b}{b^2 + k} + \frac{c}{c^2 + k} \leqslant \frac{9}{1 + 9k}.$$

*(Trường hợp $$k = 1$$ kèm thêm điều kiện $$a, b, c \geqslant -\frac{3}{4}$$ chính là bài bất đẳng thức trong đề thi Olympic Toán Ba Lan năm 1996).*

**Bài toán 44.** *Cho $$p > 0$$ và các số thực $$a, b, c$$. Đặt:*

$$F(a, b, c) = \sum \frac{p(3 - p)a^2 + 2(1 - p)bc}{pa^2 + b^2 + c^2} - \frac{3(1 + p)(2 - p)}{2 + p}.$$

*Chứng minh rằng $$(p - 1) \cdot F(a, b, c) \geqslant 0$$.*

### 2.3. Hướng 3: Đánh giá khử căn

Một hướng đi khác thay cho đặt ẩn phụ là tìm cách đánh giá phá căn thức. Cụ thể, ta sẽ tìm các đánh giá thích hợp cho $$\sqrt{ab}, \sqrt{bc}, \sqrt{ca}$$ với chiều $$\geqslant$$ để phá dấu căn. Thường thì với các dạng căn tích như thế này, cách phá căn thông dụng là sử dụng bất đẳng thức AM-GM. Tuy nhiên, ở bài toán này, nó lại cho đánh giá với chiều ngược lại:

$$\sqrt{ab} \leqslant \frac{a + b}{2}, \quad \sqrt{bc} \leqslant \frac{b + c}{2}, \quad \sqrt{ca} \leqslant \frac{c + a}{2}$$

không phải chiều ta cần. Có cách nào để điều chỉnh không nhỉ?

Một ý tưởng thú vị ở đây là sử dụng nghịch đảo. Như đã biết, với bất đẳng thức dương thì nghịch đảo của nó sẽ đảo chiều. Do đó, ta có thể nghĩ đến việc viết $$\sqrt{ab}$$ thành $$\frac{ab}{\sqrt{ab}}$$ rồi đánh giá:

$$\sqrt{ab} \geqslant \frac{2ab}{a + b}. \tag{4}$$

Như vậy là sẽ phá được căn thức với chiều ta muốn. Tuy nhiên, một điều cần lưu ý ở đây là số $$0$$ không có nghịch đảo. Thế nên nếu một trong các căn thức có một số bằng $$0$$ thì ta không thể dùng cách này được. Do đó, cần phải xét trường hợp để loại trừ tình huống ngoài ý muốn này.

Nếu trong $$a, b, c$$ có một số bằng $$0$$, chẳng hạn $$c = 0$$, thì bất đẳng thức cần chứng minh sẽ trở thành:

$$(a + b)\sqrt{ab} + (a - b)^2 + a^2 + b^2 \geqslant (a + b)^2.$$

Công việc ở đây là khá đơn giản vì ta đã có $$(a + b)\sqrt{ab} \geqslant 2ab$$.

Tiếp theo, ta xét trường hợp $$a, b, c > 0$$. Lúc này, ta đã có thể sử dụng được $$(4)$$. Bài toán được đưa về chứng minh

$$2\left(\sum a\right)\left(\sum \frac{ab}{a + b}\right) + \sum (a - b)^2 \geqslant \left(\sum a\right)^2.$$

Sau khi thu gọn, nó có dạng:

$$2\left(\sum a\right)\left(\sum \frac{ab}{a + b}\right) \geqslant 4\sum ab - \sum a^2.$$

Vì $$a + b + c$$ có thể tách ra các đại lượng $$a + b, b + c, c + a$$ liên quan đến mẫu của các số hạng của tổng $$\sum \frac{ab}{a + b}$$ nên ta có thể xử lý rút gọn vế trái theo cách sau:

$$\text{VT} = 2\sum \frac{ab(a + b + c)}{a + b} = 2\sum ab\left(1 + \frac{c}{a + b}\right) = 2\sum ab + 2abc\sum \frac{1}{a + b}.$$

Khi đó, bất đẳng thức có thể viết lại thành:

$$2abc\left(\frac{1}{a + b} + \frac{1}{b + c} + \frac{1}{c + a}\right) \geqslant 2(ab + bc + ca) - a^2 - b^2 - c^2.$$

Đến đây thì ý tưởng tự nhiên là sử dụng bất đẳng thức Cauchy-Schwarz dạng cộng mẫu để làm giảm số lượng các phân thức:

$$\frac{1}{a + b} + \frac{1}{b + c} + \frac{1}{c + a} \geqslant \frac{9}{2(a + b + c)}$$

và đưa bài toán về xét một bất đẳng thức mới:

$$\frac{9abc}{a + b + c} \geqslant 2(ab + bc + ca) - a^2 - b^2 - c^2.$$

Tuy nhiên, đây chính là bất đẳng thức Schur bậc ba.

**Lời bình.** Ở đây, chúng tôi muốn chú ý với các bạn về cách tách các tích $$ab, bc, ca, abc$$ được sử dụng trong lời giải trên.

Như ta đã biết, những bất đẳng thức mà trong các trường hợp dấu bằng của chúng có trường hợp không tại tâm thì thường khó đánh giá hơn các bất đẳng thức bình thường. Nguyên nhân là ở các bộ hoán vị. Một bất đẳng thức đối xứng (hoặc hoán vị) nếu có dấu bằng tại bộ $$(A, B, C)$$ thì cũng sẽ đạt được dấu bằng tại các hoán vị của nó là $$(B, C, A)$$ và $$(C, A, B)$$. Do đó, để đánh giá thành công thì ta phải tìm được một đánh giá sao cho nó đảm bảo được cả ba trường hợp. Rõ ràng rất khó!

Đối với các bài toán có dấu bằng tại biên thì cách tách trên cho ta một kỹ thuật xử lý đặc biệt hiệu quả. Thật vậy, giả sử ta cần chứng minh bất đẳng thức $$f(a, b, c) \geqslant 0$$ với dấu bằng là $$a = kb$$ ($$k \neq 0$$), $$c = 0$$ (và các hoán vị) chẳng hạn (ở đây chỉ xin lấy ví dụ một trường hợp cụ thể để phân tích, còn nhiều trường hợp khác cũng có thể xử lý tương tự). Khi đó, nếu viết được bất đẳng thức trên dưới dạng:

$$ab \cdot g(a, b, c) + bc \cdot g(b, c, a) + ca \cdot g(c, a, b) \geqslant 0$$

thì ta chỉ cần quan tâm đánh giá biểu thức đại diện $$g(a, b, c)$$ theo dấu bằng $$a = kb, c = 0$$ là đủ mà không cần chú ý nhiều đến các hoán vị của bộ này. Nếu đánh giá thành công thì sau khi nhân thêm $$ab$$ vào hai vế, ta sẽ thu được một đánh giá cho số hạng $$ab \cdot g(a, b, c)$$ với dấu bằng xảy ra tại $$ab = 0$$ và $$a = kb, c = 0$$. Hiển nhiên đánh giá này sẽ đảm bảo được cả ba trường hợp hoán vị của $$a = kb, c = 0$$.

Từ đây, ta thấy rằng các điều kiện sẽ càng thuận lợi hơn nếu ta tách ra được số hạng có dạng $$abc \cdot h(a, b, c)$$. Lúc này, $$h(a, b, c)$$ có thể được đánh giá khá là "vô tư", bởi lẽ tại trường hợp biên thì tích $$abc$$ đã bằng $$0$$ mất rồi, thế nên khi nhân vào thì kiểu gì cũng đảm bảo được dấu bằng biên. Sau đây là một số ví dụ mà chúng tôi đã áp dụng thành công ý tưởng này để xử lý:

**Bài toán 45 (VMO, 1996).** *Cho $$a, b, c$$ là các số thực dương thỏa mãn điều kiện $$ab + bc + ca + abc = 4$$. Chứng minh rằng*

$$a + b + c \geqslant ab + bc + ca.$$

*Lời giải.* Điều kiện giả thiết có thể được viết lại thành:

$$\frac{1}{a + 2} + \frac{1}{b + 2} + \frac{1}{c + 2} = 1.$$

Từ đó, ta chứng minh được tồn tại các số thực dương $$x, y, z$$ sao cho $$a = \frac{2x}{y + z}$$, $$b = \frac{2y}{z + x}$$ và $$c = \frac{2z}{x + y}$$. Khi đó, bất đẳng thức cần chứng minh có thể được viết lại thành:

$$\frac{x}{y + z} + \frac{y}{z + x} + \frac{z}{x + y} \geqslant 2\sum \frac{xy}{(y + z)(z + x)}.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$\begin{aligned}
\text{VP} &\leqslant \sum xy\left[\frac{1}{(y + z)^2} + \frac{1}{(z + x)^2}\right] = \sum \frac{xy}{(y + z)^2} + \sum \frac{xy}{(z + x)^2} \\
&= \sum \frac{xy}{(y + z)^2} + \sum \frac{zx}{(y + z)^2} = \sum \frac{xy + zx}{(y + z)^2} = \text{VT}.
\end{aligned}$$

Bài toán được chứng minh xong. $$\square$$

**Bài toán 46.** *Cho $$a, b, c$$ là các số không âm. Chứng minh rằng*

$$\sum a\sqrt{a^2 + 2bc} \geqslant \left(2 - \sqrt{3}\right)\sum a^2 + 2\left(\sqrt{3} - 1\right)\sum ab.$$

*Lời giải.* Dễ thấy bất đẳng thức hiển nhiên đúng nếu trong $$a, b, c$$ có hai số cùng bằng $$0$$, do đó ta chỉ cần xét trường hợp $$(a + b)(b + c)(c + a) > 0$$. Khi đó, bất đẳng thức cần chứng minh có thể được viết lại dưới dạng:

$$\sum a\left(\sqrt{a^2 + 2bc} - a\right) \geqslant \left(\sqrt{3} - 1\right)\left(2\sum ab - \sum a^2\right)$$

$$\iff 2abc\sum \frac{1}{\sqrt{a^2 + 2bc} + a} \geqslant \left(\sqrt{3} - 1\right)\left(2\sum ab - \sum a^2\right).$$

Đến đây, bằng cách sử dụng bất đẳng thức Cauchy-Schwarz:

$$\sum \frac{1}{\sqrt{a^2 + 2bc} + a} \geqslant \frac{9}{\sum \sqrt{a^2 + 2bc} + a + b + c} \geqslant \frac{9}{\sqrt{3\sum (a^2 + 2bc)} + a + b + c} = \frac{9\left(\sqrt{3} - 1\right)}{2(a + b + c)}$$

ta đưa được bài toán về chứng minh:

$$\frac{9abc}{a + b + c} \geqslant 2(ab + bc + ca) - a^2 - b^2 - c^2.$$

Đây chính là bất đẳng thức Schur bậc ba quen thuộc. $$\square$$

**Bài toán 47.** *Cho $$x, y, z$$ là các số thực dương. Chứng minh rằng*

$$(x + y + z)^2(x^2 + y^2)(y^2 + z^2)(z^2 + x^2) \geqslant 8(x^2 y^2 + y^2 z^2 + z^2 x^2)^2.$$

*Lời giải.* Đặt $$a = x^2$$, $$b = y^2$$ và $$c = z^2$$. Khi đó, sử dụng bất đẳng thức AM-GM, ta có

$$(x + y + z)^2 = a + b + c + 2\sqrt{ab} + 2\sqrt{bc} + 2\sqrt{ca} \geqslant a + b + c + \frac{4ab}{a + b} + \frac{4bc}{b + c} + \frac{4ca}{c + a}.$$

Do đó, ta chỉ cần chứng minh:

$$(a + b + c)(a + b)(b + c)(c + a) + 4\sum ab(a + c)(b + c) \geqslant 8(ab + bc + ca)^2.$$

Sau khi khai triển và rút gọn, bất đẳng thức trên có dạng:

$$ab(a^2 + b^2) + bc(b^2 + c^2) + ca(c^2 + a^2) \geqslant 2(a^2 b^2 + b^2 c^2 + c^2 a^2),$$

hay

$$ab(a - b)^2 + bc(b - c)^2 + ca(c - a)^2 \geqslant 0. \quad \square$$

**Bài toán 48.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\frac{a}{4a + 4b + c} + \frac{b}{4b + 4c + a} + \frac{c}{4c + 4a + b} \leqslant \frac{1}{3}.$$

*Lời giải.* Nhân hai vế bất đẳng thức cho $$4(a + b + c)$$ với chú ý:

$$\frac{4a(a + b + c)}{4a + 4b + c} = a + \frac{3ca}{4a + 4b + c},$$

ta biến đổi được nó về dạng:

$$\frac{ca}{4a + 4b + c} + \frac{ab}{4b + 4c + a} + \frac{bc}{4c + 4a + b} \leqslant \frac{a + b + c}{9}.$$

Đến đây, sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\frac{1}{4a + 4b + c} = \frac{1}{2(2a + b) + (2b + c)} \leqslant \frac{1}{9}\left(\frac{2}{2a + b} + \frac{1}{2b + c}\right).$$

Từ đó suy ra

$$\begin{aligned}
\text{VT} &\leqslant \frac{2}{9}\sum \frac{ca}{2a + b} + \frac{1}{9}\sum \frac{ca}{2b + c} \\
&= \frac{2}{9}\sum \frac{ab}{2b + c} + \frac{1}{9}\sum \frac{ca}{2b + c} \\
&= \frac{1}{9}\sum \frac{2ab + ca}{2b + c} = \text{VP}.
\end{aligned}$$

Bài toán được chứng minh xong. $$\square$$

**Bài toán 49 (IMO, 1999).** *Cho số tự nhiên $$n \geqslant 2$$. Tìm hằng số $$C$$ nhỏ nhất sao cho bất đẳng thức:*

$$\sum_{1 \leqslant i < j \leqslant n} x_i x_j (x_i^2 + x_j^2) \leqslant C(x_1 + x_2 + \cdots + x_n)^4$$

*đúng với mọi $$x_1, \ldots, x_n \geqslant 0$$. Với hằng số tìm được, hãy xác định xem đẳng thức xảy ra khi nào?*

*Lời giải.* Đặt $$A = \sum_{1 \leqslant i < j \leqslant n} x_i x_j (x_i^2 + x_j^2)$$. Khi đó, bằng cách sử dụng bất đẳng thức AM-GM, ta có

$$\begin{aligned}
A &\leqslant \sum_{1 \leqslant i < j \leqslant n} x_i x_j \left(x_i^2 + x_j^2 + \sum_{k \neq i, k \neq j} x_k^2\right) = \left(\sum_{1 \leqslant i < j \leqslant n} x_i x_j\right)\left(\sum_{i=1}^n x_i^2\right) \\
&= \frac{1}{2}\left(2\sum_{1 \leqslant i < j \leqslant n} x_i x_j\right)\left(\sum_{i=1}^n x_i^2\right) \leqslant \frac{1}{2}\left(\frac{2\sum_{1 \leqslant i < j \leqslant n} x_i x_j + \sum_{i=1}^n x_i^2}{2}\right)^2 \\
&= \frac{1}{2}\left[\frac{\left(\sum_{i=1}^n x_i\right)^2}{2}\right]^2 = \frac{1}{8}\left(\sum_{i=1}^n x_i\right)^4.
\end{aligned}$$

Dấu bằng xảy ra khi và chỉ khi $$x_i x_j (x_i^2 + x_j^2) = x_i x_j (x_1^2 + x_2^2 + \cdots + x_n^2)$$ với mọi $$i < j$$ và $$x_1^2 + x_2^2 + \cdots + x_n^2 = 2\sum_{1 \leqslant i < j \leqslant n} x_i x_j$$. Để có được điều này thì trong các số $$x_i$$ phải có $$n - 2$$ số bằng $$0$$, hai số còn lại bằng nhau. Vì có thể tìm được bộ số $$x_i$$ để dấu bằng có thể xảy ra nên ta dễ dàng suy ra $$C_{\min} = \frac{1}{8}$$. $$\square$$

Sau đây là một số bài toán khác để bạn đọc tự rèn luyện:

**Bài toán 50.** *Cho $$a, b, c$$ là các số không âm. Chứng minh rằng*

$$a\sqrt{a^2 + 3bc} + b\sqrt{b^2 + 3ca} + c\sqrt{c^2 + 3ab} \geqslant 2(ab + bc + ca).$$

**Bài toán 51 (Mỹ, 2001).** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a^2 + b^2 + c^2 + abc = 4$$. Chứng minh rằng*

$$0 \leqslant ab + bc + ca - abc \leqslant 2.$$

**Bài toán 52.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Chứng minh rằng*

$$\frac{a^2 + b^2}{a + b} + \frac{b^2 + c^2}{b + c} + \frac{c^2 + a^2}{c + a} \leqslant \frac{3(a^2 + b^2 + c^2)}{a + b + c}.$$

**Bài toán 53.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$ab + bc + ca = 1$$. Chứng minh rằng*

$$\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} \geqslant a^2 + b^2 + c^2 + \frac{3abc}{\sqrt[3]{(a + b)(b + c)(c + a)}}.$$

**Bài toán 54.** *Cho $$n \in \mathbb{N}^*$$. Xét các số thực không âm $$a, b, c$$ thay đổi thỏa mãn $$a + b + c = 1$$. Tìm giá trị lớn nhất của biểu thức:*

$$P = \frac{(ab)^n}{1 - ab} + \frac{(bc)^n}{1 - bc} + \frac{(ca)^n}{1 - ca}.$$

**Bài toán 55.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a^2 + b^2 + c^2 = 1$$. Chứng minh rằng*

$$\frac{b + c}{1 - ab} + \frac{c + a}{1 - bc} + \frac{a + b}{1 - ca} \leqslant 3(a + b + c).$$

**Bài toán 56.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 3$$. Chứng minh rằng*

$$5\left[\frac{a(b + c)}{a + 1} + \frac{b(c + a)}{b + 1} + \frac{c(a + b)}{c + 1}\right] \geqslant 4(ab + bc + ca) + 3abc.$$

**Bài toán 57.** *Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng*

$$\frac{a^4}{a^3 + b^3} + \frac{b^4}{b^3 + c^3} + \frac{c^4}{c^3 + a^3} \geqslant \frac{a + b + c}{2}.$$

**Bài toán 58.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$a\sqrt{b^2 + 4c^2} + b\sqrt{c^2 + 4a^2} + c\sqrt{a^2 + 4b^2} \leqslant \frac{3}{4}.$$

### 2.4. Hướng 4: Sử dụng hàm lồi

Chắc hẳn bạn đọc yêu Toán đều biết đến tính chất thú vị sau của hàm lồi: Nếu hàm số $$f(x)$$ liên tục và lồi trên đoạn $$[a, b]$$ thì giá trị lớn nhất của nó sẽ đạt được một trong hai điểm $$x = a$$ hoặc $$x = b$$, còn đối với hàm lõm thì sẽ là giá trị nhỏ nhất.

Thế nhưng, lại không có nhiều bạn nghĩ đến việc sử dụng tính chất này vào giải toán. Một trong những nguyên nhân có lẽ là ở tính chất của hàm lồi. Như ở trên đã đề cập, hàm lồi sẽ đạt cực đại tại biên và hàm lõm sẽ đạt cực tiểu tại biên. Nhưng ở bài toán này thì lại không có biên rõ ràng, các biến có biên dưới nhưng lại không có biên trên.

Một điều nữa cũng cần phải nói đến là hầu hết các bạn học sinh đều chỉ có tầm nhìn "vĩ mô" mà chưa có đến cái nhìn "vi mô". Có nghĩa là đề bài cho bất đẳng thức bao nhiêu biến thì các bạn chỉ nhìn bằng đúng bấy nhiêu biến chứ không nghĩ đến tầm nhìn khác đi. Đó là một tầm nhìn sai lầm. Trên thực tế, để có được lời giải thành công thì ta nên bắt đầu bằng những thứ nhỏ nhặt nhất, chú ý đến mọi khía cạnh.

Bất đẳng thức đã cho có dạng đối xứng với ba biến $$a, b, c$$, thế thì nó cũng là bất đẳng thức đối xứng với hai biến bất kỳ nào đó trong ba biến trên. Chắc hẳn các bạn vẫn còn nhớ chúng ta đã học từ cấp 2 rất nhiều rằng các bài toán đối xứng hai ẩn có thể được xử lý hiệu quả bằng phép đặt ẩn phụ tổng-tích $$S = x + y$$, $$P = xy$$ nhờ vào quan hệ của chúng: $$S^2 \geqslant 4P$$.

Cụ thể hơn, nếu ta cố định $$c$$ thì bất đẳng thức sẽ có dạng đối xứng với $$a$$ và $$b$$. Khi đó, nhờ phép đặt $$S = a + b$$, $$P = ab$$, ta có thể chuyển bất đẳng thức về dạng:

$$g(S, P) \geqslant 0.$$

Khi đó, nếu ta cố định $$S$$ nữa thì đây sẽ chỉ còn là một bất đẳng thức với một biến là $$P$$ và lúc này $$P$$ đã được chặn miền với đủ biên trên lẫn biên dưới là $$\left[0, \frac{S^2}{4}\right]$$.

Đến đây, nếu ta có thể suy xét được tính đơn điệu hoặc tính lồi lõm của $$g_P(S, P)$$ thì cũng có thể đưa ra được kết luận về tính chất các cực trị của nó để rồi từ đó đi đến lời giải.

Lời giải chi tiết theo hướng này như sau: Đặt $$f(a, b, c) = \text{VT} - \text{VP}$$. Khi đó, ta phải chứng minh $$f(a, b, c) \geqslant 0$$. Cố định $$c$$ và $$S = a + b$$. Đặt $$P = ab$$ thì ta có $$0 \leqslant P \leqslant \frac{S^2}{4}$$. Ta có biến đổi:

$$\sqrt{a} + \sqrt{b} = \sqrt{a + b + 2\sqrt{ab}} = \sqrt{S + 2\sqrt{P}}$$

và $$(a - b)^2 + (b - c)^2 + (c - a)^2 - (a + b + c)^2 = h(P)$$, trong đó $$h(P)$$ là một biểu thức bậc nhất của $$P$$. Do đó:

$$f(a, b, c) = (S + c)\left(\sqrt{P} + \sqrt{c}\sqrt{S + 2\sqrt{P}}\right) + h(P) = g(P).$$

Nếu cả hai số $$a, b$$ đều bằng $$0$$ thì bất đẳng thức hiển nhiên đúng nên ta chỉ cần xét trường hợp $$S > 0$$ là đủ (lý luận này là để đảm bảo khoảng $$\left(0, \frac{S^2}{4}\right)$$ tồn tại, đảm bảo cho việc xét đạo hàm của $$g(P)$$). Dễ thấy hàm số $$g(P)$$ liên tục trên $$\left[0, \frac{S^2}{4}\right]$$. Ngoài ra, với mỗi $$P \in \left(0, \frac{S^2}{4}\right)$$, ta tính được:

$$g'(P) = (S + c)\left(\frac{1}{2\sqrt{P}} + \frac{\frac{1}{\sqrt{P}}}{2\sqrt{S + 2\sqrt{P}}}\right) + k$$

trong đó $$k$$ là hệ số cao nhất của $$h(P)$$. Rõ ràng $$g'(P)$$ là hàm giảm ngặt trên $$\left(0, \frac{S^2}{4}\right)$$ nên $$g(P)$$ là hàm lõm trên $$\left[0, \frac{S^2}{4}\right]$$. Từ đó suy ra

$$g(P) \geqslant \min\left\{g(0), g\left(\frac{S^2}{4}\right)\right\}, \quad \forall P \in \left[0, \frac{S^2}{4}\right].$$

Như thế, để chứng minh bất đẳng thức đã cho, ta chỉ cần chứng minh $$g(0) \geqslant 0$$ và $$g\left(\frac{S^2}{4}\right) \geqslant 0$$. Mặt khác, ta lại dễ thấy:

$$g(0) = f(S, 0, c), \quad g\left(\frac{S^2}{4}\right) = f\left(\frac{S}{2}, \frac{S}{2}, c\right).$$

Do đó, từ những lý luận ở trên, có thể thấy rằng ta chỉ cần xét bất đẳng thức tại hai trường hợp: có một số bằng $$0$$ hoặc có hai số bằng nhau, là đủ. Ở hướng 3, ta đã chứng minh được bất đẳng thức đúng tại trường hợp thứ nhất. Như vậy, ta chỉ còn phải kiểm tra trường hợp thứ hai nữa là được.

Giả sử $$a = b$$. Khi đó, bất đẳng thức trở thành

$$(2a + c)(a + 2\sqrt{ac}) + 2(a - c)^2 \geqslant (2a + c)^2.$$

Sau khi khai triển và rút gọn, ta phải chứng minh

$$4a\sqrt{ac} + 2c\sqrt{ac} + c^2 \geqslant 7ac.$$

Vế lớn có dạng tổng, còn vế bé có dạng tích gợi cho ta nghĩ ngay đến bất đẳng thức AM-GM để đánh giá:

$$4a\sqrt{ac} + 2c\sqrt{ac} + c^2 \geqslant 7\sqrt[7]{\left(a\sqrt{ac}\right)^4 \left(c\sqrt{ac}\right)^2 c^2} = 7ac. \quad \square$$

**Lời bình.** Bằng cách sử dụng hàm lồi và bất đẳng thức Karamata[^1], ta sẽ có thêm cách nhìn nhận tổng quan hơn cho nhiều vấn đề, nắm bắt được bản chất tốt hơn.

[^1]: Bất đẳng thức Karamata được xây dựng dựa trên khái niệm bộ trội và tính chất tiếp tuyến của hàm lồi: Cho hai bộ số không tăng $$A = (a_1, a_2, \ldots, a_n)$$ và $$B = (b_1, b_2, \ldots, b_n)$$, trong đó $$a_i, b_i$$ đều cùng thuộc vào một miền $$I$$. Ta nói rằng $$A$$ trội hơn $$B$$, ký hiệu $$A \succ B$$, nếu các điều kiện sau được thỏa mãn đồng thời: $$a_1 \geqslant b_1$$, $$a_1 + a_2 \geqslant b_1 + b_2$$, ..., $$a_1 + a_2 + \cdots + a_{n-1} \geqslant b_1 + b_2 + \cdots + b_{n-1}$$, và $$a_1 + a_2 + \cdots + a_{n-1} + a_n = b_1 + b_2 + \cdots + b_{n-1} + b_n$$. Lúc này, nếu $$f(x)$$ là một hàm khả vi bậc hai và lồi trên $$I$$ thì: $$f(a_1) + f(a_2) + \cdots + f(a_n) \geqslant f(b_1) + f(b_2) + \cdots + f(b_n)$$.

**Bài toán 59.** *Cho $$a, b, c \in [1, 2]$$. Chứng minh rằng*

$$(a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) \leqslant 10.$$

*Lời giải.* Cố định $$b, c$$. Đặt $$f(a) = (a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right)$$, ta có

$$f'(a) = \frac{1}{b} + \frac{1}{c} - \frac{b + c}{a^2}, \quad f''(a) = \frac{2(b + c)}{a^3} > 0.$$

Do vậy $$f(a)$$ là hàm lồi, suy ra giá trị lớn nhất của $$f(a)$$ trên đoạn $$[1, 2]$$ sẽ đạt được tại biên, tức là tại $$a = 1$$ hoặc $$a = 2$$.

Lập luận tương tự, ta cũng có kết luận như thế với $$b$$ và $$c$$. Từ đó với chú ý ở sự đối xứng của các biến, ta suy ra chỉ cần kiểm tra tính đúng đắn của bất đẳng thức trong các trường hợp sau:

1. Cả ba biến bằng nhau (cùng bằng $$1$$ hoặc $$2$$);
2. Có hai biến bằng $$1$$ và một biến bằng $$2$$;
3. Có hai biến bằng $$2$$ và một biến bằng $$1$$.

Những tính toán đơn giản cho thấy trong cả ba trường hợp này, bất đẳng thức của ta đều đúng. $$\square$$

**Bài toán 60.** *Cho $$x_1, x_2, \ldots, x_n \in [0, 1]$$. Chứng minh rằng*

$$(1 + x_1 + x_2 + \cdots + x_n)^2 \geqslant 4(x_1^2 + x_2^2 + \cdots + x_n^2).$$

*Lời giải.* Cố định $$x_2, \ldots, x_n$$. Đặt:

$$f(x_1) = 4(x_1^2 + x_2^2 + \cdots + x_n^2) - (x_1 + x_2 + \cdots + x_n + 1)^2.$$

Ta thấy ngay $$f''(x_1) = 8 - 2 = 6 > 0$$, suy ra $$f(x_1)$$ là hàm lồi. Và như vậy, $$f(x_1)$$ đạt giá trị lớn nhất khi $$x_1 = 0$$ hoặc $$x_1 = 1$$, suy ra ta chỉ cần xác lập tính đúng đắn của hai bất đẳng thức, thu được bất đẳng thức ban đầu với $$x_1 = 0$$ và $$x_1 = 1$$.

Lặp lại các lý luận này với mỗi một trong hai bất đẳng thức thu được, ta nhận được kết quả tương tự: chỉ cần kiểm tra tính đúng đắn của mỗi một trong hai bất đẳng thức tại $$x_2 = 0$$ và $$x_2 = 1$$. Tiếp tục lý luận tương tự, ta thu được là chỉ cần kiểm tra tính đúng đắn của tất cả $$2^n$$ bất đẳng thức, thu được từ bất đẳng thức ban đầu với một phần (có thể là rỗng) các biến số bằng $$0$$ và phần còn lại bằng $$1$$. Do tính đối xứng của bất đẳng thức ban đầu, có thể xét:

$$x_1 = x_2 = \cdots = x_k = 1, \quad x_{k+1} = x_{k+2} = \cdots = x_n = 0, \quad 0 \leqslant k \leqslant n.$$

Với các giá trị như vậy của biến số, bất đẳng thức có dạng:

$$(k + 1)^2 \geqslant 4k.$$

Một kết quả hiển nhiên, nó tương đương với $$(k - 1)^2 \geqslant 0$$. $$\square$$

**Bài toán 61 (Bất đẳng thức Turkevici).** *Cho $$a, b, c, d$$ là các số thực không âm. Chứng minh rằng*

$$a^4 + b^4 + c^4 + d^4 + 2abcd \geqslant a^2 b^2 + a^2 c^2 + a^2 d^2 + b^2 c^2 + b^2 d^2 + c^2 d^2.$$

*Lời giải.* Đặt $$x = a^2$$, $$y = b^2$$, $$z = c^2$$ và $$t = d^2$$. Khi đó, bất đẳng thức cần chứng minh tương đương với

$$x^2 + y^2 + z^2 + t^2 + 2\sqrt{xyzt} \geqslant xy + xz + xt + yz + yt + zt,$$

hay

$$(x + y)^2 + z^2 + t^2 + 2\sqrt{xyzt} \geqslant 3xy + (x + y)(z + t) + zt.$$

Cố định $$z, t$$, $$x + y = S$$ và đặt $$xy = P$$ thì ta có $$0 \leqslant P \leqslant \frac{S^2}{4}$$. Bất đẳng thức trên có thể viết lại dưới dạng:

$$f(P) = 2\sqrt{ztP} + S^2 + z^2 + t^2 - 3P - S(z + t) - zt.$$

Vì $$g(P) = \sqrt{P}$$ là hàm liên tục và lõm trên $$[0, +\infty)$$ nên ta cũng dễ thấy $$f(P)$$ cũng là hàm liên tục và lõm trên $$[0, +\infty)$$. Do đó:

$$f(P) \geqslant \min\left\{f(0), f\left(\frac{S^2}{4}\right)\right\}, \quad \forall P \in \left[0, \frac{S^2}{4}\right].$$

Như vậy, để chứng minh bất đẳng thức đã cho, ta chỉ cần xét hai bất đẳng thức $$f(0) \geqslant 0$$ và $$f\left(\frac{S^2}{4}\right) \geqslant 0$$. Một cách tương ứng, ta đưa được bài toán về xét tại hai trường hợp: $$xy = 0$$ và $$x = y$$. Tương tự, ta cũng chỉ cần xét hai trường hợp: $$zt = 0$$ và $$z = t$$. Kết hợp các lý luận lại, ta thấy chỉ cần xét 2 trường hợp lớn sau:

*Trường hợp 1:* Trong 4 số $$x, y, z, t$$ có một số bằng $$0$$. Giả sử $$t = 0$$, khi đó bất đẳng thức trở thành:

$$x^2 + y^2 + z^2 \geqslant xy + yz + zx.$$

Một kết quả đã quá quen thuộc.

*Trường hợp 2:* $$x = y$$ và $$z = t$$. Khi đó, ta dễ thấy bất đẳng thức có thể viết được dưới dạng $$(x - z)^2 \geqslant 0$$. $$\square$$

**Bài toán 62 (VMO, 1992).** *Cho $$n$$ ($$n > 2$$) số thực $$x_1, x_2, \ldots, x_n$$ thuộc đoạn $$[-1, 1]$$ có tổng bằng $$n - 3$$. Chứng minh rằng*

$$x_1^2 + x_2^2 + \cdots + x_n^2 \leqslant n - 1.$$

*Lời giải.* Do tính đối xứng nên không mất tính tổng quát, ta có thể giả sử $$1 \geqslant x_1 \geqslant \cdots \geqslant x_n \geqslant -1$$. Ta chứng minh:

$$(1, 1, \ldots, 1, 0, -1) \succ (x_1, x_2, \ldots, x_{n-2}, x_{n-1}, x_n).$$

Dễ thấy, từ giả thiết ta có

$$\begin{cases}
1 \geqslant x_1 \\
1 + 1 \geqslant x_1 + x_2 \\
\cdots\cdots\cdots \\
1 + 1 + \cdots + 1 \geqslant x_1 + x_2 + \cdots + x_{n-2} \\
1 + 1 + \cdots + 1 + 0 + (-1) = x_1 + x_2 + \cdots + x_{n-2} + x_{n-1} + x_n
\end{cases} \tag{5}$$

Do vậy, để chứng minh $$(5)$$, ta chỉ cần chứng minh

$$n - 2 = 1 + 1 + \cdots + 1 + 0 \geqslant x_1 + x_2 + \cdots + x_{n-1} = n - 3 - x_n.$$

Bất đẳng thức này tương đương với $$x_n \geqslant -1$$, hiển nhiên đúng theo giả thiết. Vậy $$(5)$$ được chứng minh.

Từ đó, sử dụng bất đẳng thức Karamata với chú ý rằng hàm $$f(x) = x^2$$ liên tục và lồi trên $$\mathbb{R}$$, ta được

$$(n - 2)f(1) + f(0) + f(-1) \geqslant f(x_1) + f(x_2) + \cdots + f(x_{n-2}) + f(x_{n-1}) + f(x_n),$$

hay

$$x_1^2 + x_2^2 + \cdots + x_n^2 \leqslant n - 1.$$

Bất đẳng thức được chứng minh. $$\square$$

**Bài toán 63 (Việt Nam TST, 2011).** *Cho số tự nhiên $$n \geqslant 3$$. Xét $$n$$ số thực $$x_1, x_2, \ldots, x_n$$ thỏa mãn đồng thời các điều kiện:*

*i) $$x_1 \geqslant x_2 \geqslant \cdots \geqslant x_n$$;*

*ii) $$x_1 + x_2 + \cdots + x_n = 0$$;*

*iii) $$x_1^2 + x_2^2 + \cdots + x_n^2 = n(n - 1)$$.*

*Tìm giá trị lớn nhất và giá trị nhỏ nhất của tổng $$S = x_1 + x_2$$.*

*Lời giải.* a) Tìm $$\max S$$: Từ giả thiết, ta có

$$x_1 + x_2 = -(x_3 + x_4 + \cdots + x_n).$$

Từ đó, sử dụng bất đẳng thức Cauchy-Schwarz, ta thu được

$$S^2 = (x_3 + x_4 + \cdots + x_n)^2 \leqslant (n - 2)(x_3^2 + x_4^2 + \cdots + x_n^2) = (n - 2)\left[n(n - 1) - (x_1^2 + x_2^2)\right] \leqslant (n - 2)\left[n(n - 1) - \frac{S^2}{2}\right].$$

Giải bất phương trình trên, ta được $$S \leqslant \sqrt{2(n - 1)(n - 2)}$$. Mặt khác, dễ thấy đẳng thức xảy ra khi:

$$x_1 = x_2 = \frac{\sqrt{2(n - 1)(n - 2)}}{2}, \quad x_3 = \cdots = x_n = -\frac{\sqrt{2(n - 1)(n - 2)}}{n - 2}.$$

Do đó, ta đi đến kết luận $$\max S = \sqrt{2(n - 1)(n - 2)}$$.

b) Tìm $$\min S$$: Ta xét hai trường hợp sau.

*Trường hợp $$n = 3$$:* Do $$x_1 \geqslant x_2 \geqslant x_3$$ nên ta có $$(x_3 - x_1)(x_3 - x_2) \geqslant 0$$, từ đó suy ra $$x_3^2 - (x_1 + x_2)x_3 + x_1 x_2 \geqslant 0$$. Mà $$x_3 = -(x_1 + x_2)$$ nên bất đẳng thức trên cho phép ta ước lượng:

$$x_1 x_2 \geqslant -2(x_1 + x_2)^2.$$

Sử dụng đánh giá này và giả thiết $$x_1^2 + x_2^2 + x_3^2 = 6$$, ta thu được

$$2(x_1 + x_2)^2 = (x_1 + x_2)^2 + (x_1 + x_2)^2 = (x_1 + x_2)^2 + x_3^2 = 2x_1 x_2 + 6 \geqslant -4(x_1 + x_2)^2 + 6.$$

Từ đó suy ra $$S = x_1 + x_2 \geqslant 1$$ (chú ý rằng $$S > 0$$). Mặt khác, dễ thấy dấu bằng có thể đạt được khi $$x_1 = 2$$ và $$x_2 = x_3 = -1$$ nên đáp số của bài toán trong trường hợp này là $$1$$.

*Trường hợp $$n \geqslant 4$$:* Dễ thấy với giả thiết của đề bài thì:

$$\left(x_2, x_2, \ldots, x_2, x_2 + x_3 + \cdots + x_n - (n - 2)x_2\right) \succ (x_2, x_3, \ldots, x_n).$$

Mặt khác, ta lại có chú ý rằng hàm số $$f(x) = x^2$$ liên tục và lồi trên $$\mathbb{R}$$. Do đó, theo bất đẳng thức Karamata thì:

$$x_2^2 + x_3^2 + \cdots + x_n^2 \leqslant (n - 2)x_2^2 + \left[x_2 + x_3 + \cdots + x_n - (n - 2)x_2\right]^2 = (n - 2)x_2^2 + \left[x_1 + (n - 2)x_2\right]^2.$$

Kết hợp với giả thiết iii), ta thu được

$$x_1^2 + (n - 2)x_2^2 + \left[x_1 + (n - 2)x_2\right]^2 \geqslant n(n - 1). \tag{6}$$

Bây giờ, ta sẽ chứng minh:

$$\frac{n(n - 1)}{4}(x_1 + x_2)^2 \geqslant x_1^2 + (n - 2)x_2^2 + \left[x_1 + (n - 2)x_2\right]^2. \tag{7}$$

Cố định $$x_1$$ và đặt $$g(x_2) = \text{VT} - \text{VP}$$. Ta thấy $$g(x_2)$$ là hàm bậc hai với hệ số cao nhất bằng $$\frac{n(n - 1)}{4} - (n - 2) - (n - 2)^2 = -\frac{(n - 1)(3n - 8)}{4} < 0$$ nên nó là hàm lõm. Ta lại có chú ý rằng:

$$x_1 + (n - 1)x_2 \geqslant x_1 + x_2 + \cdots + x_n = 0,$$

thế nên từ giả thiết ta suy ra $$-\frac{x_1}{n - 1} \leqslant x_2 \leqslant x_1$$. Vì $$g(x_2)$$ là hàm lõm nên giá trị nhỏ nhất của nó sẽ là giá trị nhỏ nhất của $$g\left(-\frac{x_1}{n - 1}\right)$$ và $$g(x_1)$$. Kiểm tra trực tiếp, ta có

$$g(x_1) = 0, \quad g\left(-\frac{x_1}{n - 1}\right) = \frac{n^2(n - 4)x_1^2}{4(n - 1)} \geqslant 0.$$

Do đó $$g(x_2) \geqslant 0$$, $$\forall x_2 \in \left[-\frac{x_1}{n - 1}, x_1\right]$$. Đánh giá $$(7)$$ được chứng minh.

Kết hợp hai bất đẳng thức $$(6)$$ và $$(7)$$, ta thu được ngay $$S \geqslant 2$$ (chú ý rằng $$S > 0$$). Mặt khác, dễ thấy dấu bằng có thể đạt được khi $$x_1 = x_2 = \cdots = x_{n-1} = 1$$ và $$x_n = 1 - n$$ nên ta suy ra kết quả của bài toán trong trường hợp này là $$2$$. $$\square$$

Sau đây là một số bài toán tự luyện:

**Bài toán 64.** *Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng*

$$\frac{a}{1 + bc} + \frac{b}{1 + ca} + \frac{c}{1 + ab} + abc \leqslant \frac{5}{2}.$$

**Bài toán 65.** *Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng*

$$\frac{a}{1 + b + c} + \frac{b}{1 + c + a} + \frac{c}{1 + a + b} + (1 - a)(1 - b)(1 - c) \leqslant 1.$$

**Bài toán 66.** *Cho $$a, b, c, d \in [1, 2]$$. Chứng minh rằng*

$$\frac{a + b}{c + d} + \frac{c + d}{a + b} - \frac{a + c}{b + d} \leqslant \frac{3}{2}.$$

**Bài toán 67.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 3$$. Chứng minh rằng*

$$2(a^2 + b^2 + c^2) + 3abc \geqslant 9.$$

**Bài toán 68.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$ và $$a + b + c = 1$$. Chứng minh rằng*

$$\left(bc + \frac{a}{b + c}\right)\left(ca + \frac{b}{c + a}\right)\left(ab + \frac{c}{a + b}\right) \leqslant \frac{1}{4}.$$

**Bài toán 69.** *Cho $$a, b, c, d$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c + d = 4$$. Chứng minh rằng*

$$\frac{1}{10 - ab} + \frac{1}{10 - ac} + \frac{1}{10 - ad} + \frac{1}{10 - bc} + \frac{1}{10 - bd} + \frac{1}{10 - cd} \leqslant \frac{2}{3}.$$

**Bài toán 70.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn không có hai số nào đồng thời bằng $$0$$. Tìm hằng số $$k$$ lớn nhất sao cho bất đẳng thức sau luôn đúng:*

$$\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} \geqslant \frac{3}{2} + \frac{k \cdot \max\left\{(a - b)^2, (b - c)^2, (c - a)^2\right\}}{ab + bc + ca}.$$

**Bài toán 71 (Kiểm tra đội tuyển KHTN, 2014).** *Chứng minh bất đẳng thức sau đúng với mọi $$a \geqslant b \geqslant c \geqslant d > 0$$:*

$$\left(1 + \frac{a}{b + c}\right)\left(1 + \frac{b}{c + d}\right)\left(1 + \frac{c}{d + a}\right)\left(1 + \frac{d}{a + b}\right) \geqslant \frac{81}{16}.$$

**Bài toán 72.** *Cho $$x_1, x_2, \ldots, x_n$$ là các số thực dương thỏa mãn điều kiện $$x_1 + x_2 + \cdots + x_n = 1$$. Chứng minh rằng*

$$\frac{1 + x_1}{1 - x_1} \cdot \frac{1 + x_2}{1 - x_2} \cdots \frac{1 + x_n}{1 - x_n} \geqslant \left(\frac{n + 1}{n - 1}\right)^n.$$

**Bài toán 73 (Trung Quốc, 2005).** *Cho $$a, b, c$$ là các số thực dương có tổng bằng $$1$$. Chứng minh rằng*

$$10(a^3 + b^3 + c^3) - 9(a^5 + b^5 + c^5) \geqslant 1.$$

**Bài toán 74.** *Cho $$x_1, x_2, \ldots, x_n$$ là các số thực không âm thỏa mãn điều kiện $$x_1 + x_2 + \cdots + x_n = n$$. Chứng minh rằng*

$$2(x_1^3 + x_2^3 + \cdots + x_n^3) + n^2 \leqslant (2n + 1)(x_1^2 + x_2^2 + \cdots + x_n^2).$$

**Bài toán 75 (Trung Quốc, 2013).** *Cho số tự nhiên $$n \geqslant 2$$. Xét hai bộ số thực không âm bất kỳ $$(a_1, a_2, \ldots, a_n)$$ và $$(b_1, b_2, \ldots, b_n)$$. Chứng minh rằng*

$$\frac{n^n}{(n - 1)^{n-1}}\sum_{i=1}^n a_i^2 + \left(\sum_{i=1}^n b_i\right)^2 \geqslant n^2\sqrt[n]{\prod_{i=1}^n (a_i^2 + b_i^2)}.$$

**Bài toán 76 (Mỹ, 1994).** *Cho $$a_1, a_2, \ldots, a_n$$ là các số thực dương thỏa mãn điều kiện $$a_1 + a_2 + \cdots + a_k \geqslant \sqrt{k}$$ với mọi $$k = 1, 2, \ldots, n$$. Chứng minh rằng*

$$a_1^2 + a_2^2 + \cdots + a_n^2 > \frac{1}{4}\left(1 + \frac{1}{2} + \cdots + \frac{1}{n}\right).$$

**Bài toán 77 (Trung Quốc, 1997).** *Cho $$x_1, x_2, \ldots, x_{1997} \in \left[-\frac{1}{\sqrt{3}}, \sqrt{3}\right]$$ thỏa mãn điều kiện $$x_1 + x_2 + \cdots + x_{1997} = -318\sqrt{3}$$. Tìm giá trị lớn nhất của tổng $$S = x_1^{12} + x_2^{12} + \cdots + x_{1997}^{12}$$.*

**Bài toán 78.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$\sqrt{\frac{1 - a}{1 + a}} + \sqrt{\frac{1 - b}{1 + b}} + \sqrt{\frac{1 - c}{1 + c}} \leqslant 1 + \frac{2}{\sqrt{3}}.$$

## 3. Xuất xứ của bài toán

Qua tìm hiểu và nghiên cứu tài liệu, chúng tôi suy đoán rằng bài toán này có xuất xứ từ bài toán sau đây:

**Bài toán 79.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$\sqrt{a + (b - c)^2} + \sqrt{b + (c - a)^2} + \sqrt{c + (a - b)^2} \geqslant \sqrt{3}. \tag{8}$$

Tất nhiên, đây chỉ là những suy đoán có tính chủ quan, nhưng nếu suy xét kỹ, các bạn sẽ thấy bài VMO 2015 chính là một mấu chốt quan trọng trong chứng minh bất đẳng thức $$(8)$$. Thật vậy, bình phương hai vế của $$(8)$$, ta thấy nó tương đương với

$$2\sum \sqrt{\left[a + (b - c)^2\right]\left[b + (a - c)^2\right]} + \sum (a - b)^2 \geqslant 2.$$

Đến đây, sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\begin{aligned}
\sum \sqrt{\left[a + (b - c)^2\right]\left[b + (a - c)^2\right]} &\geqslant \sum \left[\sqrt{ab} + (a - c)(b - c)\right] \\
&= \sum \sqrt{ab} + \sum (a - c)(b - c) \\
&= \sum \sqrt{ab} + \frac{1}{2}\sum (a - b)^2.
\end{aligned}$$

Do đó, để chứng minh $$(8)$$, ta chỉ cần chứng minh được

$$\sum \sqrt{ab} + \sum (a - b)^2 \geqslant 1,$$

hay

$$\left(\sum a\right)\left(\sum \sqrt{ab}\right) + \sum (a - b)^2 \geqslant \left(\sum a\right)^2.$$

Đây chính là bất đẳng thức vế phải trong bài số 2 của đề VMO năm nay. Còn vế trái có lẽ tác giả đã đặt thêm ra với mục đích "gỡ điểm" cho các thí sinh tham dự kỳ thi.

Nói riêng về bất đẳng thức $$(8)$$, nó cũng có một xuất xứ rất thú vị… từ hình học. Chính xác hơn là từ sự tương tự hóa một bất đẳng thức về đường trung tuyến của tam giác. Ta biết rằng, trong một tam giác với độ dài ba cạnh là $$a, b, c$$ thì:

$$m_a + m_b + m_c \leqslant 2p.$$

Xét các tam giác có nửa chu vi $$p = 1$$. Đặt $$a = y + z$$, $$b = z + x$$ và $$c = x + y$$ với $$x, y, z > 0$$. Khi đó, ta có $$x + y + z = 1$$ và:

$$m_a^2 = \frac{2b^2 + 2c^2 - a^2}{4} = \frac{2(z + x)^2 + 2(x + y)^2 - (y + z)^2}{4} = x(x + y + z) + \frac{(y - z)^2}{4} = x + \frac{(y - z)^2}{4}.$$

Từ phép biến đổi này, ta thu được bất đẳng thức

$$\sqrt{x + \frac{(y - z)^2}{4}} + \sqrt{y + \frac{(z - x)^2}{4}} + \sqrt{z + \frac{(x - y)^2}{4}} \leqslant 2.$$

Có thể thấy bất đẳng thức $$(8)$$ chính là một sự tương tự hóa bằng cách thay đổi hệ số của các bình phương dưới dấu căn. Với cách làm này và một số thủ thuật thay đổi cấu trúc biểu thức, ta cũng có thể tạo ra được nhiều bất đẳng thức "anh em" khác của $$(8)$$ như sau (bạn đọc có thể thử sức):

**Bài toán 80.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$\sum \sqrt{a + \frac{(b - c)^2}{4}} \leqslant \sqrt{3 + \frac{1}{2}\sum (a - b)^2}.$$

**Bài toán 81.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$\sum \sqrt{a + \frac{(b - c)^2}{4}} \leqslant \sqrt{3} + \left(1 - \frac{\sqrt{3}}{2}\right)\sum \lvert a - b\rvert.$$

**Bài toán 82 (Crux Mathematicorum).** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng*

$$\frac{1}{\sqrt{a + \frac{(b - c)^2}{4}}} + \frac{1}{\sqrt{b + \frac{(c - a)^2}{4}}} + \frac{1}{\sqrt{c + \frac{(a - b)^2}{4}}} \geqslant 5.$$

**Bài toán 83.** *Cho $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a + b + c = 1$$. Chứng minh rằng với mọi $$0 \leqslant k \leqslant 1 - \frac{\sqrt{3}}{2}$$, ta có*

$$\sqrt{a + k(b - c)^2} + \sqrt{b + k(c - a)^2} + \sqrt{c + k(a - b)^2} \leqslant \sqrt{3}.$$

## 4. Bài toán tổng quát

Như đã đề cập, ở phần cuối này, chúng tôi xin được đề xuất một tổng quát cho bất đẳng thức vế phải trong đề VMO năm nay như sau (trường hợp bài VMO chính là ứng với $$n = 3$$):

**Bài toán 84 (Tổng quát VMO 2015).** *Cho số tự nhiên $$n \geqslant 2$$. Xét $$n$$ số thực không âm $$x_1, x_2, \ldots, x_n$$. Chứng minh rằng*

$$\frac{2}{n - 1}\left(\sum_{i=1}^n x_i\right)\left(\sum_{1 \leqslant i < j \leqslant n} \sqrt{x_i x_j}\right) + (n - 2)\sum_{i=1}^n x_i^2 \geqslant 4\sum_{1 \leqslant i < j \leqslant n} x_i x_j.$$

*Lời giải.* Đặt $$a_i = \sqrt{x_i}$$, $$\forall i = 1, 2, \ldots, n$$. Khi đó, bất đẳng thức cần chứng minh tương đương với

$$\frac{2}{n - 1}\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{1 \leqslant i < j \leqslant n} a_i a_j\right) + (n - 2)\sum_{i=1}^n a_i^4 \geqslant 4\sum_{1 \leqslant i < j \leqslant n} a_i^2 a_j^2,$$

hay

$$\frac{2}{n - 1}\left(\sum_{i=1}^n a_i^2\right)\left(\sum_{1 \leqslant i < j \leqslant n} a_i a_j\right) + n\sum_{i=1}^n a_i^4 \geqslant 2\left(\sum_{i=1}^n a_i^2\right)^2. \tag{1}$$

Nếu tất cả các số $$a_i$$ đều bằng $$0$$ thì bất đẳng thức trên hiển nhiên đúng. Do đó ta chỉ cần xét trường hợp $$a_1 + \cdots + a_n > 0$$. Lúc này, với chú ý ở tính thuần nhất của bất đẳng thức, ta có thể chuẩn hóa cho $$a_1 + a_2 + \cdots + a_n = n$$.

Với điều kiện này, ta dễ dàng đánh giá được

$$n \leqslant a_1^2 + a_2^2 + \cdots + a_n^2 \leqslant n^2.$$

Do vậy, ta có thể đặt $$a_1^2 + a_2^2 + \cdots + a_n^2 = n + n(n - 1)t^2$$ với $$0 \leqslant t \leqslant 1$$. Vì $$2\sum_{1 \leqslant i < j \leqslant n} a_i a_j = \left(\sum_{i=1}^n a_i\right)^2 - \sum_{i=1}^n a_i^2 = n(n - 1)(1 - t^2)$$ nên bất đẳng thức $$(1)$$ có thể được viết lại dưới dạng:

$$n^2\left[1 + (n - 1)t^2\right](1 - t^2) + n\sum_{i=1}^n a_i^4 \geqslant 2n^2\left[1 + (n - 1)t^2\right]^2,$$

hay

$$a_1^4 + a_2^4 + \cdots + a_n^4 \geqslant n\left[1 + (n - 1)t^2\right]\left[1 + (2n - 1)t^2\right].$$

Bây giờ, ta chứng minh các bổ đề sau:

**Bổ đề 1.** *Giả sử $$a_1, a_2, \ldots, a_n$$ là các số thực thỏa mãn đồng thời các điều kiện $$a_1 + a_2 + \cdots + a_n = n$$ và $$a_1^2 + a_2^2 + \cdots + a_n^2 = n + n(n - 1)t^2$$ ($$t \geqslant 0$$). Khi đó, với mọi $$i = 1, 2, \ldots, n$$, ta có*

$$1 - (n - 1)t \leqslant a_i \leqslant 1 + (n - 1)t.$$

*Chứng minh.* Do các biến có vai trò như nhau nên ta chỉ cần chứng minh bất đẳng thức đúng với $$i = 1$$ là đủ. Sử dụng bất đẳng thức Cauchy-Schwarz, ta có

$$n + n(n - 1)t^2 \geqslant a_1^2 + \frac{(a_2 + \cdots + a_n)^2}{n - 1} = a_1^2 + \frac{(n - a_1)^2}{n - 1}.$$

Giải bất phương trình với ẩn $$a_1$$, ta thu được ngay kết quả. $$\blacksquare$$

**Bổ đề 2.** *Giả sử $$a_1, a_2, \ldots, a_n$$ là các số thực thỏa mãn các điều kiện của bổ đề 1. Khi đó, ta có bất đẳng thức sau:*

$$a_1^3 + a_2^3 + \cdots + a_n^3 \geqslant (n - 1)(1 + t)^3 + \left[1 - (n - 1)t\right]^3.$$

*Chứng minh.* Dễ thấy với $$t = 0$$ thì $$a_1 = a_2 = \cdots = a_n = 1$$ và bất đẳng thức hiển nhiên đúng nên trong chứng minh dưới đây (và cho cả bổ đề sau), ta chỉ xét trường hợp $$t > 0$$. Ta có

$$\begin{aligned}
\sum_{i=1}^n a_i^3 &= \sum_{i=1}^n a_i^2\left[a_i + (n - 1)t - 1\right] + \left[1 - (n - 1)t\right]\sum_{i=1}^n a_i^2 \\
&= \sum_{i=1}^n a_i^2\left[a_i + (n - 1)t - 1\right] + n\left[1 - (n - 1)t\right]\left[1 + (n - 1)t^2\right].
\end{aligned}$$

Theo bổ đề 1, dễ thấy $$a_i + (n - 1)t - 1 \geqslant 0$$. Do vậy, ta có đủ điều kiện để sử dụng bất đẳng thức Cauchy-Schwarz như sau:

$$\left\{\sum_{i=1}^n a_i^2\left[a_i + (n - 1)t - 1\right]\right\}\left\{\sum_{i=1}^n \left[a_i + (n - 1)t - 1\right]\right\} \geqslant \left\{\sum_{i=1}^n a_i\left[a_i + (n - 1)t - 1\right]\right\}^2.$$

Do $$\sum_{i=1}^n \left[a_i + (n - 1)t - 1\right] = n(n - 1)t$$ và:

$$\begin{aligned}
\sum_{i=1}^n a_i\left[a_i + (n - 1)t - 1\right] &= \sum_{i=1}^n a_i^2 + \left[(n - 1)t - 1\right]\sum_{i=1}^n a_i \\
&= n + n(n - 1)t^2 + n\left[(n - 1)t - 1\right] \\
&= n(n - 1)t(1 + t)
\end{aligned}$$

nên từ đánh giá trên, ta suy ra

$$\sum_{i=1}^n a_i^2\left[a_i + (n - 1)t - 1\right] \geqslant n(n - 1)t(1 + t)^2.$$

Và như thế, ta có

$$\sum_{i=1}^n a_i^3 \geqslant n(n - 1)t(1 + t)^2 + n\left[1 - (n - 1)t\right]\left[1 + (n - 1)t^2\right] = (n - 1)(1 + t)^3 + \left[1 - (n - 1)t\right]^3. \quad \blacksquare$$

**Bổ đề 3.** *Giả sử $$a_1, a_2, \ldots, a_n$$ là các số thực không âm thỏa mãn các điều kiện của bổ đề 1. Khi đó, nếu $$0 \leqslant t \leqslant \frac{1}{n - 1}$$ thì ta có*

$$a_1^4 + a_2^4 + \cdots + a_n^4 \geqslant (n - 1)(1 + t)^4 + \left[1 - (n - 1)t\right]^4.$$

*Chứng minh.* Ta có biến đổi sau:

$$\sum_{i=1}^n a_i^4 = \sum_{i=1}^n a_i^3\left[a_i + (n - 1)t - 1\right] + \left[1 - (n - 1)t\right]\sum_{i=1}^n a_i^3. \tag{2}$$

Sử dụng bất đẳng thức Holder, ta có

$$\left\{\sum_{i=1}^n a_i^3\left[a_i + (n - 1)t - 1\right]\right\}\left\{\sum_{i=1}^n \left[a_i + (n - 1)t - 1\right]\right\}^2 \geqslant \left\{\sum_{i=1}^n a_i\left[a_i + (n - 1)t - 1\right]\right\}^3.$$

Từ đó, sử dụng các kết quả biến đổi của bổ đề 2, ta suy ra:

$$\sum_{i=1}^n a_i^3\left[a_i + (n - 1)t - 1\right] \geqslant n(n - 1)t(1 + t)^3.$$

Sử dụng kết quả này kết hợp với bổ đề 2 vào biến đổi $$(2)$$, ta thu được ngay kết quả cần chứng minh. $$\blacksquare$$

Trở lại bài toán đã cho, có thể thấy rằng: Nếu $$0 \leqslant t \leqslant \frac{1}{n - 1}$$ thì bằng cách sử dụng bổ đề 3, ta chỉ cần chứng minh

$$(n - 1)(1 + t)^4 + \left[1 - (n - 1)t\right]^4 \geqslant n\left[1 + (n - 1)t^2\right]\left[1 + (2n - 1)t^2\right].$$

Bất đẳng thức này tương đương với

$$nt^2\left[1 - (n - 1)t\right]\left[3n - 4 - (n - 1)(n - 4)t\right] \geqslant 0,$$

hiển nhiên đúng do $$0 \leqslant t \leqslant \frac{1}{n - 1}$$.

Với $$\frac{1}{n - 1} < t \leqslant 1$$: Sử dụng bất đẳng thức Holder, ta có

$$\left(\sum_{i=1}^n a_i^4\right)\left(\sum_{i=1}^n a_i\right)^2 \geqslant \left(\sum_{i=1}^n a_i^2\right)^3,$$

từ đó ta suy ra

$$a_1^4 + a_2^4 + \cdots + a_n^4 \geqslant n\left[1 + (n - 1)t^2\right]^3.$$

Và như thế, ta chỉ cần chứng minh được

$$n\left[1 + (n - 1)t^2\right]^3 \geqslant n\left[1 + (n - 1)t^2\right]\left[1 + (2n - 1)t^2\right].$$

Bất đẳng thức này tương đương với

$$t^2\left[(n - 1)t - 1\right]\left[(n - 1)t + 1\right] \geqslant 0,$$

hiển nhiên đúng do $$t \geqslant \frac{1}{n - 1}$$. $$\square$$

**Nhận xét.** Có thể thấy bài toán tổng quát là một bất đẳng thức khá chặt với dấu bằng xảy ra tại hai trường hợp $$a_1 = \cdots = a_n$$ và $$a_1 = \cdots = a_{n-1}$$, $$a_n = 0$$ (và các hoán vị). Ngoài ra, các công cụ xử lý cho bất đẳng thức nhiều biến vẫn còn nhiều hạn chế. Chính điều này đã tạo nên độ khó của bài toán.

Ngoài lời giải trên, chúng ta cũng có thể sử dụng hàm lồi và một bổ đề dồn biến phụ để chứng minh. Lời giải theo cách này sẽ gọn gàng hơn. Tuy nhiên, ở đây chúng tôi chọn cách dài hơn để trình bày cũng có nguyên nhân của nó.

Bổ đề 1 trong lời giải cho phép ta chặn miền biến theo tham số với những đánh giá rất chặt, từ đó nếu ta biết cách sử dụng hợp lý sẽ thu được nhiều kết quả thú vị. Chẳng hạn, trong các bổ đề 2 và 3, chúng tôi đã sử dụng kỹ thuật thêm – bớt của bất đẳng thức Cauchy-Schwarz kết hợp với bổ đề 1 để làm tăng tính hiệu quả của các đánh giá.

Bạn đọc nào quan tâm có thể tìm đọc bài viết "Nhỏ mà không nhỏ" của chúng tôi trong *Chuyên đề Toán học số 9* của trường PTNK (Tp. Hồ Chí Minh), phát hành tháng 10 năm 2010.
