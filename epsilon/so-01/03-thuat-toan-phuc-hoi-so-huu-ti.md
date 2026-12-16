---
layout: epsilon_article
issue_slug: "so-01"
slug: "03-thuat-toan-phuc-hoi-so-huu-ti"
section: "Thuật toán & Số học"
title: "Thuật toán phục hồi số hữu tỉ"
author: "Nguyễn Hùng Sơn (University of Warsaw)"
pages: "21–30"
year: 2015
lang: vi
permalink: /epsilon/so-01/thuat-toan-phuc-hoi-so-huu-ti/
---

## 1. Mở đầu

Cách đây không lâu tôi có đố các bạn trẻ một bài toán đố nhỏ, nhưng mang tính thực tế, như sau:

Một vị giáo sư toán-tin rất cẩn thận nhưng đãng trí. Cách đây vài hôm ngân hàng gửi ông một bức thư thông báo mật khẩu của thẻ tín dụng. Mật khẩu là một số có 6 chữ số: $$\overline{abcdef}$$. Ông không muốn giữ lại bức thư vì sợ nó có thể lọt vào tay kẻ gian. Vì vậy ông đã dùng 1 chiếc máy tính xách tay đơn giản (gồm 4 phép tính $$+, -$$, $$\times$$, $$\div$$ và 10 chữ số) để tính tỉ số $$\overline{abc} \div \overline{def}$$. Ông đã nhận được kết quả gần đúng là $$0{,}195323246$$ và ghi nhớ lại lên một tờ giấy.

Làm thế nào để vị giáo sư có thể tìm lại được mật khẩu trong thời gian ngắn nhất nếu ông chỉ có trong tay chiếc máy tính xách tay đơn giản và mật khẩu là gì?

Thực ra bài toán này liên quan đến một số ứng dụng của thuật toán Euclid và lý thuyết về phân số chuỗi trong số học. Sau đây chúng ta sẽ lần lượt tìm hiểu các lý thuyết liên quan, lời giải của bài toán trên, và thử làm các bài tập tương tự.

## 2. Thuật toán Euclid

Đây là một trong các phương pháp tìm ước số chung lớn nhất $$\text{ƯSCLN}(a, b)$$ của hai số tự nhiên. Khoảng 300 năm trước Công Nguyên, Euclid – nhà toán học cổ người Hy lạp – đã mô tả thuật toán này trong cuốn "Cơ sở" (*Elements*).

Ý tưởng chính của thuật toán này là:

> *Nếu $$k, r$$ là hai số nguyên sao cho $$a = kb + r$$ thì:*
>
> $$\text{ƯSCLN}(a, b) = \text{ƯSCLN}(r, b).$$

Trong thuật toán Euclid, ta sẽ chọn $$k$$ là phần nguyên của phép chia $$a$$ cho $$b$$ ($$k = \lfloor a/b \rfloor$$), còn $$r$$ là phần dư khi chia $$a$$ cho $$b$$ ($$r = a - \lfloor a/b \rfloor \cdot b$$). Thuật toán này được mô tả dạng biểu đồ ở Hình 3.1. Ví dụ nếu muốn tìm $$\text{ƯSCLN}$$ của 2 số $$324$$ và $$918$$ thì các bước của thuật toán sẽ như sau:

| STT | $$a$$ | $$b$$ | $$\lfloor a/b \rfloor$$ | $$r = a \bmod b$$ | $$d$$ |
| :---: | ---: | ---: | :---: | ---: | :---: |
| 1. | 324 | 918 | 0 | 576 | |
| 2. | 918 | 324 | 2 | 270 | |
| 3. | 324 | 270 | 1 | 54 | |
| 4. | 270 | 54 | 5 | 0 | |
| 5. | 54 | 0 | | | **54** |

![Hình 3.1: Thuật toán Euclid để tìm ước số chung lớn nhất của hai số tự nhiên a, b.](/public/epsilon/so-01/figures/hinh-3-1-euclid-gcd.svg)

*Hình 3.1: Thuật toán Euclid để tìm ước số chung lớn nhất của hai số tự nhiên $$a, b$$.*

## 3. Liên phân số

Liên phân số hữu hạn là một biểu thức có dạng:

$$a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{\cdots + \cfrac{1}{a_n}}}}$$

trong đó $$a_0 \in \mathbb{Z}$$, $$a_1, \ldots, a_n$$ là các số nguyên dương và $$a_n > 1$$. Liên phân số trên được ký hiệu là $$[a_0 : a_1, a_2, \ldots, a_n]$$, trong đó $$n$$ chính là độ dài của liên phân số.

Như ta đã biết mọi số hữu tỉ đều có thể được viết dưới dạng $$\frac{a}{b}$$, trong đó $$a \in \mathbb{Z}$$ là số nguyên còn $$b \in \mathbb{N} - \{0\}$$ là số nguyên dương. Một phân số có thể chuyển thành liên phân số theo phương pháp lặp đi lặp lại 2 bước (1) và (2) sau đây: (1) tách ra phần nguyên, (2) nghịch đảo phần phân số.

Ví dụ phân số $$\frac{1517}{1073}$$ có thể chuyển thành liên phân số như sau:

$$\frac{1517}{1073} = 1 + \frac{444}{1073} = 1 + \cfrac{1}{\frac{1073}{444}} = 1 + \cfrac{1}{2 + \frac{185}{444}} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \frac{74}{185}}} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2 + \frac{37}{74}}}} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2}}}}.$$

Như vậy ta đã chuyển $$\frac{1517}{1073}$$ thành liên phân số $$[1 : 2, 2, 2, 2, 2]$$.

Bạn đọc tinh ý có thể thấy nhiều điểm tương tự giữa phương pháp tìm liên phân số và thuật toán Euclid. Thực vậy, nếu ta áp dụng thuật toán Euclid cho hai số $$1517$$ và $$1073$$ thì quá trình tính toán sẽ như sau:

| STT | $$a$$ | $$b$$ | $$\lfloor a/b \rfloor$$ | $$r = a \bmod b$$ | $$d$$ |
| :---: | ---: | ---: | :---: | ---: | :---: |
| 1. | 1517 | 1073 | 1 | 444 | |
| 2. | 1073 | 444 | 2 | 185 | |
| 3. | 444 | 185 | 2 | 74 | |
| 4. | 185 | 74 | 2 | 37 | |
| 5. | 74 | 37 | 2 | 0 | |
| 6. | 37 | 0 | | | **37** |

Dễ dàng nhận ra sự trùng hợp giữa liên phân số $$[1 : 2, 2, 2, 2, 2]$$ và cột $$\lfloor a/b \rfloor$$ của thuật toán Euclid. Như vậy nếu áp dụng thuật toán Euclid cho $$a$$ và $$b$$, nhưng trong mỗi bước ta viết ra giá trị của $$\lfloor a/b \rfloor$$ thì ta sẽ được khai triển của phân số $$\frac{a}{b}$$ thành dạng liên phân số.

![Hình 3.2: Thuật toán Euclid tìm liên phân số cho phân số a/b (trái) và cho số thực x trong R (phải).](/public/epsilon/so-01/figures/hinh-3-2-euclid-lien-phan-so.svg)

*Hình 3.2: Thuật toán Euclid tìm liên phân số cho phân số $$\frac{a}{b}$$ (trái) và cho số thực $$x \in \mathbb{R}$$ (phải).*

Thuật toán trên được mô tả ở Hình 3.2.a (trái). Dựa vào thuật toán đó ta có thể chứng minh định lý sau:

> *Mọi số hữu tỉ đều có thể khai triển dưới dạng một liên phân số hữu hạn $$[a_0 : a_1, a_2, \ldots, a_n]$$, ở đây $$a_0$$ là phần nguyên của số hữu tỉ đã cho.*

Liên phân số đã được các nhà toán học như Rafael Bombelli (1572), Pietro Cataldi (1613), Daniel Schwenter (1625), Wallis (1695) hoặc nhà thiên văn học Christian Huygens (1698) biết đến từ thế kỷ XVI và XVII.

Tuy nhiên phải đến thế kỷ XVIII nhà toán học Leonhard Euler (1707–1783) mới bắt đầu nghiên cứu một cách hệ thống liên phân số. Euler không chỉ đưa ra thuật toán mà còn tìm ra rất nhiều liên phân số.

Thực ra thuật toán của Euler là trường hợp tổng quát của thuật toán chuyển số hữu tỉ thành liên phân số. Nó có thể áp dụng cho một số thực $$x$$ bất kỳ (xem Hình 3.2.b (phải)). Áp dụng thuật toán này cho $$x = \sqrt{2}$$ ta sẽ có:

$$\sqrt{2} = 1 + \sqrt{2} - 1 = 1 + \frac{1}{\sqrt{2} + 1} = 1 + \cfrac{1}{2 + \sqrt{2} - 1} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \sqrt{2} - 1}} = \cdots = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2 + \cdots}}}.$$

Như vậy số $$\sqrt{2}$$ có thể biểu diễn dưới dạng liên phân số vô hạn tuần hoàn $$= [1 : 2, 2, 2, \ldots] = [1 : \overline{2}]$$.

Euler đã phát hiện ra rằng nếu một số có thể biểu diễn dưới dạng liên phân số vô hạn tuần hoàn (từ một vị trí nào đó) thì số đó phải có dạng $$a + b\sqrt{c}$$, $$a, b, c \in \mathbb{Q}$$ (hay còn gọi là số đại số bậc hai). Ví dụ tỉ lệ vàng $$\varphi = \frac{\sqrt{5} - 1}{2}$$ có thể biểu diễn ở dạng liên phân số gồm toàn số $$1$$ (xem bài tập 2).

Hoặc nếu $$x = [2 : 2, 2, 2, \ldots] = [2 : \overline{2}]$$, thì ta có $$x = 2 + \frac{1}{x}$$ từ đó suy ra $$x = 1 + \sqrt{2}$$. Nhưng phải 20 năm sau định lý đảo mới được chứng minh bởi Lagrange (1768):

> *Mọi số đại số bậc 2 đều có thể khai triển thành liên phân số tuần hoàn (bắt đầu từ một vị trí nào đó).*

Chúng ta vừa nhận ra rằng khai triển liên phân số của các số hữu tỉ và cả các số vô tỉ trông có vẻ như tiện lợi hơn khai triển thập phân. Một câu hỏi có tính triết lý và lịch sử được đặt ra là: tại sao trong trường phổ thông chúng ta sử dụng số thập phân nhưng lại không dùng liên phân số? Câu trả lời có lẽ là do phép cộng và nhân các liên phân số không hề dễ dàng gì. Mà cũng có thể thiếu các phương pháp (thiếu các thuật toán hữu hiệu) là do các nhà toán học (tin học) chưa tìm kĩ. Ta chỉ có thể kết luận rằng hình ảnh của toán học ngày nay không phải là duy nhất, và nó hoàn toàn đã có thể chuyển sang hướng khác.

## 4. Phục hồi số hữu tỉ

### 4.1. Ví dụ minh họa

Chúng ta hãy quay lại bài toán ban đầu. Vị giáo sư có thể kiểm tra tất cả các phân số dạng $$\overline{abc} \div \overline{def}$$ cho đến khi tìm được phân số có giá trị như yêu cầu. Tuy nhiên phương pháp này không hiệu quả vì mất quá nhiều thời gian.

Trước hết chúng ta có thể chú ý rằng nếu $$\frac{p}{q}$$ và $$\frac{r}{s}$$ là hai phân số có tử số và mẫu số đều là các số có ba chữ số và hai phân số đó giống nhau ít nhất là đến chữ số thứ 6 sau dấu phẩy thì $$\left\lvert\frac{p}{q} - \frac{r}{s}\right\rvert < 10^{-6}$$. Từ đó suy ra

$$\lvert ps - qr\rvert \leqslant qs \cdot 10^{-6} < 10^3 \cdot 10^3 \cdot 10^{-6} = 1.$$

Vì $$p, s, q, r$$ là các số nguyên và $$0 \leqslant \lvert ps - qr\rvert < 1$$, từ đó suy ra $$ps - qr = 0$$. Điều này tương đương với $$\frac{p}{q} = \frac{r}{s}$$.

Phương pháp hiệu quả hơn chính là khai triển số $$x = 0{,}195323246$$ thành dạng liên phân số $$x = [a_0 : a_1, a_2, \ldots]$$.

Nếu đặt $$x_n = [a_0 : a_1, \ldots, a_n]$$ là liên phân số dùng $$n$$ số hạng đầu tiên của liên phân số $$x = [a_0 : a_1, a_2, \ldots]$$, ta sẽ thấy $$x_n$$ là xấp xỉ của $$x$$ và $$n$$ càng lớn thì $$x_n$$ càng có giá trị gần $$x$$. Vì vậy ta sẽ sử dụng thuật toán trên cho đến khi được một liên phân số gần giống với phân số cần tìm.

Sử dụng thuật toán ở Hình 3.2.b (phải) ta lần lượt có:

| Hệ số | Phần dư $$r$$ | Xấp xỉ $$x_n$$ |
| :--- | :--- | :--- |
| $$a_0 = 0$$ | $$r = 0{,}195323246$$ | $$x_0 = 0$$ |
| $$a_1 = 5$$ | $$r = 0{,}119718315$$ | $$x_1 = \dfrac{1}{5}$$ |
| $$a_2 = 8$$ | $$r = 0{,}352940538$$ | $$x_2 = \dfrac{1}{5 + \frac{1}{8}} = \dfrac{8}{41}$$ |
| $$a_3 = 2$$ | $$r = 0{,}833338458$$ | $$x_3 = \dfrac{1}{5 + \frac{1}{8 + \frac{1}{2}}} = \dfrac{17}{87}$$ |
| $$a_4 = 1$$ | $$r = 0{,}199992620$$ | $$x_4 = \dfrac{1}{5 + \frac{1}{8 + \frac{1}{2 + \frac{1}{1}}}} = \dfrac{25}{128}$$ |
| $$a_5 = 5$$ | $$r = 0{,}000184506$$ | $$x_5 = \dfrac{1}{5 + \frac{1}{8 + \frac{1}{2 + \frac{1}{1 + \frac{1}{5}}}}} = \dfrac{142}{727}$$ |

Kiểm tra lại ta thấy rằng $$\frac{142}{727} = 0.195323246\ldots$$ Vậy mã số vị giáo sư cần tìm là **142727**.

### 4.2. Trường hợp tổng quát

Để tổng quát hóa bài toán trên chúng ta xét vấn đề sau đây:

**VẤN ĐỀ PHỤC HỒI SỐ HỮU TỈ:** *Cho hai số nguyên dương $$K, M$$ hãy tìm hai số nguyên dương $$u, v$$ sao cho:*

$$\begin{aligned}
\text{DK1}: &\quad 0 \leqslant u, v < N && (N \text{ là số nguyên dương cho trước}) \tag{1} \\
\text{DK2}: &\quad \left\lvert \frac{u}{v} - \frac{K}{M} \right\rvert \leqslant \frac{1}{M} && \left(2 \text{ phân số } \frac{u}{v}, \frac{K}{M} \text{ gần bằng nhau}\right) \tag{2}
\end{aligned}$$

Paul Wang đã nghiên cứu vấn đề phục hồi số hữu tỉ trong trường hợp $$N = \sqrt{\frac{M}{2}}$$. Với lựa chọn này ta có thể chứng minh rằng nếu tồn tại lời giải cho vấn đề phục hồi số hữu tỉ thì lời giải này là duy nhất.

Thực vậy, giả sử tồn tại 2 lời giải $$(u_1, v_1)$$ và $$(u_2, v_2)$$ thỏa mãn các điều kiện $$(1)$$ và $$(2)$$. Ta có:

$$\left\lvert \frac{u_1}{v_1} - \frac{u_2}{v_2} \right\rvert \leqslant \left\lvert \frac{u_1}{v_1} - \frac{K}{M} \right\rvert + \left\lvert \frac{u_2}{v_2} - \frac{K}{M} \right\rvert \leqslant \frac{2}{M},$$

từ đó suy ra

$$\lvert u_1 v_2 - u_2 v_1\rvert \leqslant \frac{2v_1 v_2}{M} < \frac{2N^2}{M}.$$

Trong trường hợp $$N = \sqrt{\frac{M}{2}}$$, ta có $$\lvert u_1 v_2 - u_2 v_1\rvert < 1$$. Ngoài ra, do $$\lvert u_1 v_2 - u_2 v_1\rvert$$ là số nguyên nên ta suy ra rằng $$u_1 v_2 - u_2 v_1 = 0$$ hay $$\frac{u_1}{v_1} = \frac{u_2}{v_2}$$. Hơn nữa, từ điều kiện $$(2)$$ suy ra

$$\lvert Mu - Kv\rvert \leqslant v < N \iff -N < r = Mu - Kv < N.$$

Từ đó suy ra nếu hai phân số $$\frac{u}{v}, \frac{K}{M}$$ gần bằng nhau thì tồn tại một số nguyên $$r$$ sao cho $$\lvert r\rvert < N$$ và $$r \equiv Kv \pmod M$$. Lúc đó $$K$$ được gọi là đồng dư với phân số $$\frac{r}{v}$$ modulo $$M$$ và được ký hiệu là $$\frac{r}{v} \equiv K \pmod M$$. Như vậy vấn đề phục hồi số hữu tỉ có thể phát biểu một cách tương đương như sau:

**VẤN ĐỀ PHỤC HỒI SỐ HỮU TỈ (biến thể):** *Cho trước hai số nguyên dương $$K, M$$, hãy tìm cặp số nguyên $$(r, v)$$ thỏa mãn đồng thời hai điều kiện sau đây:*

$$\begin{aligned}
\text{DK3}: &\quad 0 \leqslant \lvert r\rvert < \sqrt{M/2} \text{ và } 0 < v < \sqrt{M/2} \tag{3} \\
\text{DK4}: &\quad r \equiv Kv \pmod M \tag{4}
\end{aligned}$$

![Hình 3.3: Thuật toán phục hồi số hữu tỉ RATCONVERT.](/public/epsilon/so-01/figures/hinh-3-3-ratconvert.svg)

*Hình 3.3: Thuật toán phục hồi số hữu tỉ RATCONVERT.*

Dễ thấy rằng nếu tồn tại cặp số $$(r, v)$$ thỏa mãn hai điều kiện $$(3)$$ và $$(4)$$ thì cặp số $$(u, v)$$, trong đó $$u = \frac{Kv - r}{M}$$ cũng sẽ thỏa mãn cả hai điều kiện $$(1)$$ và $$(2)$$.

P. Wang (1981) còn đã đề xuất một thuật toán giải quyết vấn đề phục hồi số hữu tỉ trong trường hợp lời giải tồn tại. Thuật toán này dựa vào ý tưởng của thuật toán Euclid và được mang tên **RATCONVERT** (xem Hình 3.3).

Bảng 1.1 được trình bày dưới đây minh họa thuật toán RATCONVERT qua ví dụ ở mục 1.

| Lượt | Bắt đầu | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$Q$$ | | 5 | 8 | 2 | 1 | 5 | |
| $$r_1$$ | 1000000000 | 195323246 | 23383770 | 8253086 | 6877598 | 1375488 | Xuất $$(-158, 727)$$; |
| $$r_2$$ | 195323246 | 23383770 | 8253086 | 6877598 | 1375488 | 158 | **STOP;** |
| $$v_1$$ | 0 | 1 | -5 | 41 | -87 | 128 | |
| $$v_2$$ | 1 | -5 | 41 | -87 | 128 | -727 | |

*(Với $$M = 1000000000$$, $$K = 195323246$$, $$\sqrt{M/2} = 22360{,}7$$; kết quả $$r = -158$$, $$v = 727$$, $$u = \frac{Kv - r}{M} = 142$$.)*

*Bảng 1.1: Ví dụ minh họa cho thuật toán RATCONVERT.*

## 5. Một số bài tập tham khảo

**Bài toán 1.** Chứng minh rằng mọi số hữu tỉ đều có thể biểu diễn bằng đúng hai cách khác nhau dưới dạng liên phân số hữu hạn.

**Bài toán 2.** Chứng minh rằng $$[1 : \overline{1}] = \frac{\sqrt{5} - 1}{2}$$ *(hoặc $$[0 : \overline{1}] = \frac{\sqrt{5}-1}{2}$$, chú ý ký hiệu trong bài gốc viết $$[1 : 1]$$ với ý chỉ liên phân số tuần hoàn gồm toàn số 1)*.

**Bài toán 3.** Với $$a$$ là số nguyên dương hãy tìm khai triển liên phân số của số $$\sqrt{a^2 + 1}$$.

**Bài toán 4.** Hãy kiểm chứng rằng phương pháp phục hồi số hữu tỉ (cả hai phương pháp trình bày ở mục 4.1 và 4.2) vẫn hiệu quả khi ta chỉ dùng 6 chữ số sau dấu phẩy (tức là $$0{,}195323$$) nhưng nếu chỉ dùng năm chữ số ($$0{,}19532$$) thì sẽ không thể phục hồi được mã số ban đầu.

**Bài toán 5.** Áp dụng thuật toán phục hồi số hữu tỉ để tìm xấp xỉ hữu tỉ $$\frac{p}{q}$$ của số $$\sqrt{2} \approx 1{,}414213562373$$ sao cho $$\left\lvert\frac{p}{q} - \sqrt{2}\right\rvert < 0{,}001$$.
