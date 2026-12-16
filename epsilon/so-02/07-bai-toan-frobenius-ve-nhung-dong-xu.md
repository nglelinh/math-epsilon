---
layout: epsilon_article
issue_slug: "so-02"
slug: "07-bai-toan-frobenius-ve-nhung-dong-xu"
section: "Chuyên đề"
title: "Bài toán Frobenius về những đồng xu"
author: "Trần Nam Dũng - Nguyễn Tất Thu"
pages: "73–88"
year: 2015
lang: vi
permalink: /epsilon/so-02/bai-toan-frobenius-ve-nhung-dong-xu/
---

*Trần Nam Dũng (Đại học KHTN, TP. Hồ Chí Minh), Nguyễn Tất Thu (THPT Chuyên Lương Thế Vinh, Đồng Nai)*

Bài toán Frobenius về những đồng xu là một bài toán kinh điển đã được nhắc đến trong nhiều bài viết, nhiều công trình nghiên cứu. Một trong những lý do để đề tài tiếp tục được để ý là bài toán số 6 trong kỳ thi chọn học sinh giỏi toán quốc gia năm học 2014–2015 mới diễn ra vào tháng 1 vừa qua.

Tác giả thứ nhất của bài báo có nhiều duyên nợ với bài toán này. Khi còn là học sinh, anh đã gặp (và rất may mắn, giải được) bài toán 4 ở dưới đây. Sau này anh lại gặp lại bài toán nhiều lần, lúc này đã là trong vai trò thầy giáo, giảng viên.

## 1. Mở đầu

Chúng ta mở đầu bằng một bài toán vui sau đây: Chúng ta đều đã đọc truyện hoặc xem phim *Tây Du Ký*. Câu chuyện sau đây rút từ chuyến đi kỳ vĩ của thầy trò Đường Tăng đến Tây Trúc.

Vừa thoát khỏi kiếp nạn Bạch Cốt Tinh, thầy trò Đường Tăng lại đi vào một vương quốc mới, gọi là vương quốc Ngũ Bát. Sở dĩ có cái tên này là bởi vì Ngân hàng trung ương của Vương quốc này chỉ phát hành 2 loại tiền 5 quan (Ngũ) và 8 quan (Bát).

Vương quốc này cũng chưa được phát triển lắm nên người dân ở đây chỉ biết phép tính cộng, không biết phép tính trừ. Vì thế, khi bán hàng, nếu mình đưa thừa người ta sẽ không trả lại (còn đưa thiếu thì người ta... không chịu – khôn lắm).

Thầy trò Đường Tăng đang đi tung tăng trong thành thì thấy một siêu thị có tên là “Over 28”. Thấy tên lạ lạ, họ bèn bước vào. Nhân viên bảo vệ ra chặn lại, xem chừng không muốn cho vào. Trư Bát Giới xông ra nói:

– Sao không cho chúng ta vào?

Tay bảo vệ chỉ tay vào số 28 (nhị thập bát) nói: Ông có thấy số gì đây không?

– 28 à. 28 tuổi mới được vào à. Yên tâm đi nhé chú em. Anh đây 360 tuổi rồi nhé. Còn ông anh đang gãi mông kia 720 tuổi. Cái chú đang gánh hàng được 240 tuổi. Ngay cả con ngựa này cũng 130 tuổi rồi. Trẻ nhất ở đây có lẽ là sư phụ của bọn anh, ông ấy vừa làm sinh nhật lần thứ 30. Các chú có cần xem chứng minh nhân dân không, loại mới nhé, có cả tên bố mẹ.

– Không, không, đây không phải tuổi, đây là...

– Đây là gì... Trư Bát Giới được thể tấn công.

– Đây là siêu thị mà mọi món hàng đều từ 28 quan trở lên. Tôi thấy mấy ông nhà quê quá, sợ không đủ tiền nên không muốn cho vào.

– Ấy, chú đừng nghĩ thế. Bọn anh đây đều là con nhà có điều kiện nhé, tiền 5 quan, 8 quan bọn anh mới đổi ở cửa khẩu ních túi nhé.

– Vậy xin mời các anh vào ạ.

**Bài toán mở đầu:** Chứng minh rằng thầy trò Đường Tăng có thể mua đúng (tức là trả đúng giá tiền) mọi món hàng ở trong siêu thị “Over 28”.

Về mặt toán học, bài toán này tương đương với mệnh đề sau: Chứng minh rằng với mọi số nguyên $$N \ge 28$$, tồn tại $$x, y$$ nguyên không âm sao cho $$N = 5x + 8y$$. Bài toán này là trường hợp riêng của bài toán Frobenius về những đồng xu mà ta sẽ nói đến dưới đây. Có hai cách để giải bài toán này, đều mang tính thuật toán.

- **Cách 1:** Ta tìm cách biểu diễn cho các số $$28, 29, 30, 31, 32$$. Sau đó chú ý rằng nếu $$N$$ biểu diễn được thì $$N + 5$$ cũng biểu diễn được.
- **Cách 2:** Cách này khó nghĩ đến hơn nhưng đẹp hơn. Cụ thể như sau: Ta chứng minh nếu $$N \ge 28$$ biểu diễn được thì $$N + 1$$ cũng biểu diễn được. Nếu trong biểu diễn của $$N$$ có 3 số 5 thì ta thay 3 số 5 bằng 2 số 8 được biểu diễn của $$N + 1$$. Nếu trong biểu diễn của $$N$$ có 3 số 8 thì ta thay 3 số 8 bằng 5 số 5 thì được biểu diễn của $$N + 1$$. Một trong hai trường hợp này phải xảy ra vì nếu không có thì $$N \le 2 \cdot 5 + 2 \cdot 8 = 26$$.

Ví dụ ở trên được trích từ bài giảng của chúng tôi dành cho sinh viên khoa Toán–Tin học trường ĐH KHTN TP. HCM, môn Số học và logic, trong mục về thuật toán Euclide và định lý Bézout. Với cách phát biểu thú vị và hài hước, chúng tôi đã lôi kéo được các sinh viên vốn rất sợ Số học và Logic tham gia vào thảo luận và tìm kiếm lời giải. Thực tế, trên lớp các sinh viên đã tự mình tìm được lời giải cho bài toán theo cách 1.

Bài toán nói trên chỉ là một trường hợp đặc biệt của một bài toán tổng quát hơn: bài toán Frobenius về những đồng xu.

Bài toán Frobenius về những đồng xu là bài toán xác định số tiền lớn nhất không thể trả được khi chỉ sử dụng các đồng xu có mệnh giá cố định nào đó. Ví dụ với các đồng xu mệnh giá 3 và 5 đơn vị thì số tiền lớn nhất không trả được là 7 đơn vị. Số lớn nhất với mỗi bộ số như thế ta gọi là *số Frobenius*.

Một cách toán học, bài toán được phát biểu như sau:

Cho các số nguyên dương $$a_1, a_2, \dots, a_n$$ có $$\gcd(a_1, \dots, a_n) = 1$$. Tìm số nguyên lớn nhất không biểu diễn được dưới dạng $$k_1 a_1 + k_2 a_2 + \dots + k_n a_n$$ với $$k_1, k_2, \dots, k_n$$ là các số nguyên không âm. Số nguyên lớn nhất này được gọi là *số Frobenius* và thường được ký hiệu là $$g(a_1, a_2, \dots, a_n)$$.

Và bài viết này sẽ nói về một số kết quả liên quan đến bài toán nổi tiếng này.

## 2. Định lý Sylvester và bài toán số 6 trong đề thi VMO 2015

Trong kì thi VMO năm 2015 có bài toán số 6 là trường hợp đặc biệt của bài toán Frobenius ứng với $$n = 3$$. Bài toán có nội dung như sau:

> Với $$a, n$$ nguyên dương, xét phương trình $$a^2 x + 6ay + 36z = n$$, trong đó $$x, y, z$$ là các số tự nhiên.
> 1. Tìm tất cả các giá trị của $$a$$ để với mọi $$n \ge 250$$, phương trình đã cho luôn có nghiệm $$(x, y, z)$$.
> 2. Biết rằng $$a > 1$$ và nguyên tố cùng nhau với $$6$$. Tìm giá trị lớn nhất của $$n$$ theo $$a$$ để phương trình đã cho không có nghiệm $$(x, y, z)$$.

Để giải bài toán trên, chúng ta đi xét các bài toán sau đây:

**Bài toán 1.** *Cho $$a, b$$ là các số nguyên dương nguyên tố cùng nhau, $$b > 1$$. Chứng minh rằng với mọi số nguyên $$N$$, tồn tại duy nhất cặp số nguyên $$x, y$$ thỏa mãn điều kiện*

$$N = ax + by \quad \text{và} \quad 0 \le x < b.$$

*Lời giải.*

- **Chứng minh sự tồn tại:** Vì $$(a, b) = 1$$ nên theo định lí Bézout, tồn tại hai số nguyên $$u, v$$ sao cho $$N = au + bv$$. Mặt khác $$u = b \cdot q + r$$ với $$0 \le r \le b - 1$$ nên ta có

  $$N = a(b \cdot q + r) + bv = a \cdot r + b(v + a \cdot q).$$

  Chọn $$x = r$$, $$y = v + a \cdot q$$ ta được $$N = ax + by$$ với $$0 \le x \le b - 1$$.

- **Chứng minh tính duy nhất:** Giả sử tồn tại hai bộ $$(x, y)$$ và $$(x', y')$$ thỏa $$0 \le x, x' < b$$ và

  $$N = ax + by = ax' + by'$$

  hay

  $$a(x - x') = b(y' - y). \qquad (1)$$

  Do $$(a, b) = 1$$ nên từ (1) ta suy ra $$b \mid (x - x')$$. Lại có $$0 \le x, x' \le b - 1$$ nên suy ra $$x = x'$$ và $$y = y'$$.

Vậy bài toán được chứng minh.

---

**Bài toán 2 (Định lí Sylvester).** *Cho $$a, b$$ là các số nguyên dương nguyên tố cùng nhau. Chứng minh rằng $$N_0 = ab - a - b$$ là số nguyên lớn nhất không biểu diễn được dưới dạng $$ax + by$$ với $$x, y$$ là các số nguyên không âm. Hơn nữa, với mọi $$p, q$$ nguyên với $$p + q = N_0$$, có đúng một trong hai số $$p, q$$ biểu diễn được dưới dạng $$ax + by$$ với $$x, y$$ là các số nguyên không âm (mà ta sẽ gọi tắt là biểu diễn được).*

*Lời giải.* Để giải quyết bài toán, cần thực hiện hai bước sau:

- **Bước 1:** Chứng minh $$N_0$$ không biểu diễn được dưới dạng $$ax + by$$ với $$x, y$$ là các số nguyên không âm.
  Giả sử tồn tại hai số nguyên không âm $$x, y$$ sao cho $$ax + by = N_0$$, hay

  $$a(x + 1) + b(y + 1) = ab. \qquad (2)$$

  Vì $$(a, b) = 1$$ nên từ (2), suy ra $$(x + 1) \vdots b$$ hay $$x + 1 \ge b$$. Tương tự $$y + 1 \ge a$$. Khi đó

  $$ax + by \ge a(b - 1) + b(a - 1) = 2ab - a - b > ab - a - b.$$

  Điều này dẫn đến mâu thuẫn. Do vậy $$N_0$$ không biểu diễn được dưới dạng $$ax + by$$ với $$x, y \in \mathbb{N}$$.

- **Bước 2:** Chứng minh với mọi số nguyên $$N > N_0$$ thì $$N$$ biểu diễn được dưới dạng $$ax + by$$ với $$x, y \in \mathbb{N}$$.
  Theo kết quả Bài toán 1 ta suy ra: tồn tại duy nhất cặp $$(x, y)$$ để $$N = ax + by$$ với $$0 \le x < b$$. Ta chỉ cần chứng minh $$y \ge 0$$. Thật vậy,

  $$y = \frac{N - ax}{b} > \frac{ab - a - b - a(b - 1)}{b} = -1.$$

  Mà $$y$$ là số nguyên nên ta có $$y \ge 0$$.

Vậy bài toán được chứng minh.

---

Trở lại bài toán trong đề thi VMO 2015. Bài toán đó có thể được phát biểu thành bài toán tổng quát hơn như sau:

**Bài toán 3.** *Cho các số nguyên dương $$a, b$$ nguyên tố cùng nhau. Khi đó $$N_0 = a^2 b + b^2 a - a^2 - b^2 - ab$$ là số nguyên dương lớn nhất không biểu diễn được dưới dạng $$a^2 x + aby + b^2 z$$ với $$x, y, z$$ là các số nguyên không âm.*

*Lời giải.* Tương tự như bài toán 2, ta chứng minh bài toán qua hai bước.

- **Bước 1:** Chứng minh $$N_0$$ không biểu diễn được dưới dạng $$a^2 x + aby + b^2 z$$.
  Giả sử tồn tại các số tự nhiên $$x, y, z$$ để $$N_0 = a^2 x + aby + b^2 z$$, hay

  $$a^2(b - x - 1) + b^2(a - z - 1) = ab(y + 1).$$

  Từ đây, suy ra một trong hai số $$b - x - 1$$ và $$a - z - 1$$ có ít nhất một số dương. Không mất tính tổng quát, ta giả sử $$b - x - 1 \ge 0$$. Khi đó, do $$(a, b) = 1$$ nên ta suy ra $$(b - x - 1) \vdots b$$, dẫn tới $$b - x - 1 \ge b$$ hay $$x \le -1$$ (vô lí). Do vậy $$N_0$$ không biểu diễn được qua $$a^2 x + aby + b^2 z$$.

- **Bước 2:** Chứng minh với mọi số nguyên $$N > N_0$$ thì $$N$$ biểu diễn được dưới dạng $$a^2 x + aby + b^2 z$$.
  Do $$N > N_0$$ nên $$N - ab^2 + a^2 + ab - a > ab^2 - b^2 - a$$ (hay $$N - a^2 b + a^2 + ab - a > \dots$$), theo định lí Sylvester ta suy ra tồn tại các số tự nhiên $$u, z$$ sao cho

  $$N - ab^2 + a^2 + ab - a = ua + b^2 z. \qquad (4)$$

  Vì $$u \ge 0$$ nên $$u + ab - a - b + 1 > ab - a - b$$ nên tiếp tục áp dụng định lí Sylvester suy ra tồn tại các số tự nhiên $$x, y$$ sao cho

  $$u + ab - a - b + 1 = xa + yb. \qquad (5)$$

  Thay (5) vào (4) ta được

  $$N - ab^2 + a^2 + ab - a = a(ax + by - ab + a + b - 1) + b^2 z,$$

  hay $$N = a^2 x + aby + b^2 z$$.

Bài toán được chứng minh.

---

Tại kì thi IMO năm 1983 có bài toán sau:

**Bài toán 4.** *Cho các số nguyên dương $$a, b, c$$ đôi một nguyên tố cùng nhau. Chứng minh rằng $$N_0 = 2abc - ab - bc - ca$$ là số nguyên dương lớn nhất không biểu diễn được dưới dạng $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên không âm.*

*Lời giải.* Tương tự như cách chứng minh định lí Sylvester, bài toán được chứng minh qua hai bước:

- **Bước 1:** Chứng minh $$N_0$$ không biểu diễn được qua $$abx + bcy + caz$$. Chứng minh điều này tương tự như cách chứng minh định lí Sylvester.
- **Bước 2:** Chứng minh với mọi số nguyên dương $$N > N_0$$ thì $$N$$ luôn biểu diễn được dưới dạng $$abx + bcy + caz$$.
  Vì $$(a, bc) = 1$$ nên theo bài toán 1 tồn tại $$u, y$$ sao cho $$au + bcy = N$$ với $$0 \le y \le a - 1$$. Tương tự, tồn tại $$v, z$$ sao cho $$N = vb + zac$$ với $$0 \le z \le b - 1$$. Từ đó, suy ra $$(bcy + caz - N) \vdots ab$$. Hay tồn tại số nguyên $$x$$ sao cho $$abx + bcy + caz = N$$. Ta chỉ cần chứng minh $$x \ge 0$$. Thật vậy,

  $$x = \frac{N - bcy - caz}{ab} > \frac{2abc - ab - bc - ca - bc(a - 1) - ca(b - 1)}{ab} = -1.$$

  Suy ra $$x \ge 0$$. Bài toán được chứng minh.

---

**Bài toán 5 (VN TST 2000).** *Cho ba số nguyên dương $$a, b, c$$ đôi một nguyên tố cùng nhau. Số nguyên dương $$n$$ được gọi là số bướng bỉnh nếu $$n$$ không biểu diễn được dưới dạng $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương. Hỏi có bao nhiêu số bướng bỉnh?*

*Lời giải.* Để giải bài toán này, ta chia làm hai bước:

- **Bước 1:** Chứng minh $$N_0 = 2abc$$ là số nguyên dương lớn nhất không biểu diễn được dưới dạng $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương.
  Việc chứng minh $$N_0$$ không biểu diễn được qua $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương được chứng minh tương tự như các bài toán trên.
  Ta chứng minh với mọi số nguyên dương $$N > N_0$$ thì $$N$$ luôn biểu diễn được qua $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương. Trước hết ta chứng minh nhận xét: *Với $$1 \le x \le b, 1 \le y \le a$$ thì $$ax + by$$ lập thành hệ thặng dư đầy đủ theo mô đun $$ab$$.*
  Thật vậy: Dễ thấy có tất cả $$a \cdot b$$ tổng $$ax + by$$ với $$1 \le x \le b, 1 \le y \le a$$. Giả sử tồn tại $$1 \le x, x' \le b, 1 \le y, y' \le a$$ sao cho $$ax + by \equiv ax' + by' \pmod{ab}$$, hay $$a(x - x') \equiv b(y' - y) \pmod{ab}$$. Từ đây, suy ra $$(x - x') \vdots b$$. Mà $$1 \le x, x' \le b$$ nên suy ra $$x = x'$$, dẫn đến $$y = y'$$. Do vậy nhận xét được chứng minh.
  Theo nhận xét trên và kết hợp với $$a, b, c$$ đôi một nguyên tố cùng nhau nên với $$1 \le x \le b, 1 \le y \le a$$ thì $$c(ax + by) = acx + bcy$$ lập thành hệ thặng dư đầy đủ theo mô đun $$ab$$. Do đó với mọi số nguyên dương $$N > N_0$$, luôn tồn tại $$1 \le z_0 \le a, 1 \le y_0 \le b$$ sao cho $$acz_0 + bcy_0 \equiv N \pmod{ab}$$ hay tồn tại số nguyên $$x_0$$ sao cho $$acz_0 + bcy_0 + abx_0 = N$$.
  Lại có $$acz_0 + bcy_0 \le acb + bca = 2abc < N$$ nên ta có $$x_0 > 0$$. Vậy với mọi $$N > N_0$$ thì $$N$$ biểu diễn được dưới dạng $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương.

- **Bước 2:** Đặt $$B$$ là tập các số nguyên dương không biểu diễn được dưới dạng $$abx + bcy + caz$$ với $$x, y, z$$ là các số nguyên dương. Và $$A = \{1, 2, \dots, ab + bc + ca - 1\} \cup \{ab + bc + ca, ab + bc + ca + 1, \dots, 2abc\}$$. Dễ thấy $$\{1, 2, \dots, ab + bc + ca - 1\} \subset B$$.
  Đặt $$C = \{ab + bc + ca, ab + bc + ca + 1, \dots, 2abc\}$$. Ta cần tìm $$\lvert B \cap C \rvert$$.
  Với mỗi $$n \in C$$ ta xét hàm $$f(n) = 2abc + ab + bc + ca - n$$. Ta chứng minh

  $$n \in B \iff f(n) \notin B. \qquad (1)$$

  Với $$n \in B$$, theo chứng minh trên suy ra tồn tại các số nguyên $$1 \le y_0 \le b, 1 \le z_0 \le c$$ và $$x_0$$ sao cho $$n = abx_0 + bcy_0 + caz_0$$. Vì $$n \in B$$ nên $$x_0 \le 0$$. Khi đó

  $$f(n) = ab(1 - x_0) + bc(1 + a - y_0) + ca(1 + b - z_0) \notin B.$$

  Giả sử tồn tại $$n \notin B$$ để $$f(n) \notin B$$. Suy ra tồn tại các số nguyên dương $$x, y, z, x', y', z'$$ sao cho $$n = abx + bcy + caz$$ và $$f(n) = abx' + bcy' + caz'$$, hay

  $$2abc = (x + x' - 1)ab + (y + y' - 1)bc + (z + z' - 1)ca.$$

  Suy ra $$2abc \notin B$$, vô lí. Vậy $$(1)$$ được chứng minh.
  Từ chứng minh trên ta suy ra

  $$\lvert B \cap C \rvert = \frac{1}{2} \lvert C \rvert = \frac{2abc - ab - bc - ca + 1}{2}.$$

  Vậy số các số bướng bỉnh là:

  $$abc + \frac{ab + bc + ca - 1}{2}.$$

## 3. Một hướng tiếp cận khác: Hàm sinh

Trong phần này ta sẽ đưa ra một hướng tiếp cận khác cho trường hợp $$n = 2$$ của bài toán Frobenius. Với hướng tiếp cận này, khi mở rộng cho trường hợp $$n \ge 3$$ sẽ thu được những kết quả thú vị, đi xa hơn so với các tiếp cận truyền thống đã trình bày ở phần trước.

Với hai số nguyên dương nguyên tố cùng nhau $$a, b$$ và số tự nhiên $$n$$ ta đặt

$$p_{\{a,b\}}(n) = \left\lvert \left\{ (k, l) \in \mathbb{Z}^2 \mid k, l \ge 0;\ ak + bl = n \right\} \right\rvert.$$

Ta xét tích của hai cấp số nhân

$$\frac{1}{1 - z^a} \cdot \frac{1}{1 - z^b} = (1 + z^a + z^{2a} + \dots)(1 + z^b + z^{2b} + \dots).$$

Nếu ta nhân tất cả các thừa số ta sẽ được chuỗi của các lũy thừa là tổ hợp tuyến tính (với hệ số tự nhiên) của $$a$$ và $$b$$. Và $$z^n$$ sẽ có hệ số đúng bằng $$p_{\{a,b\}}(n)$$. Vì vậy

$$\frac{1}{1 - z^a} \cdot \frac{1}{1 - z^b} = \sum_{k, l \ge 0} z^{ka} \cdot z^{lb} = \sum_{n=0}^{\infty} p_{\{a,b\}}(n) z^n.$$

Như vậy hàm số này là *hàm sinh* của dãy $$p_{\{a,b\}}(n)$$. Ý tưởng bây giờ ta sẽ đi nghiên cứu tính chất của hàm số ở vế trái.

Ta muốn tìm công thức đẹp cho $$p_{\{a,b\}}(n)$$ bằng cách xem xét kỹ lưỡng hơn hàm số ở vế trái. Để dễ tính toán hơn ta sẽ tìm hệ số tự do của một dãy liên quan, cụ thể, $$p_{\{a,b\}}(n)$$ là số hạng tự do của

$$f(z) = \frac{1}{(1 - z^a)(1 - z^b)z^n} = \sum_{k=0}^{\infty} p_{\{a,b\}}(k) z^{k-n}.$$

Chuỗi cuối cùng này không phải là chuỗi lũy thừa, vì nó có chứa những số hạng với số mũ âm. Chuỗi này được gọi là *chuỗi Laurent*, theo tên của Pierre Alphonse Laurent (1813–1854). Đối với chuỗi lũy thừa, để tính số hạng tự do ta chỉ cần thay $$z = 0$$ vào. Nhưng với chuỗi có lũy thừa âm thì việc thay $$z = 0$$ vào là không được phép. Để xử lý tình huống này, ta sẽ loại đi tất cả các số hạng với số mũ âm để được chuỗi lũy thừa. Số hạng tự do của nó (cũng là số hạng tự do của chuỗi ban đầu) sẽ được tính bằng cách thay $$z = 0$$ vào.

Để tính số hạng tự do này, ta sẽ khai triển $$f$$ thành các phân số sơ cấp. Để hiểu rõ cách phân tích một phân số thành các phân số sơ cấp, trước hết ta bắt đầu từ trường hợp 1 chiều. Ký hiệu là căn nguyên thủy bậc $$a$$ của đơn vị

$$\xi_a = \cos \frac{2\pi}{a} + i \sin \frac{2\pi}{a},$$

thì $$1, \xi_a, \xi_a^2, \dots, \xi_a^{a-1}$$ là tất cả các căn bậc $$a$$ của đơn vị.

Trước hết ta tìm phân tích sơ cấp cho $$\frac{1}{1 - z^a}$$. Vì cực của hàm số này nằm tại các điểm căn bậc $$a$$ của đơn vị, do đó

$$\frac{1}{1 - z^a} = \sum_{k=0}^{a-1} \frac{C_k}{z - \xi_a^k}.$$

Các hệ số $$C_k$$ có thể tính theo công thức

$$C_k = \lim_{z \to \xi_a^k} (z - \xi_a^k) \frac{1}{1 - z^a} = \lim_{z \to \xi_a^k} \frac{1}{-a z^{a-1}} = -\frac{\xi_a^k}{a},$$

trong đó ta đã sử dụng quy tắc L’Hôpital. Như vậy ta có khai triển

$$\frac{1}{1 - z^a} = -\frac{1}{a} \sum_{k=0}^{a-1} \frac{\xi_a^k}{z - \xi_a^k}.$$

Trở lại với bài toán của chúng ta, các cực của $$f$$ nằm ở điểm $$z = 0$$ với bậc $$n$$, tại $$z = 1$$ với bậc 2 và tại các căn đơn vị bậc $$a$$ và bậc $$b$$ khác $$1$$ với bậc 1 vì $$a, b$$ nguyên tố cùng nhau. Do đó, khai triển của $$f$$ thành tổng các phân số sơ cấp sẽ có dạng

$$f = \frac{A_1}{z} + \frac{A_2}{z^2} + \dots + \frac{A_n}{z^n} + \frac{B_1}{z - 1} + \frac{B_2}{(z - 1)^2} + \sum_{k=1}^{a-1} \frac{C_k}{z - \xi_a^k} + \sum_{j=1}^{b-1} \frac{D_j}{z - \xi_b^j}. \qquad (1)$$

Bằng phương pháp gần giống như ở trên, ta có thể tính được

$$C_k = -\frac{1}{a(1 - \xi_a^{kb})\xi_a^{k(n-1)}}, \quad D_j = -\frac{1}{b(1 - \xi_b^{ja})\xi_b^{j(n-1)}}. \qquad (2)$$

Để tính $$B_2$$, ta nhân cả hai vế của (1) cho $$(z - 1)^2$$ và tính giới hạn khi $$z \to 1$$ để thu được

$$B_2 = \lim_{z \to 1} \frac{(z - 1)^2}{(1 - z^a)(1 - z^b)z^n} = \frac{1}{ab},$$

bằng cách sử dụng quy tắc L’Hôpital 2 lần. Với số hạng $$B_1$$, ta tính

$$B_1 = \lim_{z \to 1} (z - 1) \left\{ \frac{z - 1}{(1 - z^a)(1 - z^b)z^n} - \frac{1}{ab(z - 1)} \right\} = \frac{1}{ab} - \frac{1}{2a} - \frac{1}{2b} - \frac{n}{ab},$$

với việc áp dụng quy tắc L’Hôpital một lần nữa.

Ta không cần tính các hệ số $$A_1, A_2, \dots, A_n$$ vì chúng chỉ đóng góp các số hạng với số mũ âm mà ta có thể bỏ qua; các số hạng này không đóng góp cho số hạng tự do của $$f$$. Vì ta đã có tất cả các hệ số khác, số hạng tự do của $$f$$, như ta đã nói ở trên, chính là giá trị của hàm số sau tính tại điểm $$0$$:

$$p_{\{a,b\}}(n) = \left. \left\{ \frac{B_1}{z - 1} + \frac{B_2}{(z - 1)^2} + \sum_{k=1}^{a-1} \frac{C_k}{z - \xi_a^k} + \sum_{j=1}^{b-1} \frac{D_j}{z - \xi_b^j} \right\} \right\rvert_{z=0} = -B_1 + B_2 - \sum_{k=1}^{a-1} \frac{C_k}{\xi_a^k} - \sum_{j=1}^{b-1} \frac{D_j}{\xi_b^j}.$$

Từ đó

$$p_{\{a,b\}}(n) = \frac{1}{2a} + \frac{1}{2b} + \frac{n}{ab} + \frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^{kb})\xi_a^{kn}} + \frac{1}{b} \sum_{j=1}^{b-1} \frac{1}{(1 - \xi_b^{ja})\xi_b^{jn}}. \qquad (3)$$

Bây giờ ta tìm cách đơn giản các tổng trong (3) để được một công thức thuận tiện hơn.

Ta nghiên cứu trường hợp đặc biệt $$b = 1$$. Trường hợp này có thể tính dễ dàng vì $$p_{\{a,1\}}(n)$$ sẽ tính số điểm nguyên trong một đoạn:

$$p_{\{a,1\}}(n) = \lvert \{(k, l) \in \mathbb{Z}^2 : k, l \ge 0,\ ak + l = n\} \rvert = \left\lvert \left\{ k \in \mathbb{Z} : 0 \le k \le \frac{n}{a} \right\} \right\rvert = \left\lfloor \frac{n}{a} \right\rfloor + 1,$$

trong đó $$\lfloor x \rfloor$$ ký hiệu phần nguyên của số thực $$x$$. Thay $$b = 1$$ vào (3), ta được

$$\frac{1}{2a} + \frac{1}{2} + \frac{n}{a} + \frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^k)\xi_a^{kn}} = p_{\{a,1\}}(n) = \left\lfloor \frac{n}{a} \right\rfloor + 1.$$

Từ đó

$$\frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^k)\xi_a^{kn}} = -\left\{ \frac{n}{a} \right\} + \frac{1}{2} - \frac{1}{2a}. \qquad (4)$$

Trong đó $$\{x\}$$ là phần lẻ của số thực $$x$$. Ta có thể chứng minh được rằng

$$\frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^{kb})\xi_a^{kn}} = \frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^k)\xi_a^{b^{-1} kn}}, \qquad (5)$$

trong đó $$b^{-1}$$ là số nguyên sao cho $$b^{-1} \cdot b \equiv 1 \pmod{a}$$. Từ (4) và (5) suy ra

$$\frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^{kb})\xi_a^{kn}} = -\left\{ \frac{b^{-1} n}{a} \right\} + \frac{1}{2} - \frac{1}{2a}. \qquad (6)$$

Bây giờ thay (6) và một công thức tương tự vào (3), ta được một công thức đẹp do **Tiberiu Popoviciu** (1906–1975) tìm ra.

**Định lý (Popoviciu).** *Nếu $$a$$ và $$b$$ là các số nguyên dương nguyên tố cùng nhau thì*

$$p_{\{a,b\}}(n) = \frac{n}{ab} - \left\{ \frac{b^{-1} n}{a} \right\} - \left\{ \frac{a^{-1} n}{b} \right\} + 1,$$

*trong đó $$b^{-1} \cdot b \equiv 1 \pmod{a}$$ và $$a^{-1} \cdot a \equiv 1 \pmod{b}$$.*

Từ định lý Popoviciu, dễ dàng chứng minh được bổ đề sau.

**Bổ đề.** *Nếu $$a$$ và $$b$$ là các số nguyên dương nguyên tố cùng nhau, $$n \in [1; ab - 1]$$ và không phải là bội số của $$a$$ hoặc $$b$$, khi đó*

$$p_{\{a, b\}}(n) + p_{\{a, b\}}(ab - n) = 1.$$

*Chứng minh.* Ta có

$$\begin{aligned}
p_{\{a,b\}}(ab - n) &= \frac{ab - n}{ab} - \left\{ \frac{b^{-1}(ab - n)}{a} \right\} - \left\{ \frac{a^{-1}(ab - n)}{b} \right\} + 1 \\
&= 2 - \frac{n}{ab} - \left\{ \frac{-b^{-1}n}{a} \right\} - \left\{ \frac{-a^{-1}n}{b} \right\} \\
&= -\frac{n}{ab} + \left\{ \frac{b^{-1}n}{a} \right\} + \left\{ \frac{a^{-1}n}{b} \right\} = 1 - p_{\{a,b\}}(n).
\end{aligned}$$

Ở đây ta đã sử dụng tính chất $$\{-x\} = 1 - \{x\}$$ với $$x$$ không nguyên.

Từ bổ đề này, ta dễ dàng chứng minh được định lý **Sylvester** ở phần trước với một cách tiếp cận khác. Hơn nữa, ta còn làm được hơn thế: mọi số tự nhiên nhỏ hơn $$ab$$ nếu biểu diễn được dưới dạng $$ax + by$$ với $$x, y$$ tự nhiên thì biểu diễn đó là duy nhất.

## 4. Bài toán Frobenius cho $$n \ge 3$$

Quay trở lại với bài toán Frobenius ở dạng tổng quát, ta thấy rằng, với kết quả của định lý **Sylvester**, trường hợp $$n = 2$$ đã được giải quyết trọn vẹn, và ta có công thức $$g(a, b) = ab - a - b$$. Chính định lý đẹp đẽ này đã khiến cho các nhà toán học hướng sự chú ý của mình đến việc tìm công thức cho hàm $$g(a_1, a_2, \dots, a_n)$$ với $$n > 2$$. Tuy nhiên tính đến nay thì các kết quả về hướng này còn xa mới đến được sự hoàn hảo. Ngoại trừ hai kết quả đẹp đẽ dành cho trường hợp “$$n = 2.5$$” ở trên (bài IMO 1983 và VMO 2015), những gì thu được là khá khiêm tốn.

1. Định lý Schur khẳng định rằng với điều kiện $$(a_1, a_2, \dots, a_n) = 1$$ thì số Frobenius tồn tại.
2. Với $$n = 3$$, ta có định lý Davidson đánh giá chặn dưới cho $$g(a, b, c)$$:

   $$g(a, b, c) \ge \sqrt{3abc} - a - b - c.$$

3. Với $$n$$ bất kỳ, tìm ra được công thức hàm $$g$$ cho các cấp số cộng, cấp số nhân, ngoài ra là một số đánh giá chặn trên, chặn dưới.
4. Hướng sử dụng hàm sinh khi $$n = 3$$ cho ta công thức sau

   $$\begin{aligned}
   p_{\{a,b,c\}}(n) &= \frac{n^2}{abc} + \frac{n}{2}\left(\frac{1}{ab} + \frac{1}{ac} + \frac{1}{bc}\right) + \frac{1}{12}\left(\frac{3}{a} + \frac{3}{b} + \frac{3}{c} + \frac{a}{bc} + \frac{b}{ca} + \frac{c}{ab}\right) \\
   &\quad + \frac{1}{a} \sum_{k=1}^{a-1} \frac{1}{(1 - \xi_a^{kb})(1 - \xi_a^{kc})\xi_a^{kn}} + \frac{1}{b} \sum_{k=1}^{b-1} \frac{1}{(1 - \xi_b^{ka})(1 - \xi_b^{kc})\xi_b^{kn}} \\
   &\quad + \frac{1}{c} \sum_{k=1}^{c-1} \frac{1}{(1 - \xi_c^{ka})(1 - \xi_c^{kb})\xi_c^{kn}}.
   \end{aligned}$$

Như vậy với $$n > 2$$ và các $$a_i$$ bất kỳ thì tính tới nay chưa tìm được công thức tường minh cho hàm $$g(a_1, a_2, \dots, a_n)$$ và có vẻ hướng đi này không khả thi.

Trong khi đó, với một số lượng đồng xu cố định, tồn tại thuật toán để tính số Frobenius trong thời gian đa thức (tính theo logarithm của giá trị tiền xu có trong dữ liệu vào). Hiện chưa có thuật toán thời gian đa thức theo số đồng xu, và bài toán tổng quát khi giá trị đồng xu là lớn tùy ý là bài toán NP-khó.

Hiện nay xu hướng nghiên cứu về bài toán Frobenius vẫn chia làm hai nhánh, nhánh công thức và nhánh thuật toán, trong đó nhánh thứ hai có tốc độ tiến triển tốt hơn hẳn.

Bài toán Frobenius có nhiều ứng dụng thú vị trong đời sống, ví dụ như bài toán McNuggets sau đây do Henri Picciotto đưa ra vào năm 1980 khi ngồi ăn tối với con trai tại nhà hàng McDonald’s. Các hộp bánh của McDonald’s được thiết kế có 6, 9 hoặc 20 miếng bánh. Hỏi có thể mua được số lượng miếng bánh bao nhiêu mà chỉ dùng các hộp chẵn. Định lý Schur khẳng định rằng số các số không mua được là hữu hạn và danh sách đó là: 1, 2, 3, 4, 5, 7, 8, 10, 11, 13, 14, 16, 17, 19, 22, 23, 25, 28, 31, 34, 37, và 43. Như thế 43 là số lớn nhất không biểu diễn được dưới dạng $$6x + 9y + 20z$$ với $$x, y, z$$ nguyên không âm.

Tác giả thứ nhất của bài báo cũng lại vừa có một duyên nợ với bài toán, lần này ở khía cạnh ứng dụng. Trong chuyến đi giảng bài ở Saudi Arabia vừa qua, tác giả được phát một cơ số khá nhiều các phiếu ăn trị giá 16SR và 23SR. Giá tiền các bữa ăn có dao động từ 16SR đến 50SR. Và tác giả đã phải nhiều lần vận dụng bài toán Frobenius để có những cách chọn lựa món ăn phù hợp nhất (chỉ phải trả thêm hoặc bỏ phí 1, 2SR).

Cũng là ít có những bài toán đang được nghiên cứu mạnh mẽ lại có những ứng dụng hết sức gần gũi như vậy.

## 5. Ghi chú và Chỉ dẫn lịch sử

1. Bài toán Frobenius được đặt theo tên của nhà toán học Georg Frobenius, người đã nêu ra bài toán này trong bài giảng của mình. Phần 1 của định lý Sylvester là một kết quả dân gian kinh điển mà chúng ta thường gộp chung luôn vào định lý Sylvester. Thật ra, trong bài báo của mình, Sylvester chỉ chứng minh phần 2 của định lý.
2. Bài toán Diophant tuyến tính của Frobenius không nên nhầm lẫn với bài toán tem thư. Bài toán tem thư đặt vấn đề tương tự nhưng có thêm điều kiện về số lượng tem thư: Cho số nguyên dương $$m$$ và tập $$V$$ các số nguyên dương, tìm số nguyên dương $$z$$ nhỏ nhất không biểu diễn được dưới dạng tổng $$v_1 + v_2 + \dots + v_k$$ của $$k \le m$$ số (không nhất thiết phân biệt) thuộc $$V$$.
3. Định lý Bézout là định lý khẳng định rằng nếu $$a, b$$ là các số nguyên dương nguyên tố cùng nhau thì tồn tại các số nguyên $$x, y$$ sao cho $$ax + by = 1$$. Có thuật toán hiệu quả để tìm các số $$x, y$$, được gọi là thuật toán Euclide mở rộng. Thuật toán Euclide mở rộng có rất nhiều ứng dụng trong lý thuyết mật mã, lý thuyết phục hồi số hữu tỷ.
4. Lý thuyết hàm sinh có một lịch sử và truyền thống lâu đời. Ở đây ta chỉ sử dụng chúng như một công cụ. Những độc giả muốn nghiên cứu sâu hơn về hàm sinh và các ứng dụng kỳ ảo của chúng có thể tìm hiểu ở cuốn *Generatingfunctionology* của Herb Wilf và cuốn *Combinatorial Problems and Exercises* của László Lovász.
5. Như ta đã thấy, trường hợp $$n \ge 3$$ khó hơn nhiều so với trường hợp $$n = 2$$. Tài liệu về bài toán Frobenius là rất nhiều và vẫn tiếp tục được bổ sung những công trình mới. Hiện nay có hơn 40 bài toán mở về vấn đề này. Xem thêm ở [4].

## Tài liệu tham khảo

1. James J. Sylvester, *On Subvariants, i.e. Semi-Invariants to Binary Quantics of an Unlimited Order*, American Journal of Mathematics 5 (1882), 79–136.
2. J. J. Sylvester, *Mathematical questions with their solutions*, Educational Times 41 (1884), 21.
3. P. Erdős and E. L. Graham, *On a linear diophantine problem of Frobenius*, Acta Arithmetica (1972), 399–408.
4. *The Coin-Exchange Problem of Frobenius*, Internet resource, `www.springer.com/cda/.../9780387291390-c1.pdf`.
5. J. L. Ramírez Alfonsín, *Complexity of the Frobenius problem*, Combinatorica, 16(1):143–147, March 1996.
6. J. L. Ramírez Alfonsín, *The Diophantine Frobenius Problem*, Oxford Lecture Series in Mathematics and its Applications, No. 30, Oxford University Press, 2005.
7. Trần Nam Dũng, *Tư duy thuật toán và tư duy công thức*, Kỷ yếu Gặp gỡ Toán học 2014.
8. Trần Nam Dũng, *Số học qua các định lý và các bài toán*, Tài liệu Internet.
9. Lưu Bá Thắng, *Số Frobenius cho 3 phần tử*, Thông tin toán học, Tập 17 số 4, 12/2013.
