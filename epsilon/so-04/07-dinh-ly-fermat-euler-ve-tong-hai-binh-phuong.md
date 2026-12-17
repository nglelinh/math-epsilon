---
layout: epsilon_article
issue_slug: "so-04"
slug: "07-dinh-ly-fermat-euler-ve-tong-hai-binh-phuong"
section: "Số học"
title: "Định lý Fermat-Euler về tổng hai bình phương"
author: "V. Tikhomirov (Trần Nam Dũng dịch)"
pages: "97–100"
year: 2015
lang: vi
permalink: /epsilon/so-04/dinh-ly-fermat-euler-ve-tong-hai-binh-phuong/
---

# Định lý Fermat-Euler về tổng hai bình phương

**V. Tikhomirov**  
*(Trần Nam Dũng dịch từ tạp chí Kvant – bản dịch năm 1995)*

Các bạn hãy để ý xem những số nguyên tố đầu tiên: 3, 5, 7, 11, 13, 17, 19 : : : : Các số $$5, 13$$ và $$17$$ có thể biểu diễn được dưới dạng tổng của hai bình phương:

$$
5 = 1^2 + 2^2, \quad 13 = 2^2 + 3^2, \quad 17 = 1^2 + 4^2, \dots
$$

còn các số còn lại $$(3, 7, 11, 19)$$ thì không thể biểu diễn được. Có thể bằng cách nào đó giải thích
điều đó hay không? Có, và đúng hơn là ta có định lý sau:
**Định lý 0.1.** * Điều kiện cần và đủ để một số nguyên tố có thể biểu diễn được dưới dạng tổng
của hai bình phương là số dư trong phép chia số ấy cho 4 bằng $$1$$.*
(Thật thế, $$5 = 4 \cdot 1 + 1, \; 13 = 4 \cdot 3 + 1, \; 17 = 4 \cdot 4 + 1$$, còn $$3 = 4 \cdot 0 + 3, \; 7 = 4 \cdot 1 + 3, \; 11 = 4 \cdot 2 + 3, \; 19 = 4 \cdot 4 + 3\dots$$)

## 1. Đôi chút về lịch sử định lý

Ai là người đầu tiên phát hiện ra điều này, và khi nào? Vào dịp Noel năm 1640 (trong thư đề
ngày 25/12/1640) nhà toán học vĩ đại Pier Fermat (1601-1665) đã thông báo cho Mersenne, bạn
thân của Descartes và là “liên lạc viên” chính của các nhà bác học đương thời rằng “Mọi số
nguyên tố có số dư trong phép chia cho $$4$$ bằng $$1$$ đều có thể biểu diễn một cách duy nhất dưới
dạng tổng của hai bình phương”.
Thời đó chưa có các tạp chí toán học, tin tức được trao đổi qua các lá thư và các kết quả thông
thường chỉ được thông báo mà không kèm theo chứng minh.
Thực ra thì sau gần 20 năm sau bức thư đó, trong bức thư gửi cho Carcavi, được gửi vào tháng
8 năm 1659, Fermat đã tiết lộ ý tưởng của phép chứng minh định lý trên. Ông viết rằng ý tưởng
chính của phép chứng minh là dùng phương pháp xuống thang, cho phép từ giả thiết rằng định
lý không đúng với $$p = 4k + 1$$, suy ra nó không đúng với một số nhỏ hơn . . . cuối cùng ta sẽ đi
đến số $$5$$, mà khi đó rõ ràng là mâu thuẫn.
Những cách chứng minh đầu tiên được Euler (1707-1783) tìm ra trong khoảng 1742-1747. Hơn
nữa, để tỏ rõ vị trí của Fermat, người mà ông hết sức kính trọng, Euler đã tìm ra phép chứng minh
dựa theo đúng ý tưởng trên đây của Fermat. Vì vậy, ta gọi định lý này là định lý Fermat-Euler.
Những kết quả toán học thường có một tính chất chung: ta có thể đến được bằng nhiều con
đường khác nhau, có thể tấn công chúng từ nhiều hướng, và mỗi một con đường như vậy sẽ đem
đến cho những người không biết sợ khó khăn những khoái cảm tuyệt vời.
Tôi muốn chứng tỏ điều này trên ví dụ định lý Fermat-Euler.
Ta sẽ đi đến đỉnh cao, được phát minh vào thế kỷ XVII bằng ba con đường khác nhau. Một
trong chúng được tìm ra vào thế kỷ XVIII, con đường khác – thế kỷ XIX và con đường thứ ba ở thế kỷ XX.

## 2. Các cách chứng minh định lý

### 2.1. Cách chứng minh của Lagrange

Cách chứng minh này (có thay đổi đôi chút) hiện nay được trình bày trong hầu hết các cuốn sách
về lý thuyết số. Nó dựa trên bổ đề Wilson (1741-1793):
*Nếu $$p$$ là số nguyên tố thì số $$(p-1)! + 1$$ chia hết cho $$p$$.*
Để không quá đi sâu vào chứng minh kết quả phụ này, ta chỉ tường minh ý tưởng chính của phép
chứng minh trên ví dụ số $$13$$. Với mỗi số nằm giữa $$2$$ và $$11$$ (kể cả những số này), ta tìm một số mà
tích của chúng khi chia $$13$$ cho dư $$1$$: $$(13-1)! = 12! = (2\cdot 7)\cdot(3\cdot 9)\cdot(4\cdot 10)\cdot(5\cdot 8)\cdot(6\cdot 11)\cdot 12$$ ($$2\cdot 7 = 14 = 13 + 1, \; 3\cdot 9 = 27 = 13\cdot 2 + 1, \; 4\cdot 10 = 40 = 13\cdot 3 + 1, \; 6\cdot 11 = 66 = 13\cdot 5 + 1$$).
Từ những đẳng thức đã viết suy ra rằng số $$12!$$ Khi chia $$13$$ sẽ dư $$12$$, nghĩa là $$12! + 1$$ chia hết
cho 13. Trường hợp tổng quát cũng có thể được chứng minh tương tự như vậy.
Từ bổ đề Wilson, ta rút ra hệ quả sau:
*Nếu $$p = 4n + 1$$ là số nguyên tố thì $$((2n)!)^2 + 1$$ chia hết cho $$p$$.*
Thật vậy, bởi vì (bổ đề Wilson) $$(4n)! + 1$$ chia hết cho $$p$$, bằng những phép biến đổi cơ bản, ta
thu được

$$
\begin{aligned}
(4n)! + 1 &= 1\cdot 2 \dots 2n\cdot (2n+1)\dots (4n) + 1 = 1\cdot 2 \dots 2n\cdot (p-2n)(p-2n+1)\dots(p-1) + 1 \\
&= (2n)!(-1)^{2n}(2n)! + pk + 1 \equiv ((2n)!)^2 + 1 \pmod{p}
\end{aligned}
$$

từ đó suy ra đpcm.
Đặt $$N = (2n)!$$. Như vậy ta đã chứng minh rằng $$N^2 \equiv -1 \pmod{p}$$.
Bây giờ ta sẽ phải vượt qua khó khăn chính. Xét tất cả các cặp số nguyên $$(m; s)$$ sao cho $$0 \le m, s \le [\sqrt{p}]$$ ($$[\sqrt{p}]$$ - phần nguyên của $$\sqrt{p}$$).
Số các cặp số như vậy bằng $$(\lfloor\sqrt{p}\rfloor + 1)^2 > p$$. Như vậy với ít nhất hai cặp số $$(m_1; s_1)$$ và $$(m_2; s_2)$$,
số dư trong phép chia $$m_1 + Ns_1$$ và $$m_2 + Ns_2$$ cho $$p$$ sẽ giống nhau, nghĩa là số $$a + Nb$$, trong đó
$$a = m_1 - m_2, \; b = s_1 - s_2$$ sẽ chia hết cho $$p$$. Nhưng khi đó, $$a^2 - N^2b^2 = (a + Nb)(a - Nb)$$ chia
hết cho $$p$$, và, nghĩa là, chú ý rằng $$N^2 \equiv -1 \pmod{p}$$ ta thu được $$a^2 + b^2$$ chia hết cho $$p$$, nghĩa
là $$a^2 + b^2 = rp$$, $$r$$ nguyên dương. Mặt khác, $$a^2 + b^2 < 2p$$, nghĩa là $$r = 1$$ và $$a^2 + b^2 = p$$.
Định lý được chứng minh.

### 2.2. Chứng minh của D. Tsagir

Phép chứng minh của nhà toán học đương đại D.Tsagir làm tôi hoàn toàn bất ngờ: đây là một
điều kỳ diệu khi mà kết quả thu được tưởng chừng như không từ cái gì. Sau đây là cách chứng
minh đó.
Ta hãy xét phép biến đổi mà mỗi bộ ba số nguyên dương .xI yI z/ được đặt tương ứng với ba số
$$(x'; y'; z')$$ theo quy tắc:

$$
x' = x + 2z, \; y' = z, \; z' = y - x - z, \quad \text{nếu } x < y - z \tag{1}
$$

$$
x' = 2y - x, \; y' = y, \; z' = x - y + z, \quad \text{nếu } y - z \le x \le 2y \tag{2}
$$

$$
x' = x - 2y, \; y' = x - y + z, \; z' = y \quad \text{trong các trường hợp còn lại} \tag{3}
$$

Ta ký hiệu phép biến đổi này là B: B$$(x; y; z) = (x', y', z')$$.

Rất dễ dàng chứng minh rằng phép biến đổi $$B$$ giữ nguyên dạng $$x^2 + 4yz$$. Ta chứng minh điều
này, chẳng hạn cho trường hợp $$(1)$$. Ta có

$$
x'^2 + 4y'z' = (x + 2z)^2 + 4z(y - x - z) = x^2 + 4xz + 4z^2 + 4zy - 4zx - 4z^2 = x^2 + 4yz.
$$

Trong các trường hợp còn lại, việc kiểm tra cũng đơn giản như vậy. Có nghĩa là nếu như đối với
một số $$p$$ nào đó ta có đẳng thức $$x^2 + 4yz = p$$, thì đẳng thức này cũng giữ nguyên sau phép
biến đổi $$B$$.
Ta kiểm chứng rằng phép biến đổi $$B$$ là xoắn, có nghĩa là nếu áp dụng $$B$$ hai lần, chúng ta sẽ
quay trở lại ví trí ban đầu. Ta lại làm điều này cho $$(1)$$.
Với $$x < y - z$$, khi đó $$x' = 2z + x, \; y' = z, \; z' = y - z - x$$, từ đó $$x' = x + 2z > 2z = 2y'$$
và nghĩa là phải tính $$B(x', y', z')$$ theo công thức $$(3)$$: $$x'' = x' - 2y' = x + 2z - 2z = x$$; $$y'' = x' - y' + z' = x + 2z - z + y - x - z = y$$; $$z'' = y' = z$$. Các trường hợp khác cũng tương tự.
Bây giờ ta giả sử rằng $$p$$ là số nguyên tố dạng $$4n + 1$$. Khi đó, thứ nhất, phương trình $$x^2 + 4yz = p$$ có ít nhất hai nghiệm:

$$
x = 1, y = n, z = 1 \quad \text{và} \quad x = y = 1, z = n.
$$

Và, thứ hai, phương trình này có hữu hạn nghiệm (nguyên dương!). Nếu như giả sử rằng trong
các nghiệm của phương trình này không có nghiệm mà $$y = z$$ (nếu như có nghiệm như vậy thì
định lý được chứng minh: $$p = x^2 + (2y)^2$$ ), ta thu được rằng phép biến đổi $$B$$ chia tất cả các
nghiệm thành các cặp $$((x, y, z), B(x, y, z))$$, nếu như, tất nhiên $$(x, y, z) \neq B(x, y, z)$$. Ta thử
tìm xem, có những cặp như vậy không, hay, như người ta thường nói, tồn tại chăng những điểm
bất động của phép biến đổi $$B$$.
Nếu nhìn vào các công thức $$(1)-(3)$$ ta sẽ dễ dàng nhận thấy rằng những điểm bất động của $$B$$ là những điểm mà $$x = y$$. Nhưng khi $$x = y > 1$$ thì phương trình $$x^2 + 4yz = p$$ không có
nghiệm (vì $$p$$ không chia hết cho $$y$$). Nghĩa là chỉ có 1 điểm bất động duy nhất $$(1, 1, n)$$. Từ tất
cả các lý luận trên ta suy ra rằng số nghiệm của phương trình $$x^2 + 4yz = p$$ là số lẻ: có một
điểm bất động $$(1, 1, n)$$, còn tất cả các nghiệm khác được chia thành từng cặp.
Nhưng, ta lại có một phép biến đổi nữa, ta ký hiệu là $$J$$. $$J$$ thay đổi chỗ $$y$$ và $$z$$: $$J(x, y, z) = (x, z, y)$$. Phép biến đổi này, tất nhiên, cũng giữ nguyên dạng $$x^2 + 4yz$$ và cũng xoắn. Ta thử
xem, những bộ ba số nào (trong những nghiệm của phương trình $$x^2 + 4yz = p$$) được J giữ
nguyên, tức là những bộ $$(x, y, z)$$ sao cho $$J(x, y, z) = (x, y, z)$$.
Ta đã giả sử từ trước là $$y \neq z$$. Nhưng khi đó thì không thể có điểm bất động! Nghĩa là tất
cả các nghiệm được chia thành từng cặp. Như vậy số các nghiệm là chẵn. Nhưng ta vừa khẳng
định rằng số nghiệm là lẻ. Mâu thuẫn. Nghĩa là, chắc chắn phải tồn tại nghiệm của phương trình
$$x^2 + 4yz = p$$ mà $$y = z$$, như thế $$p$$ là tổng của hai bình phương. Định lý được chứng minh.

### 2.3. Cách chứng minh thứ ba

Cách chứng minh cùa Minkowsky, được sửa đổi đôi chút, mà chúng ta sẽ nói đến đây, sẽ còn
làm chúng ta ngạc nhiên gấp bội. Đáng tiếc là cách chứng minh này không sơ cấp lắm, cụ thể
là, ta cần biết thế nào là ellipse và công thức tính diện tích của ellipse.
Tất cả bắt đầu từ một kết quả của Minkowsky mà tưởng chừng nhưng không có liên hệ gì với
định lý Fermat-Euler
**Định lý 2.1.** * Cho $$a, b$$ và $$c$$ là các số nguyên $$a > 0$$ và $$ac - b^2 = 1$$. Khi đó phương trình $$ax^2 + 2bxy + cy^2 = 1$$ có nghiệm nguyên.*

**Lời giải.** Ta xét hệ toạ độ Descartes vuông góc và cho trên đó tích vô hướng bằng công thức

$$
((x, y), (x', y')) = axx' + bxy' + bx'y + cyy'
$$

Tích vô hướng này cho ta “khỏang cách” từ gốc toạ độ đến điểm $$(x, y)$$

$$
d((0, 0), (x, y)) = \sqrt{(x, y)(x, y)} = \sqrt{ax^2 + 2bxy + cy^2}.
$$

Ta tìm “khoảng cách” ngắn nhất từ gốc toạ độ đến một điểm khác $$(0, 0)$$ nào đó của lưới nguyên
$$(m, n)$$ ($$m$$ và $$n$$ là những số nguyên). Ta gọi khỏang cách này là $$d^*$$ và đạt tại điểm $$(m^*, n^*)$$,
như thế

$$
(am^*)^2 + 2bm^*n^* + (cn^*)^2 = d^{*2} \tag{4}
$$

Tập hợp những điểm $$(x, y)$$ của mặt phẳng thoả mãn bất đẳng thức

$$
ax^2 + 2bxy + cy^2 \le d^{*2}
$$

1
rồi đưa
2
ellipse “co” này đến các tâm nằm trên các điểm nguyên (tịnh tiến) thì tất cả các ellipse thu được
nếu có cắt nhau thì chỉ cắt theo những điểm biên.
Dễ dàng thấy rằng diện tích phần giao của các ellipse với tam giác có đỉnh ở $$(0, 0)$$, $$(1, 0)$$ và $$(1, 1)$$ bằng $$1$$ nửa diện tích của toàn ellipse. Mà diện tích này thì bằng
$$
\frac{\pi (d^*)^2}{4} \det \begin{pmatrix} a & b \\ b & c \end{pmatrix} = \frac{\pi (d^*)^2}{4}(ac - b^2)
$$

là một ellipse. Từ cách xây dựng của ta suy ra rằng nếu vị tự ellipse này theo tỷ số

(chỗ không sơ cấp duy nhất!). Như vậy, diện tích phần mà các ellipse chiếm trong tam giác bằng
$$\frac{\pi d^{*2}}{8}$$ và đây chỉ là một phần của diện tích tam giác, bằng $$\frac{1}{2}$$, nghĩa là

$$
\frac{\pi d^{*2}}{8} < \frac{1}{2} \Rightarrow d^{*2} < \frac{4}{\pi}
$$

Nhưng $$d^{*2}$$ là số nguyên dương. Nghĩa là $$d^{*2} = 1$$ và từ đó $$d^* = 1$$! Định lý Minkowsky được
chứng minh.
Nhưng kết quả tuyệt vời này thì có liên quan gì đến định lý Fermat-Euler? Liên quan trực tiếp
đấy!
Ta biết từ bổ đề Wilson rằng số $$b^2 + 1$$, trong đó $$b = \left(\frac{p-1}{2}\right)!$$ chia hết cho $$p$$, đúng không?Bây giờ áp dụng định lý Minkowsky cho các số $$a = p, \; b = \left(\frac{p-1}{2}\right)!$$ và $$c = \frac{b^2 + 1}{a}$$. Ta thu
được rằng tồn tại những số nguyên $$m$$ và $$n$$ sao cho

$$
1 = am^2 + 2bmn + cn^2
$$

từ đó

$$
a = a^2m^2 + 2abmn + (b^2 + 1)n^2 = (am + bn)^2 + n^2
$$

Như thế (nhớ lại rằng $$a = p$$)

$$
p = (am + bn)^2 + n^2
$$

nghĩa là $$p$$ là tổng của hai bình phương. Và một lần nữa định lý được chứng minh.

