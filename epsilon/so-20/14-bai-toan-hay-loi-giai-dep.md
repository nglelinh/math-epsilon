---
layout: epsilon_article
issue_slug: "so-20"
slug: "bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay - Lời giải đẹp"
author: "Ban Biên tập"
pages: "130–136"
year: 2021
lang: vi
permalink: /epsilon/so-20/bai-toan-hay-loi-giai-dep/
---

## Giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập *"Bài toán hay - Lời giải đẹp - Đam mê toán học"*. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng ta sẽ cùng với hai tác giả Trần Nam Dũng và Võ Quốc Bá Cẩn trao đổi về một bài toán của Vasile Cirtoaje đăng trên tạp chí Gazeta Matematica từ những năm 80 của thế kỷ trước cùng với 7 lời giải khác nhau của nó.

---

Trong Short list của IMO 1995 có bài toán sau do Titu Andreescu đề nghị:

**Bài toán 1.** Cho $$a, b, c$$ là các số thực dương. Tìm tất cả các số thực dương $$x, y, z$$ thỏa mãn đồng thời điều kiện

$$x + y + z = a + b + c, \quad 4xyz = a^2 x + b^2 y + c^2 z + abc.$$

Thực ra, tác giả gốc của bài toán này là Vasile Cirtoaje, một chuyên gia về bất đẳng thức, đã đăng trong Gazeta Matematica vào những năm 1980 dưới phát biểu sau:

**Bài toán 2.** Cho $$a, b, c, x, y, z$$ là các số thực dương thỏa mãn điều kiện $$x + y + z = a + b + c$$. Chứng minh rằng

$$a^2 x + b^2 y + c^2 z + abc \geqslant 4xyz.$$

Trong bài viết *"Giải tích và các bài toán cực trị"*, tôi đã phát biểu lại bài toán này dưới dạng bài toán cực trị như sau:

**Bài toán 3.** Cho $$a, b, c$$ là các số thực dương. Các số thực dương $$x, y, z$$ thay đổi nhưng luôn thỏa mãn điều kiện $$x + y + z = a + b + c$$. Tìm giá trị lớn nhất của biểu thức

$$P = 4xyz - (a^2 x + b^2 y + c^2 z).$$

Ba bài toán này có mối liên quan trực tiếp với nhau và biết lời giải của bài toán này gần như hiển nhiên sẽ giải được bài toán kia.

Chúng ta sẽ khởi đầu từ lời giải của Bài toán 1.

---

**Lời giải 1.** Chia hai vế của phương trình thứ hai cho $$xyz > 0$$, ta được

$$4 = \frac{a^2}{yz} + \frac{b^2}{zx} + \frac{c^2}{xy} + \frac{abc}{xyz}.$$

Đặt $$X = \frac{a}{\sqrt{yz}}$$, $$Y = \frac{b}{\sqrt{zx}}$$, $$Z = \frac{c}{\sqrt{xy}}$$ thì đẳng thức này trở thành

$$4 = X^2 + Y^2 + Z^2 + XYZ. \qquad (1)$$

Dễ thấy $$X, Y, Z$$ dương. Do đó $$X^2 < 4$$, suy ra $$X < 2$$, tương tự $$Y < 2$$. Nếu coi $$(1)$$ như phương trình bậc hai theo $$Z$$ thì (ta loại nghiệm còn lại vì nghiệm đó âm)

$$Z = \frac{-XY + \sqrt{X^2 Y^2 + 16 - 4X^2 - 4Y^2}}{2}.$$

Nhận thấy biểu thức dưới căn có thể viết lại thành $$(4 - X^2)(4 - Y^2)$$. Biểu thức này gợi ý đến phép đặt $$X = 2\sin u$$, $$Y = 2\sin v$$ với $$u, v$$ là các góc nhọn (điều này hợp lệ do $$0 < X, Y < 2$$). Lúc đó thì

$$Z = \frac{-4\sin u \sin v + 4\cos u \cos v}{2} = 2(\cos u \cos v - \sin u \sin v).$$

Như vậy

$$a = \sqrt{yz} \sin u, \quad b = \sqrt{zx} \sin v, \quad c = \sqrt{xy}(\cos u \cos v - \sin u \sin v).$$

Từ nãy giờ ta chưa dùng đến phương trình thứ nhất. Bây giờ thay các biểu thức trên vào phương trình thứ nhất ta được

$$x + y + z = \sqrt{yz} \sin u + \sqrt{zx} \sin v + \sqrt{xy}(\cos u \cos v - \sin u \sin v) \qquad (2)$$

Bây giờ viết

$$x = (\sqrt{x} \sin u)^2 + (\sqrt{x} \cos u)^2, \quad y = (\sqrt{y} \sin v)^2 + (\sqrt{y} \cos v)^2, \quad z = (\sqrt{z})^2,$$

ta có thể viết lại $$(2)$$ dưới dạng

$$(\sqrt{x}\cos u - \sqrt{y}\cos v)^2 + (\sqrt{x}\sin u + \sqrt{y}\sin v - \sqrt{z})^2 = 0.$$

Vì bình phương của một số thực luôn không âm nên một số hạng ở vế trái phải bằng $$0$$. Do đó

$$\sqrt{z} = \sqrt{x}\sin v + \sqrt{y}\sin u = \frac{a}{2\sqrt{z}} + \frac{b}{2\sqrt{z}}.$$

Suy ra $$z = \frac{a + b}{2}$$. $$\square$$

Nhưng bài toán là đối xứng do đó ta cũng phải có $$x = \frac{b + c}{2}$$, $$y = \frac{c + a}{2}$$. Dễ dàng kiểm tra lại các nghiệm này thỏa mãn hệ phương trình.

Lời giải này được chúng tôi tham khảo từ website của John Scholes (www.kalva.demon.uk) và cũng có lẽ là lời giải chính thức của BGK trong Shortlist.

Lời giải này là anh em sinh đôi của lời giải sau đây cho Bài toán 2, được cung cấp bởi Võ Quốc Bá Cẩn.

---

**Lời giải 2.** Trước hết ta chứng minh bổ đề sau:

**Bổ đề 1.** *Nếu $$a^2 x + b^2 y + c^2 z + abc = 4xyz$$ thì $$x + y + z \geqslant a + b + c$$.*

Chia hai vế cho $$4xyz$$ thì được

$$\left(\frac{a}{2\sqrt{yz}}\right)^2 + \left(\frac{b}{2\sqrt{zx}}\right)^2 + \left(\frac{c}{2\sqrt{xy}}\right)^2 + 2 \cdot \frac{a}{\sqrt{yz}} \cdot \frac{b}{\sqrt{zx}} \cdot \frac{c}{\sqrt{xy}} = 1.$$

Do tất cả các số hạng đều dương nên các số hạng ở vế trái thuộc $$(0, 1)$$. Chọn các góc nhọn $$A, B$$ sao cho $$\frac{a}{2\sqrt{yz}} = \cos A$$, $$\frac{b}{2\sqrt{zx}} = \cos B$$ và đặt $$Z = \frac{c}{2\sqrt{xy}}$$, thì

$$Z^2 + 2\cos A \cdot \cos B \cdot Z + \cos^2 A + \cos^2 B - 1 = 0.$$

Giải phương trình này theo $$Z$$, ta tìm được

$$Z = \sin A \sin B - \cos A \cos B = \cos(180^\circ - A - B).$$

Vậy

$$\frac{a}{2\sqrt{yz}} = \cos A, \quad \frac{b}{2\sqrt{zx}} = \cos B, \quad \frac{c}{2\sqrt{xy}} = \cos C,$$

với $$A, B, C$$ là các góc nhọn có tổng bằng $$180^\circ$$.

Bất đẳng thức cần chứng minh bây giờ tương đương với

$$x + y + z \geqslant 2\sqrt{yz}\cos A + 2\sqrt{zx}\cos B + 2\sqrt{xy}\cos C.$$

với $$x, y, z$$ là các số thực dương và $$A, B, C$$ là các góc của một tam giác nhọn.

Đặt $$x = a_1^2$$, $$y = b_1^2$$, $$z = c_1^2$$ thì điều cần chứng minh trở thành

$$a_1^2 + b_1^2 + c_1^2 \geqslant 2b_1 c_1 \cos A + 2c_1 a_1 \cos B + 2a_1 b_1 \cos C.$$

Hay viết dưới dạng bất đẳng thức tam thức bậc hai theo $$a_1$$

$$a_1^2 - 2(c_1 \cos B + b_1 \cos C)a_1 + b_1^2 + c_1^2 - 2b_1 c_1 \cos A \geqslant 0.$$

Tam thức bậc hai ở vế trái có định thức $$\Delta'$$

$$\begin{aligned}
\Delta' &= (c_1 \cos B + b_1 \cos C)^2 - (b_1^2 + c_1^2 - 2b_1 c_1 \cos A) \\
&= -c_1^2 \sin^2 B - b_1^2 \sin^2 C + 2b_1 c_1 \sin B \sin C \\
&= -(c_1 \sin B - b_1 \sin C)^2 \leqslant 0.
\end{aligned}$$

Do đó bất đẳng thức đúng. Dấu bằng xảy ra khi và chỉ khi $$c_1 \sin B = b_1 \sin C$$ và $$a_1 = c_1 \cos B + b_1 \cos C$$. Lúc này

$$a_1 = c_1 \cdot \frac{b}{2c_1 a_1} + b_1 \cdot \frac{c}{2a_1 b_1} = \frac{b + c}{2a_1}.$$

Suy ra $$x = a_1^2 = \frac{b + c}{2}$$. Tương tự $$y = \frac{c + a}{2}$$, $$z = \frac{a + b}{2}$$.

Quay trở lại bài toán, giả sử ngược lại rằng $$a^2 x + b^2 y + c^2 z + abc < 4xyz$$. Bằng cách tăng $$c$$ lên thành $$c'$$, ta sẽ đạt được tình huống $$a^2 x + b^2 y + {c'}^2 z + abc' = 4xyz$$. Áp dụng bổ đề ta có

$$x + y + z \geqslant a + b + c' > a + b + c.$$

Mâu thuẫn. $$\square$$

Phép thế lượng giác như trong các lời giải trên rất lợi hại và nó có thể áp dụng trong tất cả các bài toán có xuất hiện điều kiện $$a^2 + b^2 + c^2 + abc = 4$$. Chẳng hạn như trong các bài toán sau:

**Bài toán 4 (USAMO 2000).** Giả sử $$a, b, c$$ là các số thực không âm thỏa mãn điều kiện $$a^2 + b^2 + c^2 + abc = 4$$. Chứng minh rằng

$$0 \leqslant ab + bc + ca - abc \leqslant 2.$$

**Bài toán 5.** Giả sử $$a, b, c$$ là các số thực không âm thỏa mãn $$a^2 + b^2 + c^2 + abc = 4$$. Chứng minh rằng $$a + b + c \leqslant 3$$.

Bài toán đại số, dĩ nhiên là sẽ có cách giải thuần túy đại số. Các Bài toán 1, 2, 3, 4, 5 sẽ có những lời giải đại số rất tự nhiên mà chúng ta sẽ tiếp tục trao đổi sau đây. Chúng ta sẽ tập trung vào lời giải Bài toán 2, còn các bài 4, 5 dành làm bài tập cho bạn nào muốn thử sức.

Lời giải sau đây là của Võ Quốc Bá Cẩn trong cuốn sách viết chung với ông Vasile Cirtoaje. Trong lời giải này, Cẩn đã dùng bất đẳng thức Cauchy Schwarz để dồn biến.

---

**Lời giải 3.** Vì $$(y + z - a) + (z + x - b) + (x + y - c) = x + y + z > 0$$ nên trong các số $$y + z - a$$, $$z + x - b$$, $$x + y - c$$ có ít nhất một số dương. Không mất tính tổng quát giả sử $$y + z - a > 0$$. Mặt khác, nếu $$a^2 \geqslant 4xy$$ thì bất đẳng thức cần chứng minh là hiển nhiên nên ta giả sử $$a^2 < 4xy$$. Ta biến đổi bất đẳng thức đã cho về dạng

$$2a^2 x + 2b^2 y + 2c^2 z + a\left[(b + c)^2 - b^2 - c^2\right] \geqslant 8xyz,$$

hay

$$2a^2 x + b^2(2y - a) + c^2(2z - a) + a(b + c)^2 \geqslant 8xyz.$$

Chú ý rằng với các số thực $$p, q, u, v$$ với $$p + q > 0$$, ta có

$$pu^2 + qv^2 - \frac{pq(u + v)^2}{p + q} = \frac{(pu - qv)^2}{p + q} \geqslant 0.$$

Nên ta có bất đẳng thức

$$pu^2 + qv^2 \geqslant \frac{pq(u + v)^2}{p + q}.$$

Do đó, do $$2y - a + 2z - a = 2(y + z - a) > 0$$, nên

$$b^2(2y - a) + c^2(2z - a) \geqslant \frac{(2y - a)(2z - a)(b + c)^2}{2(y + z - a)}.$$

Như vậy, ta chỉ cần chứng minh

$$2a^2 x + \frac{(2y - a)(2z - a)(b + c)^2}{2(y + z - a)} + a(b + c)^2 \geqslant 8xyz.$$

Điều này tương đương với

$$(b + c)^2 \left[\frac{(2y - a)(2z - a)}{2(y + z - a)} + a\right] \geqslant 2x(4yz - a^2),$$

hay

$$\frac{(b + c)^2 (4xy - a^2)}{2(y + z - a)} \geqslant 2x(4xy - a^2).$$

Do $$4xy - a^2 > 0$$ nên ta có thể rút gọn thành

$$\frac{(b + c)^2}{2(y + z - a)} \geqslant 2a,$$

hay

$$(b + c)^2 \geqslant 4x(y + z - a).$$

Bất đẳng thức cuối cùng này đúng vì theo bất đẳng thức AM-GM

$$(b + c)^2 = (a + b + c - a)^2 = (x + y + z - a)^2 \geqslant 4x(y + z - a).$$

Chứng minh hoàn tất. $$\square$$

Trong đáp án gốc của Vasile Cirtoaje còn đưa ra 3 cách giải khác nữa, nhưng những cách giải này dường như đều thiếu tự nhiên.

---

**Lời giải 4.** Đặt $$p = x - \frac{b + c}{2}$$, $$q = y - \frac{c + a}{2}$$, $$r = z - \frac{a + b}{2}$$ thì $$p + q + r = 0$$. Trong các số $$p, q, r$$ chắc chắn phải có hai số cùng dấu. Chẳng hạn đó là $$p, q$$.

Ta có

$$x = p + \frac{b + c}{2}, \quad y = q + \frac{c + a}{2}, \quad z = r + \frac{a + b}{2} = -p - q + \frac{a + b}{2}.$$

Thay vào bất đẳng thức ta được

$$\begin{aligned}
&a^2 x + b^2 y + c^2 z + abc - 4xyz \\
&= a^2\left(p + \frac{b + c}{2}\right) + b^2\left(q + \frac{c + a}{2}\right) + c^2\left(-p - q + \frac{a + b}{2}\right) + abc \\
&\qquad - 4\left(p + \frac{b + c}{2}\right)\left(q + \frac{c + a}{2}\right)\left(-p - q + \frac{a + b}{2}\right) \\
&= 4pq(p + q) + 2p^2(c + a) + 2q^2(b + c) + 4pqc \\
&= 4p^2\left(q + \frac{c + a}{2}\right) + 4q^2\left(p + \frac{b + c}{2}\right) + 4pqc \\
&= 4(p^2 b + q^2 a + pqc) \geqslant 0.
\end{aligned}$$

Dấu bằng xảy ra khi và chỉ khi $$p = q = 0$$, tức là khi $$x = \frac{b + c}{2}$$, $$y = \frac{c + a}{2}$$, $$z = \frac{a + b}{2}$$. $$\square$$

---

**Lời giải 5.** Nếu $$a^2 \geqslant 4yz$$ thì bất đẳng thức cần chứng minh hiển nhiên đúng.

Nếu $$a^2 < 4yz$$, đặt $$u = x + y + z = a + b + c$$. Thay $$c = u - a - b$$ và $$x = u - y - z$$ bất đẳng thức trở thành

$$a^2(u - y - z) + b^2 y + (u - a - b)^2 z + ab(u - a - b) - 4(u - y - z)yz \geqslant 0,$$

hay

$$z u^2 + \left[a^2 - 2(a + b)z + ab - 4yz\right]u + (a + b)^2 z - a^2(y + z) + b^2 y - ab(a + b) + 4yz(y + z) \geqslant 0.$$

Xem vế trái như tam thức bậc hai theo $$u$$, thì tam thức này có

$$\begin{aligned}
\Delta &= \left(a^2 - 2(a + b)z + ab - 4yz\right)^2 - 4z\left[(a + b)^2 z - a^2(y + z) + b^2 y - ab(a + b) + 4yz(y + z)\right] \\
&= (a + b - 2z)^2 (a^2 - 4yz) \leqslant 0.
\end{aligned}$$

Chứng minh hoàn tất. $$\square$$

---

**Lời giải 6.** Bất đẳng thức đã cho là hệ quả hiển nhiên của hằng đẳng thức sau

$$2(bcu + cav + abw)(a^2 x + b^2 y + c^2 z + abc - 4xyz) = au(v - w)^2 + bv(w - u)^2 + cw(u - v)^2 + 2uvw(x + y + z - a - b - c)$$

trong đó $$u = 2ax + bc$$, $$v = 2by + ac$$ và $$w = 2cz + ab$$. $$\square$$

---

Nói thêm về ba lời giải này. Lời giải 4, như đã nói ở trên là dựa vào điểm rơi $$x = \frac{b + c}{2}$$, $$y = \frac{c + a}{2}$$, $$z = \frac{a + b}{2}$$ rồi "dựng" lại lời giải. Lời giải 5 có vẻ là tự nhiên nhất nhưng thực ra liên quan đến các tính toán rất cồng kềnh. Tính và rút gọn được cái $$\Delta$$ đó quả là kỳ công và không phải ai cũng dũng cảm làm, nhất là trong điều kiện phòng thi không có sự trợ giúp của máy tính (ở đây muốn nói đến các phần mềm tính symbolic như Maple, Mathematica chứ không phải là Casio). Riêng cách giải cuối là quá ảo, chỉ phù hợp để giải trí cho vui chứ làm sao có thể tìm ra được hằng đẳng thức kiểu như vậy?

Cuối cùng, chúng ta thảo luận một chút về Bài toán 3. Đương nhiên là tất cả các cách giải của Bài toán 2 đều có thể áp dụng để giải Bài toán 3. Nhưng ta muốn tìm một cách giải độc lập khi chưa biết giá trị lớn nhất là $$abc$$, cũng chưa biết "điểm rơi" là $$\frac{b + c}{2}, \frac{c + a}{2}, \frac{a + b}{2}$$. Ta sẽ sử dụng phương pháp nhân tử Lagrange để tìm cực trị của hàm nhiều biến có điều kiện.

---

**Lời giải 7.** Xét hàm Lagrange

$$L(x, y, z, \lambda) = 4xyz - (a^2 x + b^2 y + c^2 z) + \lambda(a + b + c - x - y - z).$$

Hệ phương trình tìm điểm dừng có dạng

$$\begin{cases}
\dfrac{dL}{dx} = 0 \\
\dfrac{dL}{dy} = 0 \\
\dfrac{dL}{dz} = 0 \\
\dfrac{dL}{d\lambda} = 0
\end{cases} \Leftrightarrow \begin{cases}
4yz - a^2 - \lambda = 0 \\
4zx - b^2 - \lambda = 0 \\
4xy - c^2 - \lambda = 0 \\
x + y + z - a - b - c = 0
\end{cases}$$

Từ ba phương trình đầu ta tìm được

$$2(xy + yz + zx) = \frac{a^2 + b^2 + c^2 + 3\lambda}{2},$$

và

$$x^2 = \frac{(b^2 + \lambda)(c^2 + \lambda)}{4(a^2 + \lambda)}, \quad y^2 = \frac{(c^2 + \lambda)(a^2 + \lambda)}{4(b^2 + \lambda)}, \quad z^2 = \frac{(a^2 + \lambda)(b^2 + \lambda)}{4(c^2 + \lambda)}.$$

Viết phương trình cuối dưới dạng $$x^2 + y^2 + z^2 + 2(xy + yz + zx) = (a + b + c)^2$$ rồi thay các giá trị của $$x^2, y^2, z^2$$ và $$2(xy + yz + zx)$$ tính được qua $$a, b, c$$ và $$\lambda$$ tính được trước đó vào, ta thu được phương trình

$$\frac{(b^2 + \lambda)(c^2 + \lambda)}{4(a^2 + \lambda)} + \frac{(c^2 + \lambda)(a^2 + \lambda)}{4(b^2 + \lambda)} + \frac{(a^2 + \lambda)(b^2 + \lambda)}{4(c^2 + \lambda)} + \frac{a^2 + b^2 + c^2 + 3\lambda}{2} = (a + b + c)^2.$$

Giải phương trình này theo $$\lambda$$, ta tìm được $$\lambda = ab + bc + ca$$. Từ đây tìm được

$$x^2 = \frac{(b^2 + ab + bc + ca)(c^2 + ab + bc + ca)}{4(a^2 + ab + bc + ca)} = \frac{(b + a)(b + c)(c + a)(c + b)}{4(a + b)(a + c)} = \frac{(b + c)^2}{4}.$$

Hay $$x = \frac{b + c}{2}$$, tương tự $$y = \frac{c + a}{2}$$, $$z = \frac{a + b}{2}$$. Từ đó tìm được giá trị nhỏ nhất (lớn nhất của $$P$$) bằng

$$4\left(\frac{b + c}{2}\right)\left(\frac{c + a}{2}\right)\left(\frac{a + b}{2}\right) - a^2\left(\frac{b + c}{2}\right) - b^2\left(\frac{c + a}{2}\right) - c^2\left(\frac{a + b}{2}\right) = abc.$$

Lời giải hoàn tất. $$\square$$

Cách giải cuối cũng khá cồng kềnh và không hề đơn giản (giải cái phương trình tìm $$\lambda$$ là cả một vấn đề). Hơn nữa, nó thực sự chưa hoàn chỉnh vì chưa nêu ra các lập luận chứng tỏ giá trị tại điểm dừng là giá trị nhỏ nhất (chúng ta bỏ qua sự chặt chẽ này để tránh sa đà vào lý thuyết). Tuy nhiên, nó giới thiệu cho chúng ta một cách tiếp cận tổng quát để giải lớp bài toán cực trị hàm nhiều biến có điều kiện. Nó cũng cho ta thấy, tại sao giải phương trình và hệ phương trình đại số lại là một trong các bài toán cơ bản của đại số.

Như vậy là ta đã cùng đi qua 7 cách giải cho một bài toán. Mỗi cách giải đều chứa đựng những ý tưởng, phương pháp tiếp cận hữu ích giúp chúng ta giải quyết các bài toán khác.

Câu chuyện về một bài toán hay với những lời giải đẹp xin được tạm dừng tại đây.
