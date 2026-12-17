---
layout: epsilon_article
issue_slug: "so-08"
slug: "14-mot-so-dang-toan-ve-bat-phuong-trinh-ham"
section: "Toán sơ cấp"
title: "Một số dạng toán về bất phương trình hàm"
author: "Trịnh Đào Chiến"
pages: "133–150"
year: 2016
lang: vi
permalink: /epsilon/so-08/mot-so-dang-toan-ve-bat-phuong-trinh-ham/
---

*Trịnh Đào Chiến (Trường Cao đẳng Sư phạm Gia Lai)*

Các bài toán giải bất phương trình hàm thường là những bài toán khó, từng xuất hiện trong nhiều kỳ thi chọn học sinh giỏi và Olympic Toán quốc tế (chẳng hạn Bài 3 trong đề thi IMO 2011: tìm $$f : \mathbb{R} \to \mathbb{R}$$ thỏa $$f(x + y) \le y f(x) + f(f(x))$$). Bài viết này trình bày phương pháp giải một số lớp bất phương trình hàm cơ bản.

## 1. Bất phương trình hàm với cặp biến tự do

Xét hàm biến số thực $$f$$ thỏa mãn $$f(x + y) \ge f(x)f(y)$$ kèm theo một điều kiện chặn dưới, chẳng hạn $$f(x) \ge a^x$$ ($$a > 0$$) [1]. Trước hết ta xét hai bài toán phụ trợ:

**Bài toán 1.** *Xác định các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời:*
1. $$f(x + y) \ge f(x) + f(y)$$ *với mọi* $$x, y \in \mathbb{R}$$;
2. $$f(x) \ge 0$$ *với mọi* $$x \in \mathbb{R}$$.

**Lời giải.** Thay $$x = y = 0$$ vào điều kiện 1 ta có $$f(0) \ge 2f(0)$$, kết hợp $$f(0) \ge 0$$ suy ra $$f(0) = 0$$. Khi đó với mọi $$x \in \mathbb{R}$$:

$$0 = f(0) = f(x + (-x)) \ge f(x) + f(-x) \ge 0,$$

suy ra $$f(x) \equiv 0$$. Thử lại thấy thỏa mãn. $$\blacksquare$$

**Bài toán 2.** *Cho trước $$a \in \mathbb{R}$$. Xác định các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:*
1. $$f(x + y) \ge f(x) + f(y)$$ *với mọi* $$x, y \in \mathbb{R}$$;
2. $$f(x) \ge ax$$ *với mọi* $$x \in \mathbb{R}$$.

**Lời giải.** Đặt $$f(x) = ax + h(x)$$. Khi đó $$h(x + y) \ge h(x) + h(y)$$ và $$h(x) \ge 0$$ với mọi $$x, y \in \mathbb{R}$$. Theo Bài toán 1, $$h(x) \equiv 0$$, hay $$f(x) = ax$$. Thử lại thấy thỏa mãn. $$\blacksquare$$

**Bài toán 3.** *Cho trước $$a > 0$$. Xác định các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:*
1. $$f(x + y) \ge f(x)f(y)$$ *với mọi* $$x, y \in \mathbb{R}$$;
2. $$f(x) \ge a^x$$ *với mọi* $$x \in \mathbb{R}$$.

**Lời giải.** Vì $$f(x) \ge a^x > 0$$ với mọi $$x \in \mathbb{R}$$, ta lấy logarit tự nhiên hai vế và đặt $$\varphi(x) = \ln f(x)$$:

$$\varphi(x + y) \ge \varphi(x) + \varphi(y), \qquad \varphi(x) \ge (\ln a)x.$$

Theo Bài toán 2, $$\varphi(x) = (\ln a)x$$, suy ra $$f(x) = a^x$$. Thử lại thấy thỏa mãn. $$\blacksquare$$

Các bài toán trên vẫn giải được nếu thay $$\mathbb{R}$$ bởi một khoảng mở $$U$$ chứa $$0$$ đóng với phép cộng (tức $$x, y \in U \implies x + y \in U$$). Tiếp theo, thay hàm chặn dưới $$a^x$$ bởi $$1 + x$$:

**Bài toán 4.** *Giả sử $$U$$ là khoảng mở chứa $$0$$ sao cho với mọi $$x, y \in U$$ thì $$x + y \in U$$. Xác định các hàm số $$f : U \to \mathbb{R}$$ thỏa mãn:*
1. $$f(x + y) \ge f(x)f(y)$$ *với mọi* $$x, y \in U$$;
2. $$f(x) \ge 1 + x$$ *với mọi* $$x \in U$$.

**Lời giải.** Từ điều kiện 1, $$f(x) = f\left(\frac{x}{2} + \frac{x}{2}\right) \ge f^2\left(\frac{x}{2}\right) \ge 0$$. Nếu tồn tại $$x_0 \in U$$ sao cho $$f(x_0) = 0$$ thì quy nạp suy ra $$f\left(\frac{x_0}{2^n}\right) = 0$$ với mọi $$n \ge 1$$, mâu thuẫn với $$f(x) \ge 1 + x > 0$$ khi $$x$$ đủ gần $$0$$. Vậy $$f(x) > 0$$ với mọi $$x \in U$$.

Với $$h > 0$$ đủ nhỏ:

$$f(x + h) - f(x) \ge [f(h) - 1]f(x) \ge h f(x) \implies \frac{f(x + h) - f(x)}{h} \ge f(x).$$

Mặt khác, $$f(x) = f(x + h - h) \ge f(x + h)f(-h) \ge (1 - h)f(x + h)$$, suy ra:

$$\frac{f(x + h) - f(x)}{h} \le \frac{f(x)}{1 - h}.$$

Tương tự với $$h < 0$$ đủ nhỏ (bất đẳng thức đổi chiều). Cho $$h \to 0$$, ta có $$f$$ khả vi trên $$U$$ và $$f'(x) = f(x)$$. Do đó $$\left(\frac{f(x)}{e^x}\right)' = 0 \implies f(x) = C e^x$$. Từ $$f(0) \ge f^2(0) \implies f(0) \le 1$$ và $$f(0) \ge 1$$ suy ra $$C = f(0) = 1$$, vậy $$f(x) = e^x$$. $$\blacksquare$$

Tổng quát hóa phương pháp trên cho lớp hàm chặn dưới $$g(x)$$:

**Định lý 1.** *Giả sử $$U$$ là khoảng mở chứa $$0$$ đóng với phép cộng. Nếu hàm số $$f : U \to \mathbb{R}$$ thỏa mãn:*
1. $$f(x + y) \ge f(x)f(y)$$ *với mọi* $$x, y \in U$$;
2. $$f(x) \ge g(x)$$ *với mọi* $$x \in U$$, *trong đó $$g$$ khả vi tại $$0$$, $$g(0) = 1$$ và $$g'(0) = k$$,*

*thì $$f(x) = e^{kx}$$ với mọi $$x \in U$$.*

**Chứng minh.** Tương tự Bài toán 4, ta có $$f(x) > 0$$ trên $$U$$. Với $$h > 0$$ đủ nhỏ (khi đó $$g(-h) > 0$$ do $$g$$ liên tục tại $$0$$):

$$\frac{g(h) - g(0)}{h} f(x) \le \frac{f(x + h) - f(x)}{h} \le \frac{g(-h) - g(0)}{-h \cdot g(-h)} f(x).$$

Tương tự cho $$h < 0$$ đủ nhỏ. Cho $$h \to 0$$ suy ra $$f'(x) = g'(0)f(x) = kf(x)$$, dẫn đến $$f(x) = Ce^{kx}$$. Do $$f(0) \ge f^2(0)$$ và $$f(0) \ge g(0) = 1$$ nên $$C = 1$$, tức $$f(x) = e^{kx}$$. $$\blacksquare$$

- **Hệ quả 2.** *Nếu $$f : U \to \mathbb{R}$$ thỏa $$f(x + y) \ge f(x)f(y)$$ trên $$U$$, khả vi tại $$0$$ với $$f(0) = 1, f'(0) = k$$ thì $$f(x) = e^{kx}$$.*
- **Hệ quả 3.** *Nếu $$F : U \to \mathbb{R}$$ thỏa $$F(x + y) \le F(x) + F(y)$$ và bị chặn trên bởi hàm $$G$$ khả vi tại $$0$$ với $$G(0) = 0$$ thì $$F(x) = kx$$ trên $$U$$ (áp dụng Định lý 1 cho $$f(x) = e^{-F(x)}$$ và $$g(x) = e^{-G(x)}$$).*

**Định lý 4.** *Giả sử $$U$$ là khoảng mở chứa $$0$$ đóng với phép cộng. Nếu $$f : U \to \mathbb{R}$$ thỏa mãn $$f(x + y) \ge f(x)g(y)$$ với mọi $$x, y \in U$$, trong đó $$g$$ khả vi tại $$0$$, $$g(0) = 1$$ và $$g'(0) = k$$, thì mọi nghiệm đều có dạng $$f(x) = Ce^{kx}$$ ($$C$$ là hằng số).*

- **Hệ quả 5.** *Hệ bất phương trình hàm $$\begin{cases} f(x+y) \ge f(x)g(y) \\ g(x+y) \ge g(x)f(y) \end{cases}$$ với $$f(0) = g(0) = 1$$, $$g$$ khả vi tại $$0$$ và $$g'(0) = k$$ có nghiệm duy nhất $$f(x) = g(x) = e^{kx}$$.*

**Định nghĩa 5.** *Hàm $$g$$ xác định trên khoảng mở $$U$$ chứa $$0$$ được gọi là **hàm tựa bởi $$\ell$$ tại $$0$$** nếu tồn tại hàm $$k$$ trên $$U$$ sao cho $$k(0) = g(0)$$, $$k'(0) = \ell$$ và $$k(x) \le g(x)$$ với mọi $$x \in U$$.*

**Hệ quả 6.** *Bất phương trình hàm $$f(x + y) \ge f(x)g(y)$$ (với $$g(0) = 1$$ và $$g$$ tựa bởi $$\ell$$ tại $$0$$ trên $$U$$) có nghiệm không âm $$f$$ khi và chỉ khi $$e^{\ell x} \ge g(x)$$ trên $$U$$, và khi đó mọi nghiệm không âm có dạng $$f(x) = Ce^{\ell x}$$ ($$C \ge 0$$).*

**Bài toán 5.** *Tìm tất cả các hàm $$f : (-e, +\infty) \to \mathbb{R}$$ thỏa mãn:*

$$\begin{cases} f(x + y) \ge f(x) \ln f(y) \\ f(x) \ge x + e. \end{cases}$$

**Lời giải.** Trên $$(-e, +\infty)$$, từ điều kiện thứ hai suy ra $$f(x) > 0$$ và $$f(0) \ge e$$; kết hợp điều kiện thứ nhất tại $$x = y = 0$$ (nếu $$f(0) > e$$ hoặc xét $$g(x) = \ln f(x)$$: ở đây $$f(0) = e$$ và $$g(x) = \ln f(x) \ge \ln(x + e) = k(x)$$ tựa bởi $$\frac{1}{e}$$ tại $$0$$). Áp dụng Hệ quả 6 suy ra $$f(x) = f(0)e^{x/e} = e^{1 + x/e}$$. Thử lại thấy thỏa mãn. $$\blacksquare$$

**Bài toán 6.** *Trên khoảng mở chứa $$0$$, giải hệ bất phương trình hàm:*

$$\begin{cases} f(x + y) \ge f(x) e^{f(y)} \\ f(x) \ge x^2. \end{cases}$$

**Lời giải.** Từ điều kiện thứ hai, $$f(x) \ge 0$$; đặt $$x = y = 0$$ suy ra $$f(0) \ge f(0)e^{f(0)} \implies f(0) = 0$$. Áp dụng Hệ quả 6 với $$g(x) = e^{f(x)} \ge e^{x^2}$$ tựa bởi $$0$$ tại $$0$$, suy ra $$f(x) = f(0)e^0 = 0$$ (chỉ thỏa $$f(x) \ge x^2$$ tại $$x = 0$$, nên trên khoảng mở chứa $$0$$ hệ vô nghiệm!). $$\blacksquare$$

**Định lý 7.** *Giả sử $$U$$ là khoảng mở chứa $$0$$ đóng với phép cộng. Xét bất phương trình hàm:*

$$f(x + y) \ge f(x)g(y) + f(y)g(x), \qquad \forall x, y \in U,$$

*trong đó $$g$$ bị chặn, khả vi tại $$0$$, $$g(0) = 1$$ và $$g'(0) = k$$. Khi đó $$f(x) \equiv 0$$ là nghiệm duy nhất thỏa điều kiện $$\lim_{x \to 0} \frac{f(x)}{x} = 0$$.*

**Chứng minh.** Với $$h > 0$$ đủ nhỏ (nên $$g(-h) > 0$$):

$$\frac{g(h) - g(0)}{h} f(x) + \frac{f(h)}{h} g(x) \le \frac{f(x + h) - f(x)}{h} \le \frac{g(-h) - g(0)}{-h \cdot g(-h)} f(x) + \frac{f(-h)}{-h \cdot g(-h)} g(x + h).$$

Do $$\lim_{h \to 0} \frac{f(h)}{h} = 0$$ và $$g$$ bị chặn, cho $$h \to 0$$ (tương tự với $$h < 0$$) thu được $$f'(x) = kf(x) \implies f(x) = Ce^{kx}$$. Vì $$\lim_{x \to 0} \frac{f(x)}{x} = 0$$ nên $$C = 0$$, tức $$f(x) \equiv 0$$. $$\blacksquare$$

## 2. Bất phương trình hàm dạng cộng – nhân tính

Phần này xét các hệ bất phương trình hàm trên tập trù mật (dựa theo định lý Kronecker: nếu $$a, b \in \mathbb{R}$$ không thông ước thì $$\{ma + nb \mid m, n \in \mathbb{Z}\}$$ trù mật trong $$\mathbb{R}$$):

- **Dạng "cộng":** $$f(a + x) \le \alpha + f(x)$$, $$f(b + x) \le \beta + f(x)$$ ($$x \in \mathbb{R}$$).
- **Dạng "cộng – nhân":** $$f(a + x) \le \alpha f(x)$$, $$f(b + x) \le \beta f(x)$$ ($$x \in \mathbb{R}$$).
- **Dạng "nhân – cộng":** $$f(ax) \le \alpha + f(x)$$, $$f(bx) \le \beta + f(x)$$ ($$x \in I \subset \mathbb{R}$$).
- **Dạng "nhân":** $$f(ax) \le \alpha f(x)$$, $$f(bx) \le \beta f(x)$$ ($$x \in I \subset \mathbb{R}$$).

**Bổ đề 8.** *Cho $$a < 0 < b$$ và $$A = \{ma + nb \mid m, n \in \mathbb{N}\}$$.*
1. *Nếu $$\frac{b}{a} \notin \mathbb{Q}$$ thì $$A$$ trù mật trong $$\mathbb{R}$$.*
2. *Nếu $$\frac{b}{a} \in \mathbb{Q}$$ thì tồn tại $$d > 0$$ sao cho $$A = \{kd \mid k \in \mathbb{Z}\}$$.*

**Bổ đề 9.** *Cho $$0 < a < 1 < b$$ và $$M = \{a^m b^n \mid m, n \in \mathbb{N}\}$$.*
1. *Nếu $$\frac{\ln b}{\ln a} \notin \mathbb{Q}$$ thì $$M$$ trù mật trong $$(0, +\infty)$$.*
2. *Nếu $$\frac{\ln b}{\ln a} \in \mathbb{Q}$$ thì tồn tại $$d > 1$$ sao cho $$M = \{d^k \mid k \in \mathbb{Z}\}$$.*

**Định lý 10 (Dạng "cộng").** *Cho $$a < 0 < b$$ và $$\alpha, \beta \in \mathbb{R}$$ thỏa $$\frac{\alpha}{a} = \frac{\beta}{b} =: p$$. Giả sử $$f : \mathbb{R} \to \mathbb{R}$$ liên tục tại ít nhất một điểm $$x_0$$.*
1. *Nếu $$\frac{b}{a} \notin \mathbb{Q}$$, thì $$f$$ thỏa $$f(a + x) \le \alpha + f(x)$$ và $$f(b + x) \le \beta + f(x)$$ với mọi $$x \in \mathbb{R}$$ khi và chỉ khi $$f(x) = px + f(0)$$.*
2. *Nếu $$\frac{b}{a} \in \mathbb{Q}$$, thì với mọi hàm liên tục $$f_0 : [0, d] \to \mathbb{R}$$ thỏa $$f_0(d) = \frac{\alpha}{a}d + f_0(0)$$ (với $$d = \min\{ma + nb > 0 \mid m, n \in \mathbb{N}\}$$), tồn tại duy nhất nghiệm liên tục $$f : \mathbb{R} \to \mathbb{R}$$ của hệ phương trình $$f(a + x) = \alpha + f(x)$$, $$f(b + x) = \beta + f(x)$$ sao cho $$f\big\vert_{[0, d]} = f_0$$.*

**Chứng minh (ý chính phần 1).** Từ giả thiết suy ra $$f(ma + nb + x) \le m\alpha + n\beta + f(x)$$, hay $$f(t + x) \le pt + f(x)$$ với mọi $$t \in A, x \in \mathbb{R}$$.
- Chọn dãy $$t_n \in A$$ sao cho $$t_n \to x_0 - x$$; do $$f$$ liên tục tại $$x_0$$, cho $$n \to \infty$$ được $$f(x_0) \le p(x_0 - x) + f(x)$$.
- Thay $$x$$ bởi $$x - t$$ ta có $$f(x) \le pt + f(x - t)$$; chọn $$t_n \in A$$ sao cho $$t_n \to x - x_0$$, cho $$n \to \infty$$ được $$f(x) \le p(x - x_0) + f(x_0)$$.

Kết hợp hai bất đẳng thức thu được $$f(x) = px + (f(x_0) - px_0)$$. $$\blacksquare$$

**Định lý 11 (Dạng "cộng – nhân").** *Cho $$a < 0 < b$$ và $$\alpha, \beta > 0$$ thỏa $$\frac{\ln \alpha}{a} = \frac{\ln \beta}{b} =: p$$. Giả sử $$f : \mathbb{R} \to \mathbb{R}$$ liên tục tại ít nhất một điểm $$x_0$$.*
1. *Nếu $$\frac{b}{a} \notin \mathbb{Q}$$ thì hệ $$f(a + x) \le \alpha f(x)$$, $$f(b + x) \le \beta f(x)$$ ($$\forall x \in \mathbb{R}$$) có nghiệm khi và chỉ khi $$f(x) = f(0)e^{px}$$.*
2. *Nếu $$\frac{b}{a} \in \mathbb{Q}$$ thì hệ phương trình tương ứng xác định duy nhất một nghiệm liên tục $$f$$ từ dữ kiện biên $$f_0$$ trên $$[0, d]$$ thỏa $$f_0(d) = f_0(0)e^{pd}$$.*

**Định lý 12 (Dạng "nhân – cộng").** *Cho $$0 < a < 1 < b$$ và $$\alpha, \beta \in \mathbb{R}$$ thỏa $$\frac{\alpha}{\ln a} = \frac{\beta}{\ln b} =: p$$. Giả sử $$f : I \to \mathbb{R}$$ liên tục tại ít nhất một điểm.*
1. *Nếu $$\frac{\ln b}{\ln a} \notin \mathbb{Q}$$ và $$f$$ thỏa $$f(ax) \le \alpha + f(x)$$, $$f(bx) \le \beta + f(x)$$ trên $$I$$ thì:*
   - *Với $$I = (0, +\infty)$$: $$f(x) = p \ln x + f(1)$$.*
   - *Với $$I = (-\infty, 0)$$: $$f(x) = p \ln(-x) + f(-1)$$.*
   *(Nếu $$0 \in I$$ thì không tồn tại hàm nào thỏa mãn hệ vì tại $$x = 0$$ suy ra $$0 \le \alpha, 0 \le \beta$$, mâu thuẫn với $$\alpha\beta < 0$$.)*
2. *Nếu $$\frac{\ln b}{\ln a} \in \mathbb{Q}$$ thì nghiệm liên tục của hệ phương trình tương ứng được xác định duy nhất từ $$f_0$$ trên $$[1, d]$$ thỏa $$f_0(d) = p \ln d + f_0(1)$$.*

**Định lý 14 (Dạng "nhân").** *Cho $$0 < a < 1 < b$$ và $$\alpha, \beta > 0$$ thỏa $$\frac{\ln \alpha}{\ln a} = \frac{\ln \beta}{\ln b} =: p$$. Giả sử $$f : I \to \mathbb{R}$$ liên tục tại ít nhất một điểm.*
1. *Nếu $$\frac{\ln b}{\ln a} \notin \mathbb{Q}$$ và $$f$$ thỏa $$f(ax) \le \alpha f(x)$$, $$f(bx) \le \beta f(x)$$ trên $$I$$ thì:*
   - *Với $$I = (0, +\infty)$$: $$f(x) = f(1)x^p$$.*
   - *Với $$I = (-\infty, 0)$$: $$f(x) = f(-1)(-x)^p$$.*
   - *Nếu $$0 \in I$$ thì $$f(0) = 0$$ (vì $$f(0)(1 - \alpha) \le 0$$ và $$f(0)(1 - \beta) \le 0$$ trong khi $$(\alpha - 1)(\beta - 1) < 0$$).*
2. *Nếu $$\frac{\ln b}{\ln a} \in \mathbb{Q}$$ thì nghiệm liên tục của hệ phương trình tương ứng được xác định duy nhất từ $$f_0$$ trên $$[1, d]$$ thỏa $$f_0(d) = f_0(1)d^p$$.*

*(Chú ý: Các định lý tương tự vẫn đúng khi đổi chiều mọi bất đẳng thức.)*

## Tài liệu tham khảo

1. Nguyễn Văn Mậu, *Bất đẳng thức, định lý và áp dụng*, NXB Giáo dục, 2006.
2. Trịnh Đào Chiến, *Một số dạng bất phương trình hàm dạng cơ bản*, Kỷ yếu Hội nghị khoa học về các chuyên đề chuyên Toán bồi dưỡng HSG THPT, Hà Nội – Nam Định, 2010.
3. Th. M. Rassias, *Functional Equations, Inequalities and Applications*, Kluwer Academic Publishers, 2003, 73–89.
4. Pl. Kannappan, *Functional Equations and Inequalities with Applications*, Springer, 2009, 617–636.
