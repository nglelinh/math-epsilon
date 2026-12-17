---
layout: epsilon_article
issue_slug: "so-24"
slug: "10-thay-doi-gia-thiet-cua-mot-bai-toan-phuong-trinh-ham"
section: "Chuyên đề Olympic"
title: "Thay đổi giả thiết của một bài toán phương trình hàm"
author: "Trần Nhật Quang"
pages: "118–126"
year: 2023
lang: vi
permalink: /epsilon/so-24/thay-doi-gia-thiet-cua-mot-bai-toan-phuong-trinh-ham/
---

*Trần Nhật Quang*  
*Sinh viên trường ĐH Sư phạm Thành phố Hồ Chí Minh*

Xuất phát từ một bài toán phương trình hàm có kết cấu đơn giản và lời giải cũng gọn gàng, tác giả cố gắng khai thác điểm mấu chốt của bài toán để tạo ra những bài toán khó hơn. Thông qua đó, tác giả còn muốn chia sẻ một số góc nhìn, cảm nhận của bản thân khi đối diện với một bài toán phương trình hàm.

Nhân đây tác giả cũng xin được gửi lời cảm ơn chân thành đến thầy Nguyễn Tài Chung[^1] đã truyền niềm đam mê phương trình hàm cho tác giả trong những năm tháng cấp 3 tác giả được học thầy ở trường THPT Chuyên Hùng Vương, Gia Lai. Xin chúc thầy luôn mạnh khỏe và ngày càng thành công hơn nữa với đam mê của mình.

[^1]: Giáo viên trường THPT Chuyên Trần Phú, Hải Phòng.

---

### 1. Bài toán ban đầu

Trong quá trình học toán tôi có bắt gặp bài toán phương trình hàm dưới đây:

**Bài toán 1.** Tìm tất cả các hàm tăng nghiêm ngặt $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f\bigl(f(x) + y\bigr) = f(x + y) + 1, \quad \forall x, y \in \mathbb{R}. \tag{1}$$

**Ý tưởng.** Giả thiết hàm $$f$$ tăng nghiêm ngặt dẫn đến một hệ quả quan trọng: $$f$$ là đơn ánh. Vì vậy ta sẽ cố gắng biến đổi phương trình (1) về dạng $$f(A) = f(B)$$ nhằm tận dụng tính chất này. Ta có thể xử lý theo các hướng sau:

**Lời giải 1.** Trong (1) hoán đổi vị trí của $$x$$ và $$y$$ cho nhau thì được:

$$f\bigl(f(y) + x\bigr) = f(x + y) + 1, \quad \forall x, y \in \mathbb{R}.$$

Kết hợp với (1) ta suy ra:

$$f\bigl(f(y) + x\bigr) = f\bigl(f(x) + y\bigr), \quad \forall x, y \in \mathbb{R}.$$

Do hàm $$f$$ tăng nghiêm ngặt trên $$\mathbb{R}$$ nên $$f$$ cũng là đơn ánh. Vì vậy từ đẳng thức trên ta có ngay:

$$f(y) + x = f(x) + y, \quad \forall x, y \in \mathbb{R}.$$

Chuyển vế, thu được:

$$f(y) - y = f(x) - x, \quad \forall x, y \in \mathbb{R}.$$

Do đó $$f(x) - x = C, \forall x \in \mathbb{R}$$, với $$C$$ là hằng số. Nói cách khác,

$$f(x) = x + C, \quad \forall x \in \mathbb{R}.$$

Thay công thức trên vào (1), ta tìm được: $$C = 1$$.

Vậy có duy nhất một hàm số $$f$$ thỏa mãn các yêu cầu của bài toán là $$f(x) = x + 1, \forall x \in \mathbb{R}$$.

**Lời giải 2.** Trong (1) thay $$x$$ bởi $$x + f(y)$$ thì được:

$$f\Bigl(f\bigl(x + f(y)\bigr) + y\Bigr) = f\bigl(x + y + f(y)\bigr) + 1, \quad \forall x, y \in \mathbb{R}.$$

Sử dụng (1) cho cả hai vế của đẳng thức trên ta được:

$$f\bigl(f(x + y) + 1 + y\bigr) = f\bigl(f(x + y) + f(y)\bigr), \quad \forall x, y \in \mathbb{R}.$$

Đến đây sử dụng tính đơn ánh của hàm $$f$$ ta được:

$$f(x + y) + 1 + y = f(x + y) + f(y), \quad \forall x, y \in \mathbb{R}.$$

Vậy $$f(y) = y + 1, \forall y \in \mathbb{R}$$. Thử lại thấy thỏa mãn.

**Lời giải 3.** Trong (1) thay $$x$$ bởi $$y + f(x)$$ thì được:

$$f\Bigl(f\bigl(y + f(x)\bigr) + y\Bigr) = f\bigl(2y + f(x)\bigr) + 1, \quad \forall x, y \in \mathbb{R}.$$

Sử dụng (1) cho cả hai vế của đẳng thức trên ta được:

$$f\bigl(f(x + y) + 1 + y\bigr) = f\Bigl(f\bigl(f(x)\bigr) + 2y\Bigr), \quad \forall x, y \in \mathbb{R}.$$

Đến đây sử dụng tính đơn ánh của hàm $$f$$ ta được:

$$f(x + y) + 1 + y = f\bigl(f(x)\bigr) + 2y, \quad \forall x, y \in \mathbb{R}.$$

Tiếp tục cho $$x = 0$$ ta được:

$$f(y) + y + 1 = 2y + f\bigl(f(0)\bigr), \quad \forall y \in \mathbb{R} \implies f(y) = y + C, \quad \forall y \in \mathbb{R} \text{ (với } C \text{ là hằng số)}.$$

Thay công thức trên vào (1), ta tìm được: $$C = 1$$.

Vậy có duy nhất một hàm số $$f$$ thỏa mãn các yêu cầu của bài toán là $$f(x) = x + 1, \forall x \in \mathbb{R}$$.

**Chú ý.** Cả 3 lời giải tôi trình bày trên đây đều sử dụng tính đơn ánh của hàm $$f$$. Câu hỏi được đặt ra bây giờ là: Nếu đề bài không có giả thiết *"$$f$$ đơn ánh"* thì sao? Trong phần còn lại của bài viết này, tôi sẽ tạo ra những bài toán mới dựa trên phương trình (1) mà không có giả thiết *"hàm $$f$$ đơn ánh"*, kèm theo lời giải và nhận xét về những bài toán đó.

---

### 2. Thay đổi giả thiết: Lần 1

Ở bài toán 1 thay giả thiết *"hàm $$f$$ tăng nghiêm ngặt"* bởi giả thiết *"hàm $$f$$ liên tục trên $$\mathbb{R}$$"*, ta thu được bài toán sau:

**Bài toán 2.** Tìm tất cả hàm $$f : \mathbb{R} \to \mathbb{R}$$, liên tục trên $$\mathbb{R}$$ và thỏa mãn:

$$f\bigl(f(x) + y\bigr) = f(x + y) + 1, \quad \forall x, y \in \mathbb{R}. \tag{1}$$

**Ý tưởng.** Sau khi được tiếp cận với bài toán 1 thì một suy nghĩ rất tự nhiên để giải quyết bài toán 2 đó là chứng minh hàm $$f$$ đơn ánh. Việc này không dễ thực hiện vì đẳng thức (1) không chứa các biến $$x, y$$ ở bên ngoài. Tuy nhiên chớ vì trở ngại đó mà vội bỏ cuộc, ta sẽ thử dùng phương pháp phản chứng để vượt qua khó khăn trên.

**Lời giải 1.** Trong (1) thay $$y$$ bởi $$y - x$$ thì được:

$$f\bigl(y + f(x) - x\bigr) = f(y) + 1, \quad \forall x, y \in \mathbb{R}. \tag{2}$$

Giả sử $$f$$ không phải là đơn ánh, nghĩa là tồn tại $$x_1 > x_2$$ sao cho $$f(x_1) = f(x_2)$$. Đặt $$K_1 = f(x_1) - x_1$$ và $$K_2 = f(x_2) - x_2$$ thì $$K_1 < K_2$$. Trong (2) lần lượt cho $$x = x_1$$ và $$x = x_2$$ ta thu được:

$$f(y + K_1) = f(y) + 1 = f(y + K_2), \quad \forall y \in \mathbb{R}.$$

Đến đây thay $$y$$ bởi $$y - K_1$$ và đặt $$T = K_2 - K_1 > 0$$ thì được:

$$f(y) = f(y + T), \quad \forall y \in \mathbb{R}.$$

Bằng quy nạp ta thu được:

$$f(y) = f(y + mT), \quad \forall y \in \mathbb{R}, m \in \mathbb{Z}. \tag{3}$$

Đẳng thức trên chứng tỏ hàm $$f$$ tuần hoàn trên $$\mathbb{R}$$. Kết hợp với giả thiết $$f$$ liên tục trên $$\mathbb{R}$$ khiến ta nghĩ đến một kết quả kinh điển trong giải tích: *"Nếu hàm số $$f$$ liên tục và tuần hoàn trên $$\mathbb{R}$$ thì $$f$$ bị chặn trên $$\mathbb{R}$$."* Để chứng minh được kết quả này, ta cần có bổ đề sau:

**Bổ đề 1.** *Nếu hàm số $$f$$ liên tục trên đoạn $$[a, b]$$ thì $$f$$ bị chặn trên đoạn $$[a, b]$$.*

*Chứng minh.* Giả sử $$f$$ không bị chặn trên đoạn $$[a, b]$$. Khi đó với mọi số tự nhiên $$n$$, tồn tại $$x_n \in [a, b]$$ sao cho $$\lvert f(x_n)\rvert \ge n$$. Theo định lý Bolzano–Weierstrass, dãy $$(x_n)$$ có một dãy con $$(x_{n_k})$$ hội tụ về $$x_0$$.

Rõ ràng $$x_0 \in [a, b]$$. Vì $$f$$ liên tục tại $$x_0$$ nên dãy $$(f(x_{n_k}))$$ hội tụ về $$f(x_0)$$. Ta lại có $$\lvert f(x_{n_k})\rvert \ge n_k \ge k, \forall k \in \mathbb{N}$$. Từ đây cho $$k \to +\infty$$ ta được:

$$\lvert f(x_0)\rvert \ge +\infty, \text{ vô lý!}$$

Vậy $$f$$ bị chặn trên đoạn $$[a, b]$$.

Trở lại bài toán, ta sẽ chứng minh $$f$$ bị chặn trên $$\mathbb{R}$$ như sau: Do $$f$$ liên tục trên đoạn $$[0, T]$$ nên theo Bổ đề 1, tồn tại $$M > 0$$ để mà:

$$\lvert f(x)\rvert < M, \quad \forall x \in [0, T]. \tag{4}$$

Lấy $$x \in \mathbb{R}$$ tùy ý, chọn $$m = \lfloor \frac{x}{T} \rfloor \in \mathbb{Z}$$. Lúc này $$x - mT \in [0, T]$$ và ta có:

$$\lvert f(x)\rvert \stackrel{(3)}{=} \lvert f(x - mT)\rvert \stackrel{(4)}{<} M.$$

Do đó $$\lvert f(x)\rvert < M, \forall x \in \mathbb{R}$$. Nói cách khác, $$f$$ bị chặn trên $$\mathbb{R}$$.

Mặt khác $$f(y + K_1) = f(y) + 1, \forall y \in \mathbb{R}$$ nên bằng quy nạp ta thu được:

$$f(y + nK_1) = f(y) + n, \quad \forall y \in \mathbb{R}, n \in \mathbb{N}.$$

Đến đây chọn $$y = 0$$ ta được:

$$f(nK_1) = f(0) + n, \quad \forall n \in \mathbb{N}.$$

Thế nhưng điều này mâu thuẫn với tính bị chặn của hàm $$f$$. Do đó $$f$$ là đơn ánh. Đến đây giải tiếp như Bài toán 1.

**Chú ý.**

- Bạn đọc hãy thử chứng minh kết quả sau dựa vào Bổ đề 1 ở trên: *"Nếu hàm số $$f$$ liên tục trên đoạn $$[a, b]$$ thì $$f$$ đạt giá trị nhỏ nhất và giá trị lớn nhất trên đoạn $$[a, b]$$."* Đây chính là nội dung của định lý giá trị cực biên Weierstrass.
- Số $$m = \lfloor \frac{x}{T} \rfloor$$ trong lời giải trên đã được tìm ra như thế nào? Nhằm tận dụng tính tuần hoàn trên $$\mathbb{R}$$ của hàm $$f$$, ta mong muốn "dịch chuyển" $$x$$ về miền $$[0, T]$$ bằng cách chọn $$x_0 \in [0, T]$$ và một số nguyên $$m$$ sao cho $$x = x_0 + mT$$. Để thực hiện được ý đồ trên, ta chỉ cần chọn số nguyên $$m$$ thỏa mãn $$0 \le x - mT \le T$$, hay $$\frac{x}{T} - 1 \le m \le \frac{x}{T}$$. Có lẽ không còn số nguyên $$m$$ nào thích hợp hơn số $$\lfloor \frac{x}{T} \rfloor$$ trong tình huống này cả.
- Nếu dự đoán được $$f(x) = x + 1, \forall x \in \mathbb{R}$$ là nghiệm hàm của bài toán thì ta có thể tìm cách chứng minh: $$f(x) - x = 1, \forall x \in \mathbb{R}$$ (hoặc $$f(x) - x$$ là hằng số). Kĩ thuật phản chứng một lần nữa tỏ ra hiệu quả và ta có được lời giải thứ 2 sau đây:

**Lời giải 2.** Trong (1) cho $$x = y = 0$$ và đặt $$\alpha = f(0)$$ thì được: $$f(\alpha) = \alpha + 1$$. Trong (2) cho $$x = \alpha$$ thì được:

$$f(y + 1) = f(y) + 1, \quad \forall y \in \mathbb{R}. \tag{5}$$

Bằng quy nạp ta thu được:

$$f(y + n) = f(y) + n, \quad \forall y \in \mathbb{R}, n \in \mathbb{N}.$$

Giả sử tồn tại $$x_0 \in \mathbb{R}$$ sao cho $$f(x_0) - x_0 = K \neq 1$$. Khi đó trong (2) cho $$x = x_0$$ thì được:

$$f(y + K) = f(y) + 1, \quad \forall y \in \mathbb{R}.$$

Kết hợp với (5) ta được:

$$f(y + K) = f(y + 1), \quad \forall y \in \mathbb{R}.$$

Đặt $$T = \lvert K - 1\rvert > 0$$ thì được:

$$f(y) = f(y + T), \quad \forall y \in \mathbb{R}.$$

Đến đây thực hiện tương tự như Lời giải 1 ta cũng thu được điều vô lý. Do vậy $$f(x) - x = 1, \forall x \in \mathbb{R}$$.

---

### 3. Thay đổi giả thiết: Lần 2

Vẫn là phương trình (1), nhưng đề bài đã gọn đi rất nhiều:

**Bài toán 3.** Tìm tất cả hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f\bigl(f(x) + y\bigr) = f(x + y) + 1, \quad \forall x, y \in \mathbb{R}^+. \tag{1}$$

**Ý tưởng.** Lời giải 2 của Bài toán 2 bị vô hiệu trong tình huống này vì ta không thể thực hiện phép thay $$x = y = 0$$ vào (1). Dẫu vậy ý tưởng chứng minh hàm $$f$$ đơn ánh như Lời giải 1 vẫn còn đó. Cũng tương tự như Lời giải 1, giả thiết *"hàm $$f$$ bị chặn dưới"* (bởi 0) có lẽ sẽ giúp ta tạo ra một điều mâu thuẫn nào đó.

**Lời giải 1.** Trong (1) thay $$y$$ bởi $$y - x$$ thì được:

$$f\bigl(y + f(x) - x\bigr) = f(y) + 1, \quad \forall y > x > 0. \tag{2}$$

Giả sử $$f$$ không phải là đơn ánh, nghĩa là tồn tại $$0 < x_1 < x_2$$ sao cho $$f(x_1) = f(x_2)$$. Đặt $$K_1 = f(x_1) - x_1$$ và $$K_2 = f(x_2) - x_2$$ thì $$K_1 > K_2$$. Trong (2) lần lượt cho $$x = x_1$$ và $$x = x_2$$ ta thu được:

$$f(y + K_1) = f(y) + 1 = f(y + K_2), \quad \forall y > x_2.$$

Đến đây thay $$y$$ bởi $$y - K_2$$ và đặt $$T = K_1 - K_2 > 0$$ thì được:

$$f(y) = f(y + T), \quad \forall y > \max\{x_2, K_2\}.$$

Bằng quy nạp ta thu được:

$$f(y) = f(y + mT), \quad \forall y > \max\{x_2, K_2\}, m \in \mathbb{N}. \tag{3}$$

Ta cũng có $$f(y + K_1) = f(y) + 1, \forall y > \max\{x_2, K_2\}$$, tuy nhiên ta chưa thể vội kết luận điều sau đây bằng quy nạp được:

$$f(y + nK_1) = f(y) + n, \quad \forall y > \max\{x_2, K_2\}, n \in \mathbb{N}. \tag{4}$$

Lý do nằm ở việc tập xác định của hàm $$f$$ trong bài toán này là $$\mathbb{R}^+$$. Giả sử có tình huống $$K_1 < 0$$ xảy ra thì do $$\lim_{n \to +\infty}(y + nK_1) = -\infty$$ nên đến một thời điểm nào đó, $$y + nK_1$$ sẽ nhỏ hơn 0, và khi đó $$f(y + nK_1)$$ hiển nhiên không xác định. Chính vì vậy để thực hiện được phép quy nạp trên, ta cần có $$K_1 \ge 0$$. Nhu cầu này thúc đẩy chúng ta chứng minh $$f(x) \ge x, \forall x \in \mathbb{R}^+$$.

Giả sử tồn tại $$x_0 > 0$$ sao cho $$f(x_0) < x_0$$. Đặt $$\varepsilon = x_0 - f(x_0) > 0$$. Với mọi số tự nhiên $$n$$, ta có:

$$f(x_0 + n\varepsilon) = f\bigl(f(x_0) + (n + 1)\varepsilon\bigr) \stackrel{(1)}{=} f\bigl(x_0 + (n + 1)\varepsilon\bigr) + 1.$$

Dẫn đến: $$f(x_0) = f(x_0 + n\varepsilon) + n > n, \forall n \in \mathbb{N}$$. Điều này là vô lý!

Hơn nữa nếu tồn tại $$x_0 > 0$$ sao cho $$f(x_0) = x_0$$ thì trong (1) cho $$x = x_0$$ ta được: $$0 = 1$$, vô lý!

Do đó $$f(x) > x, \forall x \in \mathbb{R}^+$$. Và vì vậy đẳng thức (4) được chứng minh hoàn toàn.

Trở lại bài toán, chọn $$y_0 = \max\{x_2, K_2\} + 1$$. Khi đó với mọi số tự nhiên $$n$$ ta có:

$$\begin{aligned}
f(y_0) &\stackrel{(3)}{=} f(y_0 + nT) = f\left(y_0 + \left\{\frac{nT}{K_1}\right\} \cdot K_1 + \left\lfloor\frac{nT}{K_1}\right\rfloor \cdot K_1\right) \\
&\stackrel{(4)}{=} f\left(y_0 + \left\{\frac{nT}{K_1}\right\} \cdot K_1\right) + \left\lfloor\frac{nT}{K_1}\right\rfloor \quad \left(\text{do } K_1 > 0 \text{ nên } \left\lfloor\frac{nT}{K_1}\right\rfloor \in \mathbb{N}\right) \\
&> \left\lfloor\frac{nT}{K_1}\right\rfloor.
\end{aligned}$$

Như vậy $$f(y_0) > \left\lfloor \frac{nT}{K_1} \right\rfloor, \forall n \in \mathbb{N}$$. Từ đây cho $$n \to +\infty$$ (chú ý $$K_1 > 0$$) ta có ngay điều vô lý.

Do đó $$f$$ là đơn ánh. Đến đây giải tiếp như Bài toán 1.

**Chú ý.** Đối với những bài toán tìm hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$, ta thường chú ý đến tính đơn điệu, đơn ánh, tuần hoàn, bị chặn, cộng tính,... của hàm $$f$$. Đặc biệt, kĩ thuật phản chứng, xây dựng hàm tuần hoàn nhằm chứng minh $$f$$ là đơn ánh rất thường gặp trong những bài toán dạng này. Bạn đọc có thể tìm thấy một số bài toán có sử dụng kĩ thuật này ở mục bài tập rèn luyện.

**Lời giải 2.** Ta có một bổ đề rất mạnh khi giải những bài toán phương trình hàm trên tập hợp các số thực dương sau đây:

**Bổ đề 2.** *Cho các hàm $$f, g, h, q : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:*

$$f\bigl(g(x) + y\bigr) = h(x) + f(y), \quad \forall x > 0, y > q(x). \tag{5}$$

*Khi đó $$\frac{g(x)}{h(x)}$$ là hàm hằng.*

*Chứng minh.* Trong (5) thay $$y$$ bởi $$y - g(x)$$ thì được:

$$f\bigl(y - g(x)\bigr) = f(y) - h(x), \quad \forall x > 0, y > q(x) + g(x).$$

Bằng quy nạp ta thu được:

$$f\bigl(y - ng(x)\bigr) = f(y) - nh(x), \quad \forall n \in \mathbb{N}^*, x > 0, y > q(x) + ng(x). \tag{6}$$

Từ (5) bằng quy nạp ta cũng có:

$$f\bigl(y + mg(x)\bigr) = f(y) + mh(x), \quad \forall m \in \mathbb{N}^*, x > 0, y > q(x). \tag{7}$$

Lấy $$x, y > 0$$ tùy ý. Ta hoàn toàn chọn được $$m, n \in \mathbb{N}^*$$ sao cho $$mg(x) > ng(y)$$. Đặt $$z = q(x) + q(y)$$, khi đó với mọi $$k \in \mathbb{N}^*$$ thì:

$$\begin{aligned}
f\bigl(z + kmg(x) - kng(y)\bigr) &\stackrel{(6)}{=} f\bigl(z + kmg(x)\bigr) - knh(y) \quad \bigl(\text{do } z + kmg(x) > q(y) + kng(y)\bigr) \\
&\stackrel{(7)}{=} f(z) + kmh(x) - knh(y) \quad \bigl(\text{do } z > q(x)\bigr) \\
&= f(z) + k\bigl[mh(x) - nh(y)\bigr].
\end{aligned}$$

Nếu $$mh(x) - nh(y) < 0$$ thì $$\lim_{k \to +\infty} k[mh(x) - nh(y)] = -\infty$$. Như vậy khi $$k$$ đủ lớn thì $$f(z + kmg(x) - kng(y)) < 0$$, vô lý! Do đó $$mh(x) \ge nh(y)$$. Nói tóm lại, ta thu được kết luận sau:

$$\text{"Nếu } \frac{g(x)}{g(y)} > \frac{n}{m} \text{ thì } \frac{h(x)}{h(y)} \ge \frac{n}{m}\text{."}$$

Giả sử $$\frac{g(x)}{h(x)}$$ không phải hàm hằng, tức là tồn tại $$x, y > 0$$ sao cho $$\frac{g(x)}{h(x)} > \frac{g(y)}{h(y)}$$. Suy ra $$\frac{g(x)}{g(y)} > \frac{h(x)}{h(y)}$$.

Mặt khác $$\mathbb{Q}$$ trù mật trong $$\mathbb{R}$$ nên tồn tại số hữu tỉ dương $$\frac{n}{m}$$ sao cho

$$\frac{g(x)}{g(y)} > \frac{n}{m} > \frac{h(x)}{h(y)}.$$

Điều này mâu thuẫn với kết luận ở trên. Vậy $$\frac{g(x)}{h(x)}$$ phải là hàm hằng.

**Trở lại bài toán:** Ở Lời giải 1 ta đã chứng minh được $$f(x) > x, \forall x > 0$$. Áp dụng Bổ đề 2 ở (2) cho $$g(x) = f(x) - x > 0$$, $$h(x) = 1$$, $$q(x) = x$$ ta được:

$$f(x) - x = C, \quad \forall x > 0 \text{ (}C \text{ là hằng số)}.$$

Thay công thức trên vào (1) ta tìm được: $$C = 1$$.

Vậy có duy nhất một hàm số $$f$$ thỏa mãn các yêu cầu của bài toán là $$f(x) = x + 1, \forall x > 0$$.

---

### 4. Bài tập rèn luyện

- **Bài 1 (VMO 2022).** Tìm tất cả hàm số $$f : (0, +\infty) \to (0, +\infty)$$ thỏa mãn:

$$f\left(\frac{f(x)}{x} + y\right) = 1 + f(y), \quad \forall x, y \in (0, +\infty).$$

- **Bài 2 (IMO Shortlist 2007).** Tìm tất cả hàm số $$f : (0, +\infty) \to (0, +\infty)$$ thỏa mãn:

$$f\bigl(x + f(y)\bigr) = f(x + y) + f(y), \quad \forall x, y \in (0, +\infty).$$

- **Bài 3.** Tìm tất cả hàm số $$f : (0, +\infty) \to (0, +\infty)$$ thỏa mãn:

$$f\bigl(x + f(x) + y\bigr) = 2x + f(y), \quad \forall x, y > 0.$$

- **Bài 4 (Japan 2019).** Tìm tất cả hàm số $$f : (0, +\infty) \to (0, +\infty)$$ thỏa mãn:

$$f\left(\frac{f(y)}{f(x)} + 1\right) = f\left(x + \frac{y}{x} + 1\right) - f(x), \quad \forall x, y > 0.$$

---

### 5. Lời kết

Thông qua bài viết này, tôi muốn chia sẻ đến bạn đọc một hướng sáng tác bài toán thuộc chủ đề phương trình hàm nói riêng và toán học nói chung, đó là thay đổi giả thiết của bài toán gốc. Đồng thời giới thiệu một số kỹ thuật cơ bản thường dùng khi giải các bài toán phương trình hàm. Trên hết, tôi muốn nhắn nhủ với bạn đọc rằng: Việc giải được một bài toán đối với nhiều người đã là một chiến thắng, nhưng nếu chịu khó tìm tòi, phân tích kĩ bản chất, đào sâu hơn nữa bài toán đó để phát hiện ra những kết quả mới, những lời giải mới, hay những bài toán mới thì chiến thắng ấy còn vẻ vang hơn gấp vạn lần. Việc sáng tác đề toán đôi khi đơn giản chỉ là điều chỉnh giả thiết của bài toán ban đầu một chút, hoặc nói theo một nghĩa "vui nhộn" hơn là chép nhầm đề bài toán gốc, ta đã thu được một bài toán mới khó hơn rất nhiều. Hi vọng rằng với chút kinh nghiệm nhỏ về việc sáng tác bài toán tôi đã trình bày trong bài viết này sẽ giúp bạn đọc nâng cao khả năng sáng tạo, tự học, tự nghiên cứu của bản thân.

---

### Tài liệu

[1] Nguyễn Tài Chung, Lê Hoành Phò, *Chuyên khảo Phương trình hàm*. NXB Đại học Quốc gia Hà Nội: Hà Nội, 2016.  
[2] Trần Trí Dũng, *Giáo trình Giải tích hàm một biến*. Lưu hành nội bộ, 2020.  
[3] Nguyễn Nhất Huy, Phạm Hoàng Sơn, *"Khai thác một lớp các hệ thức đặc biệt khi giải phương trình hàm"* trong *Các phương pháp giải toán qua các kỳ thi Olympic 2023*, Trần Nam Dũng. Vũng Tàu, 2023, tr. 93–116.  
[4] Diễn đàn Art of Problem Solving: `https://artofproblemsolving.com/community`
