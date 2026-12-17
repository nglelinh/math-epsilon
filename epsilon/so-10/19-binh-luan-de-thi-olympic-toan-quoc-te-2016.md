---
layout: epsilon_article
issue_slug: "so-10"
slug: "19-binh-luan-de-thi-olympic-toan-quoc-te-2016"
section: "Toán học & Olympic"
title: "Bình luận đề thi Olympic Toán Quốc tế (IMO) 2016"
author: "Nguyễn Tiến Dũng"
pages: "198–204"
year: 2016
lang: vi
permalink: /epsilon/so-10/binh-luan-de-thi-olympic-toan-quoc-te-2016/
---

**Tác giả:** Nguyễn Tiến Dũng (Đại học Toulouse, Pháp)

Đề thi ngày thứ nhất có 3 bài: Bài 1 là hình phẳng, bài 2 dạng tổ hợp và bài 3 là hình tổ hợp. Như vậy trong một ngày mà có đến 2 bài liên quan đến tổ hợp, là kiểu toán "vừa dễ vừa khó" không cần kiến thức gì nhiều, nhưng cần nhận định và tìm chiến lược giải cho tốt.

Bài 1 được đánh giá là tương đối dễ, nói chung học sinh nào của Việt Nam cũng phải giải được.

---

**Bài toán 1.** Cho tam giác $$BCF$$ vuông tại $$B$$. Gọi $$A$$ là điểm nằm trên đường thẳng $$CF$$ sao cho $$FA = FB$$ và $$F$$ nằm giữa $$A$$ và $$C$$. Lấy điểm $$D$$ sao cho $$DA = DC$$ và $$AC$$ là phân giác của $$\angle DAB$$. Lấy điểm $$E$$ sao cho $$EA = ED$$ và $$AD$$ là phân giác của $$\angle EAC$$. Gọi $$M$$ là trung điểm của $$CF$$. Gọi $$X$$ là điểm sao cho $$AMXE$$ là hình bình hành ($$AM \parallel EX$$ và $$AE \parallel MX$$). Chứng minh rằng các đường thẳng $$BD, FX$$ và $$ME$$ đồng qui.

*Lời giải.* Dễ thấy $$E, D, X$$ thẳng hàng và $$\angle CDA = 180^\circ - 2\alpha$$, $$\angle CBA = 90^\circ + \alpha$$ suy ra $$D$$ là tâm nội tiếp tam giác $$ABC$$.

![Hình minh họa Bài toán 1](/public/epsilon/so-10/figures/fig19-01.svg)

Do đó:

$$DB = DC = DA \Rightarrow \angle DBF = \angle DFA = \alpha \quad \text{và} \quad \angle BCF = 90^\circ - 2\alpha \Rightarrow \angle CDF = 90^\circ.$$

Suy ra $$\angle DFA = 90^\circ + \alpha$$ mà $$\angle DEA = 180^\circ - 2\alpha$$ nên $$E$$ là tâm nội tiếp tam giác $$DFA$$. Do đó $$EB$$ và $$EA$$ hợp nên tam giác $$EFA$$ cân tại $$E$$ suy ra $$\angle EFA = \angle EAF = 2\alpha = \angle CFB$$. Cho nên ba điểm $$B, E, F$$ thẳng hàng. Từ đó dễ dàng chứng minh được $$BMEA$$ là hình thang cân, suy ra $$EB = MA + EX$$ và:

$$FB = FA = MA - MF = EX - MB = EX - EA = EX - ED = DX,$$

kết hợp với $$MB = EA = MX$$ ta suy ra điều phải chứng minh.

---

**Bài toán 2.** Cho một bảng ô vuông $$n \times n$$. Người ta muốn điền các chữ cái $$I, M, O$$ vào các ô của bảng (mỗi ô một chữ cái) sao cho trong mỗi hàng, mỗi cột thì số lượng của mỗi chữ cái đúng bằng $$\frac{1}{3}$$ tổng số, và trong mỗi đường chéo có độ dài chia hết cho $$3$$ thì cũng như vậy. Hỏi với những số $$n$$ nào thì có thể làm được việc đó?

*(Đường chéo hiểu theo nghĩa như những đường chéo của bàn cờ).*

Bài này lời giải không dài, nhưng tìm được lời giải không dễ lắm. Nhận xét hiển nhiên đầu tiên là $$n$$ phải chia hết cho $$3$$, thì mới có $$\frac{1}{3}$$ của $$n$$ là số nguyên. Ngoài ra còn những điều kiện gì?

Thử xét trường hợp đơn giản nhất $$n = 3$$ thấy không thể được.

Trường hợp $$n = 6$$ thì sao? Sau khi thử xếp nhiều lần không được, thì ta đưa ra giả thuyết là $$n = 6$$ không được và sẽ thử chứng minh.

Trường hợp $$n = 9$$ thì sao? Khi đó $$n$$ chia hết cho $$9$$. Và có thể xếp được, thậm chí chứng minh được là với mọi số $$n = 9k$$ chia hết cho $$9$$ đều xếp được.

Một cách xếp như sau: Thay vì viết $$I, M, O$$ ta sẽ viết $$0, 1, -1 \pmod 3$$ cho tiện. Đánh số các ô bằng cặp số $$(i, j)$$ để chỉ hàng $$i$$, cột $$j$$ ($$i, j$$ đi từ $$1$$ đến $$n$$).

Số viết ở ô $$(i, j)$$ là số $$\left[\frac{i}{3}\right] + j \pmod 3$$ (ở đây $$[x]$$ là ký hiệu chỉ phần nguyên).

Quay lại các trường hợp $$n$$ chia hết cho $$3$$ nhưng không chia hết cho $$9$$. Muốn chứng minh rằng không thể xếp được.

Tương tự như trường hợp $$n$$ chia hết cho $$9$$, ta muốn dùng đồng dư theo $$3$$ để chứng minh. Ký hiệu các chữ thành $$0, 1, -1$$ như lúc nãy.

Giả sử xếp được, thế thì tổng tất cả các số bằng $$0$$ (thực sự bằng $$0$$, chứ không chỉ đồng dư với $$0$$ modulo $$3$$). Bây giờ chú ý tất cả các ô với chỉ số có dạng $$(3i + 2, 3j + 2)$$. Có tổng cộng $$\left(\frac{n}{3}\right)^2$$ các ô như vậy, và con số này là một số nguyên không chia hết cho $$3$$.

Qua bất kỳ một ô nào khác thì có đúng $$1$$ đường hoặc là chéo với độ dài chia hết cho $$3$$ hoặc là ngang hoặc là dọc mà sẽ đi qua một trong các ô trên. Tổng các số trên các đường đó, có tính cả lặp bằng $$0$$ (trên mỗi đường đều bằng $$0$$) đồng thời nó bằng tổng tất cả các số của bảng vuông cộng thêm $$3$$ lần tổng tất cả các số trên các ô được đánh dấu phía trên. Suy ra tổng các số trên các ô được đánh dấu bằng $$0$$.

Cho đến đây thì mọi thứ ổn. Nhưng mâu thuẫn nằm ở chỗ này: Bây giờ chỗ nào ghi $$0$$ thì thay bằng $$1$$, chỗ nào ghi $$1$$ thì thay bằng $$-1$$, chỗ nào ghi $$-1$$ thì thay bằng $$0$$ (hoán vị tuần hoàn). Khi đó bảng mới vẫn thỏa mãn các điều kiện nêu ra, và như vậy tổng các số của các ô được đánh dấu trên bảng mới cũng phải bằng $$0$$.

Mặt khác, khi làm như vậy thì mỗi số được thay đi $$+1$$ modulo $$3$$, và như vậy tổng theo modulo $$3$$ phải thành $$\left(\frac{n}{3}\right)^2$$ modulo $$3$$, và khác $$0$$. Mâu thuẫn này cho thấy không tồn tại cách xếp khi $$n$$ không chia hết cho $$9$$.

---

**Bài toán 3.** Cho đa giác lồi nội tiếp đường tròn với các đỉnh đều là điểm nguyên và độ dài bình phương của các cạnh đều chia hết cho một số tự nhiên lẻ $$N$$ nào đó. Chứng minh rằng $$2$$ lần diện tích của đa giác cũng chia hết cho $$N$$.

Bài này được coi là khó nhất của ngày 1. Thực ra lời giải cũng không dài nếu tìm được đúng hướng (về nguyên tắc chung, không có bài thi nào đòi hỏi lời giải quá dài, vì nếu quá dài thì học sinh không làm nổi trong thời gian thi).

Để giải, đầu tiên làm trường hợp tam giác. Trong trường hợp này có thể chứng minh trực tiếp bằng cách vận dụng một công thức nào đó để tính diện tích tam giác khi biết tọa độ các đỉnh (điều kiện nội tiếp đường tròn là tự thỏa mãn và không có tác dụng gì đối với tam giác).

Trường hợp đa giác: Tìm cách quy về trường hợp tam giác bằng quy nạp. Tức là tìm cách chia đa giác thành nhiều tam giác, và làm sao vận dụng được điều kiện nội tiếp.

Có lời giải rất hay và ngắn gọn của Phạm Ngọc Mai như sau:

Với $$n = 3$$ ta có:

$$16S^2 = 2(a^2 b^2 + b^2 c^2 + c^2 a^2) - a^4 - b^4 - c^4.$$

Từ bình phương của $$a, b, c$$ đều chia hết cho $$n$$ ta suy ra $$16S^2 \vdots n$$ cho nên $$2S \vdots n$$ ($$2S$$ nguyên).

Xét $$k \geqslant 4$$. Rõ ràng ta chỉ cần xét trường hợp $$n = p^m$$ ($$m \geqslant 1$$) với $$p$$ là một số nguyên tố lẻ. Ta chứng minh khẳng định sau: *"Tồn tại một đường chéo có bình phương chia hết cho $$p$$."*

Lấy đường chéo $$e$$ chia đa giác đã cho thành hai đa giác có số cạnh nhỏ hơn $$k$$. Gọi $$a, b$$ là hai cạnh liên tiếp tại đầu mút của $$e$$ (xem hình vẽ).

![Hình minh họa Bài toán 3](/public/epsilon/so-10/figures/fig19-02.svg)

Theo định lý Ptolemy, ta có:

$$ac + bd = ef \Rightarrow (abcd)^2 = \left(\frac{e^2 f^2 - c^2 a^2 - b^2 d^2}{2}\right)^2. \qquad (1)$$

Từ cách chọn $$e$$ nên ta có $$c^2, d^2$$ đều chia hết cho $$p^\alpha$$ do đó vế trái của $$(1)$$ chia hết cho $$p^{2m + 2\alpha}$$. Suy ra $$e^2 f^2 - c^2 a^2 - b^2 d^2$$ chia hết cho $$p^{m + \alpha}$$. Theo giả thiết ta có $$a^2, b^2$$ chia hết cho $$p^m$$. Vì vậy ta nhận được $$e^2 f^2$$ chia hết cho $$p^{m + \alpha}$$. Suy ra $$f^2$$ chia hết cho $$p^m$$. Như vậy khẳng định được chứng minh.

Áp dụng mệnh đề này bằng cách sử dụng phương pháp quy nạp theo số cạnh $$k$$ của đa giác ta dễ dàng suy ra kết luận của bài toán.

---

**Bài toán 4.** Đặt $$P(n) = n^2 + n + 1$$. Tìm số tự nhiên $$b > 1$$ nhỏ nhất sao cho tồn tại dãy số liên tiếp với $$b$$ phần tử $$P(a+1), P(a+2), \dots, P(a+b)$$ ($$a$$ là số tự nhiên) sao cho bất kỳ số nào trong dãy đó cũng có một ước số chung khác $$1$$ với một số khác trong dãy.

*Lời giải.* Lời giải bài này thuộc loại "bổ củi", tương đối dễ nhưng có khá nhiều trường hợp cần phải xét.

Trước hết, để ý rằng với mọi $$n$$ thì $$P(n)$$ là số lẻ, và $$P(n)$$ và $$P(n+1)$$ nguyên tố cùng nhau:

$$\gcd(n^2 + n + 1, (n+1)^2 + (n+1) + 1) = \gcd(n^2 + n + 1, 2n + 2) = \gcd(n^2 + n + 1, n + 1) = \gcd(n^2, n + 1) = 1.$$

Từ đó suy ra $$b$$ không thể bằng $$2$$; $$b$$ cũng không thể bằng $$3$$, vì nếu dãy $$3$$ số thì số ở giữa sẽ nguyên tố cùng nhau với $$2$$ số còn lại. Vậy $$b = 4$$ được không?

Nếu $$b = 4$$ thì số thứ $$3$$ phải có ước chung khác $$1$$ với số thứ $$1$$; số thứ $$2$$ phải có ước chung khác $$1$$ với số thứ $$4$$. Như vậy cần xét $$\gcd(P(n), P(n+2))$$. Làm tương tự như trên thì tính ra (thuật toán Euclid) ước chung lớn nhất là $$1$$ hoặc $$7$$, và là $$7$$ khi và chỉ khi $$n$$ đồng dư với $$2$$ modulo $$7$$. Nhưng không thể cả $$a + 1$$ và $$a + 3$$ đều đồng dư với $$2$$ modulo $$7$$, nên $$b = 4$$ cũng không được.

Để xem $$b = 5$$ có được không, phải xét đến $$\gcd(P(n), P(n+3))$$ nó khác $$1$$ khi và chỉ khi $$n$$ đồng dư $$1$$ modulo $$3$$. Từ đó, làm tương tự như trên, suy ra cũng không được.

Đến $$b = 6$$ thì được. Khi đó $$a$$ sẽ phải thỏa mãn các điều kiện sau:

- $$a + 1$$ đồng dư với $$1$$ modulo $$3$$ (để cho $$P(a+1), P(a+4)$$ đều chia hết cho $$3$$).
- $$a + 2$$ đồng dư với $$7$$ modulo $$19$$ (để cho $$P(a+2)$$ và $$P(a+6)$$ đều chia hết cho $$19$$).
- $$a + 3$$ đồng dư với $$2$$ modulo $$7$$ (để cho $$P(a+3)$$ và $$P(a+5)$$ đều chia hết cho $$7$$).

Theo định lý thặng dư Trung Hoa thì tồn tại $$a$$ như vậy.

---

**Bài toán 5.** Cho đồng nhất thức:

$$(x - 1)(x - 2)\cdots(x - 2016) = (x - 1)(x - 2)\cdots(x - 2016).$$

Xóa đi $$N$$ nhân tử bậc nhất từ hai bên của đồng nhất thức này, để sao cho mỗi bên còn ít nhất $$1$$ nhân tử, và được một phương trình không có nghiệm thực. Hỏi số $$N$$ nhỏ nhất để làm được như vậy là bao nhiêu?

*Lời giải.* Dễ thấy là $$N \geqslant 2016$$, vì nếu chẳng hạn để lại $$x - 1$$ ở bên trái thì phải xóa nó đi ở bên phải, nếu không sẽ có nghiệm $$x = 1$$.

Phần khó hơn là chứng minh rằng chỉ cần xóa đúng $$2016$$ nhân tử là đủ. Cách xóa có vẻ không duy nhất. Một cách xóa để lại hai bên $$P(x)$$ và $$Q(x)$$ như sau:

$$P(x) = (x - 2)(x - 3)(x - 6)(x - 7)\cdots(x - 2014)(x - 2015),$$

$$Q(x) = (x - 1)(x - 4)(x - 5)(x - 8)\cdots(x - 2013)(x - 2016).$$

Có thể chứng minh $$P(x) > Q(x)$$ với mọi số thực $$x$$.

Thật vậy, trường hợp $$P(x) > 0$$ và $$Q(x) < 0$$ (ví dụ như $$3 < x < 4$$) thì hiển nhiên $$P(x) > Q(x)$$. Trong trường hợp mà $$P(x)$$ và $$Q(x)$$ đều dương (ví dụ như là $$4 < x < 5$$), thì ta có các bất đẳng thức:

$$(x - 2)(x - 3) > (x - 1)(x - 4) > 0,$$

$$(x - 6)(x - 7) > (x - 5)(x - 8) > 0, \dots$$

Nhân vào với nhau ta được $$P(x) > Q(x)$$.

Trường hợp mà cả $$P(x)$$ và $$Q(x)$$ đều âm, ví dụ $$2 < x < 3$$; khi đó nhóm lại theo kiểu khác:

$$(x - 4)(x - 5) > (x - 3)(x - 6) > 0,$$

$$(x - 8)(x - 9) > (x - 7)(x - 10) > 0, \dots$$

$$(x - 2012)(x - 2013) > (x - 2011)(x - 2014) > 0,$$

$$(x - 1)(2016 - x) > (x - 2)(2015 - x) > 0.$$

Nhân vào với nhau ta được $$Q(x) > P(x)$$? *(Lưu ý: do cả hai vế cùng âm khi nhân thêm cặp $$(x-2)(x-3)$$ và $$(x-1)(x-4)$$, thực tế dấu đổi chiều thành $$P(x) > Q(x)$$)* — tức là $$P(x) > Q(x)$$ (không có trường hợp nào mà $$P(x) < 0 < Q(x)$$ vì các "đoạn âm" của $$P(x)$$ nằm trọn trong các "đoạn âm" của $$Q(x)$$).

Xin mời thử kiểm tra với hai đa thức khác:

$$P(x) = (x - 506)(x - 507)(x - 508)\cdots(x - 1511),$$

$$Q(x) = \text{tích của các nhân tử còn lại}.$$

Bài này thuộc diện "khó vừa phải", nhiều bạn giải được.

---

Bài toán con ếch (bài số 6) được coi là bài khó nhất của ngày thứ hai, và là bài "chém" đội tuyển Việt Nam. Nếu như phần lớn các bạn trong đoàn giải được hai bài số 4 và số 5, thì bài số 6 không bạn nào giải được: Chỉ có một bạn được 3 điểm trên 7, và các bạn còn lại đều 0 điểm.

**Bài toán 6.** Có $$N$$ đoạn thẳng cắt nhau từng đôi một trên mặt phẳng sao cho không có $$3$$ đoạn nào đồng quy. Như vậy trên mỗi đoạn có $$N - 1$$ điểm nút cắt và hai nút đầu đuôi. Thầy Minh (Nguyễn Khắc Minh) chơi trò sau: Đặt $$N$$ con ếch vào $$N$$ đầu của $$N$$ đoạn thẳng đó (mỗi đoạn $$1$$ con). Rồi thầy vỗ tay $$N$$ lần. Cứ mỗi lần thầy vỗ tay thì con ếch nhảy từ một nút đến nút tiếp theo trên đoạn thẳng của nó (theo hướng cố định từ đầu đặt ếch đến đầu kia). Chứng minh rằng:

i) Nếu $$N$$ lẻ thì luôn có thể đặt ếch sao cho khi nhảy như vậy, không có lần nào mà $$2$$ con ếch đều nhảy cùng vào $$1$$ nút.

ii) Nếu $$N$$ chẵn thì đặt ếch kiểu gì cũng có lúc hai con ếch nhảy cùng vào $$1$$ nút ở một lần vỗ tay nào đó.

Bài này khó ở chỗ nó lạ, và học sinh của ta chỉ giỏi giải các bài thuộc những dạng quen thuộc đã "cày đi bừa lại" còn gặp bài lạ nói chung là ngơ ngác không biết phải làm thế nào. Nếu có được chiến lược tốt để đối mặt với các bài toán lạ như bài này, thì chúng sẽ không còn phức tạp quá nữa (nếu quá phức tạp người ta đã không chọn làm bài thi). Lời giải thực ra cũng khá ngắn gọn, thậm chí có khi còn ngắn hơn những bài khác của đề thi. Một lời giải như sau:

*Lời giải.* Gồm có 4 bước:

- **Bước 1:** Lấy 1 vòng tròn đủ to để chứa tất cả các điểm cắt nhau của các đoạn thẳng bên trong. Kéo dài các đoạn thẳng sao cho các điểm đầu đuôi của chúng nằm trên vòng tròn. Sau khi làm thế ta có thể đánh số thứ tự các điểm đầu đuôi này theo vòng tròn (chẳng hạn theo chiều kim đồng hồ). Ta đánh số ký hiệu chúng từ $$A_1$$ đến $$A_{2N}$$. Dễ thấy là các điểm $$A_i$$ và $$A_{N+i}$$ là cùng thuộc về một đoạn thẳng với mọi $$i$$ (điều này suy ra từ tính chất các đoạn thẳng đều cắt nhau).
- **Bước 2:** Quan sát rằng nếu ếch đặt ở $$A_i$$ và $$A_{i+1}$$ (hai điểm sát nhau trên vòng tròn) thì thế nào chúng cũng cụng đầu nhau sau một số bước nhảy, vì số nút tính từ hai đầu đó đến giao điểm của hai đường thứ $$i$$ và thứ $$i+1$$ là bằng nhau. Đây là quan sát then chốt của bài toán.
- **Bước 3:** Giả sử ta muốn xếp ếch sao cho chúng không bị nhảy vào nhau và không mất tính tổng quát, giả sử con đầu tiên xếp ở $$A_1$$. Khi đó không được xếp ở $$A_2$$, suy ra phải xếp ở $$A_{N+2}$$ cho đường thứ $$2$$; suy ra không được xếp ở $$A_{N+3}$$, suy ra phải xếp ở $$A_3$$ cho đường thứ $$3$$. Tức là cứ phải xếp cách một điểm $$1 \to 3 \to 5 \to \dots$$

  Nếu $$N = 2k$$ là số chẵn thì $$1 \to 3 \to 5 \to \dots \to 2k + 1 = N + 1$$, tức là thành ra xếp $$2$$ con ở $$2$$ đầu đoạn thẳng thứ nhất, vô lý. Suy ra là không thể xếp ếch sao cho chúng không nhảy vào nhau trong trường hợp này.
- **Bước 4:** $$N = 2k + 1$$ lẻ thì sao? Có mỗi 1 cách xếp như trên:

  $$1, 3, \dots, 2k + 1 = N, \quad N + 2, N + 4, \dots, N + 2k = 2N - 1.$$

  Cần chứng minh rằng cách này đúng. Để chứng minh, ta dùng tính chẵn lẻ. Để ý rằng số điểm đầu - đuôi giữa hai con ếch bất kỳ theo cách xếp này là một số lẻ. Từ đó suy ra nếu số bước đi từ một con ếch đến một nút nào đó là số chẵn thì số bước đi từ con ếch ở đường còn lại đến nút đó là số lẻ và ngược lại. Do đó chúng không thể nào nhảy đến nút cắt tại cùng một thời điểm.

*Nhận xét.* Làm sao tìm được lời giải? Cần có những chiến lược chung để áp dụng với những bài toán lạ như thế này, gồm những bước như:

- Tạo ra cái gì đó để mà bấu víu vào (như trong bước 1, xếp thứ tự các đường để mà bấu víu vào thứ tự đó, phân tích trở nên dễ hơn).
- Xét các trường hợp riêng đơn giản để tìm quy luật chung (xét với $$3, 4, 5, 6$$ con).
- Tạo ra các giả thuyết trung gian và tìm cách chứng minh các giả thuyết đó. Ví dụ, để chứng minh có thể xếp được ếch khi $$N$$ lẻ, tạo giả thuyết về chẵn - lẻ, tức là xếp sao cho tính chẵn lẻ của hai con đến 1 đầu mút là khác nhau. Giả thuyết này thực ra có thể chứng minh trực tiếp được mà không cần đến bước 2 quan sát phía trên.  
  Có một giả thuyết khác cũng khá thú vị (để chứng minh là khi $$N$$ chẵn thì không xếp được): Tồn tại một điểm mút mà số bước từ đó đến cả 4 điểm đầu đuôi của 2 đoạn cắt tại nó đều bằng $$\frac{N}{2}$$. Nếu giả thuyết này đúng, thì có nghĩa là sau $$\frac{N}{2}$$ bước sẽ có 2 con đụng đầu. Rất tiếc là giả thuyết này thực ra không đúng, có phản ví dụ khi $$N = 6$$. Bởi vậy khi có các giả thuyết, thì cũng cần thử kiểm tra (với $$N$$ nhỏ) xem có đúng không nếu không chứng minh được cho $$N$$ tổng quát.
- Quan sát để tìm quy luật. Như là bước 2 phía trên là một bước mấu chốt, làm cho bài toán trở nên đơn giản hẳn.
- Quy nạp đối với các bài tổ hợp trong đó có "$$N$$" tùy ý. Trong bài toán con ếch này, nếu quy nạp theo số đoạn thẳng, bằng cách mỗi lần bỏ bớt đi 1 hay 2 đoạn, thì rất khó khăn, vì các số bước nhảy từ điểm đầu đuôi đến điểm mút thay đổi khá phức tạp mỗi khi thêm 1 đoạn. Tuy nhiên các điều nêu trong bước 2 và bước 3 phía trên, để viết ra một cách tỉ mỉ, thì đều có thể viết bằng quy nạp.
