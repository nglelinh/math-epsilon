---
layout: epsilon_article
issue_slug: "so-07"
slug: "07-cau-chuyen-ve-so-hoan-hao"
section: "Lịch sử khoa học"
title: "Câu chuyện về số hoàn hảo"
author: "Trần Nam Dũng"
pages: "61–70"
year: 2016
lang: vi
permalink: /epsilon/so-07/cau-chuyen-ve-so-hoan-hao/
---

*Trần Nam Dũng (Đại học Khoa học Tự nhiên – ĐHQG TP.HCM)*

> *Thật khó có thể tìm được một tập hợp các số nguyên vừa có một lịch sử hấp dẫn, vừa được bao quanh bởi các tính chất đẹp đẽ, vừa có chiều sâu của sự bí ẩn nhưng đồng thời cũng vừa vô dụng như là những số hoàn hảo.*
> — Martin Gardner

Hồi nhỏ tôi rất thích đọc những bài báo về số hoàn hảo, số nguyên tố Mersenne, những kỷ lục về số nguyên tố lớn nhất. Đơn giản vì nó dễ hiểu lại gắn liền với lịch sử và tên tuổi của các nhà toán học lừng danh.

Số hoàn hảo được gắn với những điều huyền bí và được nghiên cứu từ rất xa xưa. Euclid có thể là người đã đưa ra định lý đầu tiên về số hoàn hảo khi khẳng định mọi số hoàn hảo đều có dạng $$2^{p-1}(2^p - 1)$$ với điều kiện $$2^p - 1$$ là số nguyên tố. Sau này chúng ta biết rằng hóa ra đây là tất cả các số hoàn hảo chẵn (Euler là người đã chứng minh định lý này) và có thể là tất cả các số hoàn hảo (cho đến nay người ta vẫn chưa tìm được một số hoàn hảo lẻ nào).

Số hoàn hảo được đề cao vì nó là trường hợp biên của hai loại số: *Số dư thừa* (số có tổng các ước số thực sự lớn hơn số đó, ví dụ $$12 < 1 + 2 + 3 + 4 + 6$$) và *số thiếu* (số có tổng các ước số thực sự nhỏ hơn số đó, ví dụ $$10 > 1 + 2 + 5$$). Ta có 4 số hoàn hảo đầu tiên là $$6, 28, 496$$ và $$8128$$.

Như trong câu nói của Martin Gardner, ngoài những điều thú vị, bí ẩn và truyền thuyết thì số hoàn hảo không có ích lợi thực thụ nào. Tuy nhiên, nhờ nghiên cứu số hoàn hảo mà nhiều khái niệm và công cụ quan trọng đã được xây dựng. Fermat trong quá trình nghiên cứu số hoàn hảo đã tìm ra định lý nhỏ Fermat mà sau này có rất nhiều ứng dụng sâu sắc trong lý thuyết mật mã, lý thuyết các hàm số học cũng được xây dựng để bổ trợ cho việc nghiên cứu tổng các ước số của một số nguyên. Và số hoàn hảo, như đã nói ở trên, cũng liên quan đến số nguyên tố Mersenne là dạng số nguyên tố mà các kỷ lục số nguyên tố lớn nhất nhiều năm gần đây đều có dạng đó.

Bài viết này được gợi cảm hứng từ bài toán số 7 trong kỳ VMO 2016 vừa qua. Thật lâu lắm rồi mới có một bài toán về số hoàn hảo xuất hiện trong một đề thi Olympic. Bài viết sẽ giới thiệu một số tính chất sơ cấp về số hoàn hảo cũng như giới thiệu những thông tin mới nhất về các số có cái tên và lịch sử đầy huyền bí này.

## 1. Định nghĩa và các kết quả sơ cấp

**Định nghĩa 1.** *Tổng các ước số là hàm số $$\sigma(n) = \sum_{d \mid n} d$$ trong đó tổng tính theo tất cả các ước nguyên dương của số $$n$$ (kể cả $$1$$ và chính nó). Ví dụ $$\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$$.*

**Định nghĩa 2.** *Số nguyên dương $$N$$ được gọi là hoàn hảo (perfect) nếu $$\sigma(N) = 2N$$; thừa (abundant) nếu $$\sigma(N) > 2N$$ và thiếu (deficient) nếu $$\sigma(N) < 2N$$.*

Định nghĩa của số hoàn hảo trên đây tương đương với định nghĩa tổng các ước thật sự của $$N$$ bằng chính nó. Định nghĩa cũ này tự nhiên hơn và hay hơn nhưng ở đây ta dùng định nghĩa thông qua hàm $$\sigma$$ bởi một nguyên nhân là hàm này có những tính chất đẹp đẽ, dễ dàng cho chúng ta hơn trong sử dụng. Cụ thể $$\sigma$$ có tính chất quan trọng sau.

**Định lý 3.** *Với $$m, n$$ là hai số nguyên dương thỏa mãn $$(m, n) = 1$$ thì $$\sigma(mn) = \sigma(m)\sigma(n)$$.*

*Chứng minh.* Nếu $$d$$ là ước của $$mn$$ thì theo định lý cơ bản của số học, $$d$$ có thể biểu diễn một cách duy nhất dưới dạng tích của một ước số của $$m$$ với một ước số của $$n$$ (vì $$m$$ và $$n$$ không có ước số chung khác $$1$$). Có nghĩa là mọi số hạng của $$\sigma(mn)$$ đều xuất hiện đúng một lần trong tích $$\sigma(m)\sigma(n)$$ (tích của tổng tất cả các ước số của $$m$$ và $$n$$). Điều ngược lại cũng đúng: Mọi tích như vậy đều là ước của $$mn$$; như vậy hai tổng bằng nhau. Định lý được chứng minh. $$\square$$

Như thế hàm số $$\sigma$$ sẽ hoàn toàn xác định nếu chúng ta xác định được $$\sigma$$ trên tập hợp các lũy thừa của số nguyên tố. Vì thế định lý sau đây là rất quan trọng.

**Định lý 4.**
*a) Nếu $$p$$ là số nguyên tố thì*

$$\sigma(p^k) = 1 + p + \cdots + p^k = \frac{p^{k+1} - 1}{p - 1}.$$

*b) Nếu $$N = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdots p_k^{\alpha_k}$$ là phân tích chính tắc của số nguyên dương $$N$$ ra thừa số nguyên tố thì*

$$\sigma(N) = \prod_{i=1}^k (1 + p_i + \cdots + p_i^{\alpha_i}) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}.$$

*Chứng minh.*
a) Do $$p^k$$ chỉ có các ước số là $$1, p, p^2, \dots, p^k$$ nên ta có ngay

$$\sigma(p^k) = 1 + p + \cdots + p^k = \frac{p^{k+1} - 1}{p - 1}.$$

b) Suy ra từ a) và Định lý 3. $$\square$$

Để chúng ta có cảm nhận tốt hơn về hàm tổng các ước số, ta sẽ chứng minh hai kết quả đơn giản nhưng thú vị sau.

Ta thấy hiển nhiên là nếu $$N'$$ là ước của $$N$$ thì hiển nhiên là $$\sigma(N') \le \sigma(N)$$. Ta có thể chứng minh được tính chất mạnh hơn:

**Định lý 5.** *Nếu $$N'$$ là ước của $$N$$ thì $$\frac{\sigma(N')}{N'} \le \frac{\sigma(N)}{N}$$, dấu bằng xảy ra khi và chỉ khi $$N' = N$$.*

*Chứng minh.* Chú ý rằng nếu $$d \mid N$$ thì $$kd = N$$ với $$k$$ nào đó, vì thế $$k = \frac{N}{d} \mid N$$. Lập luận này cũng đúng cho điều ngược lại, vì thế $$d \mid N$$ khi và chỉ khi $$\frac{N}{d} \mid N$$, từ đó suy ra

$$\sigma(N) = \sum_{d \mid N} d = \sum_{d \mid N} \frac{N}{d} = N \sum_{d \mid N} \frac{1}{d}.$$

Do đó nếu $$N'$$ là ước thật sự của $$N$$ thì ta có

$$\frac{\sigma(N)}{N} = \sum_{d \mid N} \frac{1}{d} > \sum_{d \mid N'} \frac{1}{d} = \frac{\sigma(N')}{N'}.$$

Còn nếu $$N' = N$$ thì dấu bằng xảy ra. $$\square$$

Từ đó có được hệ quả:

**Định lý 6.** *Số $$N$$ là hoàn hảo khi và chỉ khi $$\sum_{d \mid N} \frac{1}{d} = 2$$.*

## 2. Số hoàn hảo chẵn

Người đầu tiên một cách thật sự đưa ra các đặc trưng của số hoàn hảo là nhà toán học Hy Lạp Euclid. Ông nhận thấy rằng 4 số hoàn hảo đầu tiên có dạng rất đặc biệt:

$$\begin{aligned}
6 &= 2^1(1 + 2) = 2 \cdot 3; \\
28 &= 2^2(1 + 2 + 2^2) = 4 \cdot 7; \\
496 &= 2^4(1 + 2 + 2^2 + 2^3 + 2^4) = 16 \cdot 31; \\
8128 &= 2^6(1 + 2 + \cdots + 2^6) = 64 \cdot 127.
\end{aligned}$$

Nhưng chúng ta cũng để ý rằng các số

$$\begin{aligned}
90 &= 2^3(1 + 2 + 2^2 + 2^3) = 8 \cdot 15; \\
2016 &= 2^5(1 + 2 + \cdots + 2^5) = 32 \cdot 63;
\end{aligned}$$

lại không có trong danh sách các số hoàn hảo. Như Euclid đã chỉ ra là bởi vì $$15 = 3 \cdot 5$$ và $$63 = 3^2 \cdot 7$$ là các hợp số, trong khi $$3, 7, 31, 127$$ là các số nguyên tố.

Trong Quyển IX, mệnh đề 36 của cuốn *Cơ sở*, Euclid viết: “Nếu ta cộng các số bắt đầu từ một sau đó cứ nhân đôi lên cho đến khi tổng là một số nguyên tố và ta lấy tổng này nhân với số hạng cuối cùng của tổng thì kết quả sẽ là một số hoàn hảo”.

Ta phát biểu lại nhận xét này dưới dạng gọn hơn như sau:

**Định lý 7 (Euclid).** *Nếu $$2^p - 1$$ là số nguyên tố thì $$N = 2^{p-1}(2^p - 1)$$ là số hoàn hảo.*

*Chứng minh.* Do $$2^p - 1$$ là số nguyên tố nên ta có

$$\sigma(N) = \sigma(2^{p-1})\sigma(2^p - 1) = (1 + 2 + \cdots + 2^{p-1})2^p = 2^p(2^p - 1) = 2N,$$

nên $$N$$ là số hoàn hảo. $$\square$$

Việc đi tìm các số hoàn hảo như vậy một cách tự nhiên liên quan đến việc đi tìm các số nguyên tố có dạng $$2^n - 1$$. Những số nguyên tố như vậy được gọi là *số nguyên tố Mersenne*, theo tên của nhà toán học – thầy tu Marin Mersenne, đồng nghiệp cùng thời với Descartes, Fermat và Pascal. Ông đã nghiên cứu các số nguyên tố dạng này từ khoảng năm 1644 và tìm ra được rằng $$2^n - 1$$ là nguyên tố với $$n = 2, 3, 5, 7, 13, 17$$ và $$19$$. Xuất sắc hơn là đưa ra dự đoán cho các trường hợp $$n = 31, 67, 127, 257$$. Người ta phải tốn gần 200 năm để kiểm tra các số này.

Một tiêu chuẩn quan trọng liên quan đến số nguyên tố Mersenne là tiêu chuẩn sau:

**Định lý 8 (Cataldi–Fermat).** *Nếu $$2^n - 1$$ là số nguyên tố thì $$n$$ cũng là số nguyên tố.*

*Chứng minh.* Ta sử dụng hằng đẳng thức $$x^n - 1 = (x - 1)(x^{n-1} + \cdots + x + 1)$$. Giả sử rằng ta có thể viết $$n = rs$$ với $$r, s > 1$$. Thì

$$2^n - 1 = (2^r)^s - 1 = (2^r - 1)\big[2^{r(s-1)} + \cdots + 2^r + 1\big]$$

là hợp số (mâu thuẫn). Nên định lý được chứng minh. $$\square$$

Chú ý rằng điều ngược lại không đúng, số $$2^{11} - 1 = 2047 = 23 \cdot 89$$ là một phản ví dụ.

Có phải mọi số hoàn hảo phải có dạng của Euclid? Leonard Euler, trong một bài báo của mình đã chứng minh rằng mọi số hoàn hảo chẵn đều có dạng này. Sau đó thì đã có nhiều chứng minh tuyệt vời khác cho kết quả này.

**Định lý 9 (Euler).** *Nếu $$N$$ là một số hoàn hảo chẵn thì $$N$$ có thể viết dưới dạng $$N = 2^{n-1}(2^n - 1)$$ trong đó $$2^n - 1$$ là số nguyên tố.*

*Chứng minh 1.* Chứng minh đầu tiên thuộc về Euler.

Giả sử $$N = 2^{n-1} \cdot m$$ là số hoàn hảo, trong đó $$m$$ là số lẻ. Vì $$(2^{n-1}, m) = 1$$ nên ta có

$$\sigma(N) = \sigma(2^{n-1}) \cdot \sigma(m) = (2^n - 1)\sigma(m).$$

Vì $$N$$ là số hoàn hảo nên $$\sigma(N) = 2N = 2^n \cdot m$$. Từ đó ta suy ra $$(2^n - 1)\sigma(m) = 2^n \cdot m$$. Đặt $$s = \sigma(m)$$ thì $$m = (2^n - 1)\frac{s}{2^n}$$. Vì $$(2^n - 1, 2^n) = 1$$ nên $$2^n$$ phải là ước của $$s$$, vì $$m$$ là số nguyên. Đặt $$s = q \cdot 2^n$$. Nếu $$q = 1$$ thì ta được $$m = 2^n - 1$$ là số nguyên tố và $$N$$ có dạng Euclid. Nếu $$q > 1$$ thì $$m = q(2^n - 1)$$. Ta tính lại tổng các ước số của số $$m$$ thì ta thấy chí ít nó có các ước số là $$m, 2^n - 1, q$$ và $$1$$. Từ đó

$$\sigma(m) \ge (2^n - 1)q + (2^n - 1) + q + 1 = 2^n(q + 1),$$

có nghĩa là $$q \cdot 2^n \ge 2^n(q + 1)$$, nhưng điều này là mâu thuẫn. $$\square$$

*Chứng minh 2.* Chứng minh này đơn giản hơn, thuộc về Dickson [27].

Từ $$2^n m = (2^n - 1)\sigma(m)$$ ta chú ý rằng

$$\sigma(m) = \frac{2^n m}{2^n - 1} = m + \frac{m}{2^n - 1}.$$

Vì cả $$m$$ và $$\sigma(m)$$ đều là số nguyên nên $$d = \frac{m}{2^n - 1}$$ phải là số nguyên. Suy ra $$2^n - 1$$ là ước của $$m$$ và $$d$$ cũng là ước của $$m$$. Nhưng $$\sigma(m) = m + d$$ là tổng của tất cả các ước số của $$m$$. Suy ra $$m$$ không còn ước số nào nữa. Điều này chỉ có thể xảy ra khi $$d = 1$$, tức là $$m = 2^n - 1$$ và hơn nữa $$m$$ phải là số nguyên tố. $$\square$$

*Chứng minh 3.* Chứng minh này được đưa ra bởi McDaniel [28].

Vì $$2^n m = (2^n - 1)\sigma(m)$$, mọi ước nguyên tố của $$2^n - 1$$ cũng chia hết $$m$$ (vì nó lẻ nên không thể chia hết $$2^n$$). Vì vậy giả sử $$p^\alpha$$ chia hết $$2^n - 1$$ với $$p$$ nguyên tố. Theo Định lý 5 thì

$$\frac{\sigma(m)}{m} \ge \frac{\sigma(p^\alpha)}{p^\alpha} = \frac{1 + p + \cdots + p^{\alpha - 1} + p^\alpha}{p^\alpha} \ge \frac{p^{\alpha - 1} + p^\alpha}{p^\alpha} = \frac{1 + p}{p}.$$

Do đó

$$1 = \frac{\sigma(N)}{2N} = \frac{\sigma(2^{n-1})\sigma(m)}{2^n m} \ge \frac{(2^n - 1)(1 + p)}{2^n p} = 1 + \frac{2^n - 1 - p}{2^n p}.$$

Điều này chỉ có thể được thỏa mãn khi phân số ở vế phải bằng $$0$$, tức là $$2^n - 1 = p$$ và như thế $$N$$ có dạng Euclid. $$\square$$

Như vậy số hoàn hảo chẵn đều có dạng Euclid và như thế liên quan đến số nguyên tố Mersenne. Cụ thể, cứ có bao nhiêu số nguyên tố Mersenne thì sẽ có bấy nhiêu số hoàn hảo chẵn.

Theo thông tin của trang [www.mersenne.org](http://www.mersenne.org) thì tính đến ngày 7/1/2016, đã tìm được tất cả 49 số nguyên tố Mersenne, trong đó số lớn nhất (và cũng là số nguyên tố lớn nhất) là số $$2^{74207281} - 1$$. Số này có $$22\,338\,618$$ chữ số, được tìm ra vào ngày 7/1/2016 bởi Curtis Cooper bằng cách sử dụng gói phần mềm GIMPS (nếu hình dung thì đây là con số rất lớn và nếu gõ ra thì bạn sẽ tạo ra một file text có dung lượng tới 44 MB). Điều đó cũng có nghĩa là số hoàn hảo lớn nhất hiện nay mà ta biết là số $$2^{74207280}(2^{74207281} - 1)$$. Tuy nhiên ta không biết được số thứ tự của số hoàn hảo này, vì trong cuộc tìm kiếm số nguyên tố Mersenne, kể từ số thứ 45, đã có thể có những lỗ hổng, tức là có số nguyên tố Mersenne chưa được tìm thấy.

Ngoài những tính chất căn bản như nói ở trên, số hoàn hảo chẵn còn thỏa mãn hàng loạt tính chất thú vị khác mà ta sẽ liệt kê ở đây (bạn đọc có thể chứng minh không mấy khó khăn).

**Định lý 10.** *Nếu $$N$$ là số hoàn hảo chẵn thì $$N$$ là số tam giác, tức là có dạng $$\frac{n(n + 1)}{2}$$.*

**Định lý 11.** *Nếu $$N = 2^{n-1}(2^n - 1)$$ là số hoàn hảo với $$n > 2$$ thì*

$$N = 1^3 + 3^3 + \cdots + \left(2^{\frac{n+1}{2}} - 1\right)^3.$$

**Định lý 12.** *Nếu $$N = 2^{n-1}(2^n - 1)$$ là số hoàn hảo và $$N$$ được viết trong hệ đếm cơ số 2 thì nó có $$2n - 1$$ chữ số, trong đó $$n$$ chữ số đầu tiên là $$1$$ và $$n - 1$$ chữ số cuối là $$0$$.*

## 3. Số hoàn hảo lẻ

Trong khi danh sách các số hoàn hảo chẵn đang ngày một dài thêm thì cho đến nay vẫn chưa tìm được một số hoàn hảo lẻ nào. Và những cố gắng chứng minh không tồn tại số hoàn hảo lẻ vẫn chưa mang lại kết quả.

René Descartes tưởng như đã tìm ra được $$D = 3^2 \cdot 7^2 \cdot 11^2 \cdot 13^2 \cdot 22021$$ là số hoàn hảo lẻ vì

$$\begin{aligned}
\sigma(D) &= (1 + 3 + 3^2)(1 + 7 + 7^2)(1 + 11 + 11^2)(1 + 13 + 13^2) \cdot 22022 \\
&= (13) \cdot (3 \cdot 19) \cdot (7 \cdot 19) \cdot (3 \cdot 61) \cdot (22 \cdot 1001) \\
&= 2 \cdot (3^2 \cdot 7^2 \cdot 11^2 \cdot 13^2)(19^2 \cdot 61) \\
&= 2 \cdot 3^2 \cdot 7^2 \cdot 11^2 \cdot 13^2 \cdot 22021 \\
&= 2D.
\end{aligned}$$

Tuy nhiên, chỉ cần định thần lại thì ta thấy rõ ràng $$22021 = 19^2 \cdot 61$$ (có trong biến đổi ở trên luôn) không phải là số nguyên tố, và do đó $$\sigma(22021)$$ không phải là $$22022$$.

Nếu bạn muốn nổi tiếng bằng cách đi tìm một số hoàn hảo lẻ thì những thông tin dưới đây chắc chắn sẽ làm bạn suy nghĩ: Có nên làm điều đó không và mình có đủ công cụ để tìm được không?

- **Giá trị chặn dưới:** Có nhiều giới hạn cho sự tồn tại của số hoàn hảo lẻ và giá trị chặn dưới chỉ là một trong số đó. Con số chặn dưới này vẫn đang liên tục được nâng lên. Đầu tiên Kanold chứng minh rằng nếu có số hoàn hảo lẻ thì nó phải lớn hơn $$10^{20}$$ [17]. Kanold sử dụng các kết quả của Ore về số điều hòa [24]. Kết quả này được làm mạnh bởi Tuckerman, người đã chứng minh rằng số hoàn hảo lẻ phải lớn hơn $$10^{36}$$ [26]. Điều này được thực hiện bởi một thuật toán sinh cây vô hạn mà nếu được phép thực hiện sẽ đánh số tất cả các số hoàn hảo lẻ. Một bước thực hiện thành phần đã giúp Tuckerman chứng minh được rằng mọi số hoàn hảo lẻ sẽ phải có thành phần đủ lớn và đưa đến kết quả của ông. Kết quả này lại được nâng lên bởi Hagis, người đã nghiên cứu các trường hợp khác nhau của số hoàn hảo lẻ và kết hợp các kết quả, nâng chặn dưới lên con số $$10^{50}$$; và tiếp theo là Brent và Cohen, những người đã nâng chặn dưới lên con số $$10^{160}$$ [6] [2]. Brent và Cohen đã sử dụng thuật toán, với phương pháp đường cong elliptic để hạn chế số lần phân tích ra thừa số, để tính kết quả của họ, và sau đó bằng những cải tiến thuật toán đã nâng chặn dưới lên $$10^{300}$$ [3]. Một bài báo rất mới của Ochem và Rao đã cải tiến thuật toán của Cohen và Brent để thu được chặn dưới là $$10^{1500}$$ [23]. Đây là kết quả mới nhất mà ta biết về chặn dưới của số hoàn hảo lẻ.
- **Số các ước nguyên tố:** Các nghiên cứu chỉ ra rằng để một số lẻ là số hoàn hảo thì nó phải có một con số tối thiểu các ước nguyên tố. Đầu tiên là một giả thuyết, sau đó được chứng minh bởi Gradshtein, rằng số hoàn hảo lẻ phải ít nhất 6 ước nguyên tố phân biệt [1]. Hagis sau đó chứng minh được phải có ít nhất 8 ước nguyên tố phân biệt [7]. Điều này thu được bằng cách giả sử tồn tại số hoàn hảo lẻ với 6 hoặc 7 ước số nguyên tố phân biệt thì dẫn đến mâu thuẫn. Những thông tin mới nhất mà ta có về số các ước số nguyên tố phân biệt đến từ Nielsen, người đã xây dựng một thuật toán để chứng minh rằng số hoàn hảo lẻ phải có ít nhất 9 ước nguyên tố phân biệt. Ông đã thu được điều này bằng cách chỉ ra mâu thuẫn trong trường hợp chỉ có 8 ước nguyên tố phân biệt. Trong nghiên cứu của mình, Nielsen cũng cải thiện được các kết quả trước đó về số các ước nguyên tố phân biệt mà một số hoàn hảo lẻ phải có trong trường hợp nó không chia hết cho 3: Kishore và Hagis khẳng định là nó phải ít ra là 10 và 11 tương ứng, nhưng Nielsen nâng được lên ít nhất là 12 [18] [8] [21]. Norton chứng minh được rằng nếu một số hoàn hảo lẻ không chia hết cho 3 và cho 5 thì nó phải có ít nhất 15 ước nguyên tố phân biệt và nếu như thêm vào đó, nó còn không chia hết cho 7 thì nó phải có ít nhất 27 ước nguyên tố phân biệt [22]. Đây là những kết quả tốt nhất cho đến hôm nay về giới hạn số các ước nguyên tố phân biệt. Người ta cũng quan tâm đến số các ước nguyên tố nói chung, chứ không chỉ là các ước nguyên tố phân biệt. Iannucci và Sorli chứng minh được rằng một số hoàn hảo lẻ phải có ít nhất 37 ước nguyên tố, trong khi Hare cải thiện kết quả này để chứng minh rằng phải có ít nhất 47 [15] [11]. Hare đã sử dụng một thuật toán phân hoạch, cho phép ông làm việc trong các cơ số nhỏ. Hare sau đó đã cải tiến thuật toán của mình và chứng minh được số hoàn hảo lẻ phải có ít nhất 75 ước nguyên tố [12]. Ochem và Rao, trong bài báo vừa công bố, đã tăng con số này lên 101. Họ cũng đang thực hiện công trình để chứng minh rằng thành phần lớn nhất phải lớn hơn $$10^{62}$$ [23].
- **Ước nguyên tố lớn nhất:** Cũng có những điều kiện cho ước số nguyên tố lớn nhất của một số hoàn hảo lẻ. Hagis chứng minh được rằng mọi số hoàn hảo lẻ phải chia hết cho một số nguyên tố lớn hơn $$10^4$$. Sau đó ông đã cải thiện được kết quả của mình để chứng minh được một số hoàn hảo lẻ phải chia hết cho một ước nguyên tố lớn hơn $$10^5$$ [10]. Điều này được thực hiện bằng cách giả sử tồn tại một số hoàn hảo lẻ trong đó không có ước số nguyên tố nào lớn hơn con số mà ông giả sử và thu được mâu thuẫn. Cohen và Hagis đã làm việc với nhau để nâng được cận dưới lên con số $$10^6$$ [9]. Jenkins lại cải thiện kết quả này để nói rằng mọi số hoàn hảo lẻ phải có một ước nguyên tố lớn hơn $$10^7$$ [16]. Goto gần đây đã nâng chặn dưới cho ước số nguyên tố lớn nhất lên $$10^8$$ [5]. Iannucci cũng chứng minh được rằng các ước nguyên tố lớn thứ nhì và thứ ba phải lớn hơn $$10\,000$$ và $$100$$ tương ứng [13] [14].

Như vậy, số hoàn hảo lẻ, nếu tồn tại thì phải rất lớn. Và giả thuyết không tồn tại số hoàn hảo lẻ là hoàn toàn có cơ sở. Ta kết thúc bài viết bằng việc đưa ra một tiêu chuẩn về dạng của số hoàn hảo lẻ, nếu có, được chứng minh bởi nhà toán học vĩ đại Leonard Euler.

**Định lý 13 (Euler).** *Nếu $$n$$ là số hoàn hảo lẻ thì $$n$$ phải có dạng $$n = p^{4t+1} m^2$$, trong đó $$p$$ là số nguyên tố dạng $$4k + 1$$ còn $$m$$ là số nguyên dương không chia hết cho $$p$$.*

Định lý này chính là câu a) trong bài 7 của VMO 2016. Có lẽ câu này được ra với hàm ý gợi ý cho câu b). Sơ đồ chứng minh gồm các ý sau: Vì $$n$$ lẻ và $$\sigma(n) = 2n$$ nên $$\sigma(n)$$ là một số chẵn và không chia hết cho $$4$$. Từ đó, do $$\sigma(p^k)$$ sẽ lẻ nếu $$k$$ chẵn và chẵn nếu $$k$$ lẻ nên $$n$$ phải có dạng $$p^s \cdot m^2$$ với $$s$$ lẻ và $$m$$ không chia hết cho $$p$$.

Tiếp theo cần chứng minh $$p \equiv 1 \pmod{4}$$, sử dụng $$p + 1 \mid \sigma(p^s)$$ với $$s$$ lẻ; cuối cùng là chứng minh $$s \equiv 1 \pmod{4}$$, sử dụng $$\sigma(p^s) \equiv s + 1 \pmod{4}$$ khi $$p \equiv 1 \pmod{4}$$.

Sử dụng định lý này và những lý luận số học cơ bản, ta có thể giải quyết được ý b) trong bài 7, được phát biểu dưới dạng định lý sau:

**Định lý 14.** *Nếu $$n$$ là số nguyên dương sao cho $$n - 1$$ và $$\frac{n(n + 1)}{2}$$ là các số hoàn hảo thì $$n = 7$$.*

## Tài liệu tham khảo

1. Ball, W. W. R.; Coxeter, H. S. M. *Mathematical Recreations and Essays*, Ed. 13. New York: Dover, 1987.
2. Brent, R. P.; Cohen, G. L. (1989): “A New Lower Bound for Odd Perfect Numbers”. *Mathematics of Computation*, Vol. 53(187): pp. 431–437.
3. Brent, R. P.; Cohen, G. L.; te Riele, H. J. J. (1991): “Improved Techniques for Lower Bounds for Odd Perfect Numbers”. *Mathematics of Computation*, Vol. 57: pp. 857–868.
4. Dickson, L. E. (2005): *History of the Theory of Numbers*, Vol. 1: Divisibility and Primality. New York: Dover, pp. 3–33.
5. Goto, T.; Ohno, Y. (2008): “Odd perfect numbers have a prime factor exceeding $$10^8$$”. *Mathematics of Computation*, Vol. 77(263): pp. 1859–1868.
6. Hagis, P. (1973): “A Lower Bound for the Set of Odd Perfect Numbers”. *Mathematics of Computation*, Vol. 27(124): pp. 951–953.
7. Hagis, P. (1980): “Outline of a Proof that Every Odd Perfect Number has at Least Eight Prime Factors”. *Mathematics of Computation*, Vol. 35(151): pp. 1027–1032.
8. Hagis, P. (1983): “Sketch of a Proof that an Odd Perfect Number Relatively Prime to 3 has at Least Eleven Prime Factors”. *Mathematics of Computation*, Vol. 40(161): pp. 399–404.
9. Hagis, P.; Cohen, G. L. (1998): “Every Odd Perfect Number has a Prime Factor Which Exceeds $$10^6$$”. *Mathematics of Computation*, Vol. 67(223): pp. 1323–1330.
10. Hagis, P.; McDaniel, W. L. (1975): “On the Largest Prime Divisor of an Odd Perfect Number II”. *Mathematics of Computation*, Vol. 29(131): pp. 922–924.
11. Hare, K. G. (2005): “More on the total number of prime factors of an odd perfect number”. *Mathematics of Computation*, Vol. 74(250): pp. 1003–1008.
12. Hare, K. G. (2007): “New techniques for Bounds on the Total Number of Prime Factors of an Odd Perfect Number”. *Mathematics of Computation*, Vol. 76: pp. 2241–2248.
13. Iannucci, D. E. (1999): “The Second Largest Prime Divisor of an Odd Perfect Number Exceeds Ten Thousand”. *Mathematics of Computation*, Vol. 68: pp. 1749–1760.
14. Iannucci, D. E. (2000): “The Third Largest Prime Divisor of an Odd Perfect Number Exceeds One Hundred”. *Mathematics of Computation*, Vol. 69: pp. 867–879.
15. Iannucci, D. E.; Sorli, R. M. (2003): “On the Total Number of Prime Factors of an Odd Perfect Number”. *Mathematics of Computation*, Vol. 72(244): pp. 2077–2084.
16. Jenkins, P. M. (2003): “Odd Perfect Numbers Have a Prime Factor Exceeding $$10^7$$”. *Mathematics of Computation*, Vol. 72: pp. 1549–1554.
17. Kanold, H. J. (1957): “Über Mehrfache Vollkommene Zahlen. II”, *J. Reine Angew. Mathematik*, Vol. 197: pp. 82–96.
18. Kishore, M. (1977): “Odd Perfect Numbers Not Divisible by 3 Are Divisible by at Least Ten Distinct Primes”. *Mathematics of Computation*, Vol. 31(137): pp. 274–279.
19. [www.Mersenne.org](http://www.mersenne.org)
20. Nielsen, P. P. (2003): “An upper bound for odd perfect numbers”. *INTEGERS: Electronic Journal of Combinatorial Number Theory*, Vol. 3(A14).
21. Nielsen, P. P. “Odd Perfect Numbers Have at Least Nine Distinct Prime Factors”. 22 Feb 2006. [http://arxiv.org/abs/math.NT/0602485](http://arxiv.org/abs/math.NT/0602485)
22. Norton, K. K. (1960): “Remarks on the Number of Factors of an Odd Perfect Number”. *Acta Arith.*, Vol. 6: pp. 365–374.
23. Ochem, P.; Rao, M. (2012): “Odd Perfect Numbers are Greater than $$10^{1500}$$”. *Mathematics of Computation*, Vol. 81(279): pp. 1869–1877.
24. Ore, O. (1948): “On the averages of the divisors of a number”. *American Mathematics Monthly*, Vol. 55: pp. 615–619.
25. Touchard, J. (1953): “On Prime Numbers and Perfect Numbers”. *Scripta Math.*, Vol. 19: pp. 35–39.
26. Tuckerman, B. (1973): “A Search Procedure and Lower Bound for Odd Perfect Numbers”. *Mathematics of Computation*, Vol. 27(124): pp. 943–949.
27. L. E. Dickson, *Notes on the theory of numbers*, Amer. Math. Monthly 18 (1911), 109; Leonard Eugene Dickson, *History of the theory of numbers*, vol. 1, pp. 3–33, Chelsea Pub. Co., New York, 1971.
28. Wayne L. McDaniel, *On the proof that all even perfect numbers are of Euclid’s type*, Math. Mag. 48 (1975), 107–108.
