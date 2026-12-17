---
layout: epsilon_article
issue_slug: "so-25"
slug: "11-mot-phep-the-dac-biet-trong-giai-toan-phuong-trinh-ham"
section: "Toán học & Olympic"
title: "Một phép thế đặc biệt trong giải toán phương trình hàm"
author: "Trần Nhật Quang"
pages: "141–158"
year: 2025
lang: vi
permalink: /epsilon/so-25/mot-phep-the-dac-biet-trong-giai-toan-phuong-trinh-ham/
---

*Trần Nhật Quang (Trường Đại học Sư phạm TP Hồ Chí Minh)*

> **Giới thiệu.** Có nhiều bài toán phương trình hàm mà sau một vài bước xử lý, ta bắt gặp tình huống sau đây:
>
> $$f(x + a) = f(x) + b, \quad \forall x \in \mathbb{R} \qquad (*)$$
>
> với $$a, b$$ là các số thực. Để tận dụng được tính chất $$(*)$$, ta thường sử dụng các phép thế "tịnh tiến" như thay $$x$$ bởi $$x + a$$, $$x$$ bởi $$x + na$$ ($$n$$ là số tự nhiên),... Dựa trên ý tưởng đó, khi gặp những bài toán mà trong phương trình đề cho có chứa $$f(x g(y))$$ thì liệu có thể tịnh tiến $$x g(y)$$ thành $$x g(y) + a$$ hay không? Trong bài viết này, tác giả xin được giới thiệu đến bạn đọc phép thế $$x$$ bởi $$x + \frac{a}{g(y)}$$.

## 1. Các bài toán $$f : \mathbb{R} \to \mathbb{R}$$

**Bài toán 1.** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x + y f(x)) = f(x) + x f(y), \quad \forall x, y \in \mathbb{R}. \qquad (1)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(1)$$ cho $$y = 0$$ thì được:

$$f(x) = f(x) + x f(0), \quad \forall x \in \mathbb{R} \implies f(0) = 0.$$

Xét 2 trường hợp:

**TH1:** Tồn tại $$a \ne 0$$ để $$f(a) = 0$$. Lúc này trong $$(1)$$ cho $$x = a$$ thì được:

$$a f(y) = 0, \quad \forall y \in \mathbb{R} \implies f \equiv 0.$$

Thử lại thấy thỏa mãn.

**TH2:** $$f(x) \ne 0, \forall x \ne 0$$ (hay $$f(x) = 0 \iff x = 0$$).

Trong $$(1)$$ cho $$x = 1$$ thì được:

$$f(1 + y f(1)) = f(1) + f(y), \quad \forall y \in \mathbb{R}.$$

Nếu $$f(1) \ne 1$$ thì trong đẳng thức trên thay $$y$$ bởi $$\frac{1}{1 - f(1)}$$ ta được:

$$f\left(\frac{1}{1 - f(1)}\right) = f(1) + f\left(\frac{1}{1 - f(1)}\right) \implies f(1) = 0, \text{ vô lý!}$$

Do đó $$f(1) = 1$$ và ta cũng thu được:

$$f(y + 1) = f(y) + 1, \quad \forall y \in \mathbb{R}. \qquad (2)$$

Trong $$(1)$$ cho $$y = \frac{1}{f(x)}$$ rồi sử dụng $$(2)$$ thì được:

$$x f\left(\frac{1}{f(x)}\right) = 1, \quad \forall x \ne 0 \implies f\left(\frac{1}{f(x)}\right) = \frac{1}{x}, \quad \forall x \ne 0. \qquad (3)$$

Trong $$(1)$$ thay $$y$$ bởi $$y + \frac{1}{f(x)}$$ và sử dụng $$(2)$$ thì được:

$$\begin{aligned}
f(x + y f(x)) + 1 &= f(x) + x f\left(y + \frac{1}{f(x)}\right), \quad \forall x \ne 0, y \in \mathbb{R} \\
\stackrel{(1)}{\implies} x f(y) + 1 &= x f\left(y + \frac{1}{f(x)}\right), \quad \forall x \ne 0, y \in \mathbb{R} \\
\implies f(y) + \frac{1}{x} &= f\left(y + \frac{1}{f(x)}\right), \quad \forall x \ne 0, y \in \mathbb{R}.
\end{aligned}$$

Đến đây thay $$x$$ bởi $$\frac{1}{f(x)}$$ rồi sử dụng $$(3)$$ thì được:

$$f(y) + f(x) = f(y + x), \quad \forall x \ne 0, y \in \mathbb{R}.$$

Kết hợp với $$f(0) = 0$$ ta suy ra $$f$$ là hàm cộng tính trên $$\mathbb{R}$$. Vì thế ta có quyền viết lại $$(1)$$ như sau:

$$\begin{aligned}
f(x) + f(y f(x)) &= f(x) + x f(y), \quad \forall x, y \in \mathbb{R} \\
\implies f(y f(x)) &= x f(y), \quad \forall x, y \in \mathbb{R}. \qquad (4)
\end{aligned}$$

Đến đây cho $$y = 1$$ ta có ngay $$f(f(x)) = x, \forall x \in \mathbb{R}$$. Lúc này trong $$(4)$$ thay $$x$$ bởi $$f(x)$$ thì được:

$$f(x y) = f(x) f(y), \quad \forall x, y \in \mathbb{R}.$$

Như vậy hàm $$f$$ vừa nhân tính, vừa cộng tính trên $$\mathbb{R}$$. Do đó $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại thấy đúng.

Vậy có 2 hàm số thỏa mãn các yêu cầu bài toán là $$f(x) = 0, \forall x \in \mathbb{R}$$ và $$f(x) = x, \forall x \in \mathbb{R}$$. $$\square$$

*Chú ý.*

- Ta có thể chứng minh hàm $$f$$ cộng tính trên $$\mathbb{R}$$ bằng cách khác như sau:

Trong $$(1)$$ thay $$y$$ bởi $$y + 1$$ rồi sử dụng $$(2)$$ thì được:

$$\begin{aligned}
f(x + y f(x) + f(x)) &= f(x) + x f(y) + x, \quad \forall x, y \in \mathbb{R} \\
\stackrel{(1)}{\implies} f(x + y f(x) + f(x)) &= f(x + y f(x)) + x, \quad \forall x, y \in \mathbb{R}.
\end{aligned}$$

Đến đây thay $$y$$ bởi $$\frac{y - x}{f(x)}$$ thì được:

$$f(y + f(x)) = f(y) + x, \quad \forall x \ne 0, y \in \mathbb{R}.$$

Dĩ nhiên đẳng thức trên cũng đúng khi $$x = 0$$, vì vậy ta có:

$$f(y + f(x)) = f(y) + x, \quad \forall x, y \in \mathbb{R}. \qquad (5)$$

Đến đây cho $$y = 0$$ thì được: $$f(f(x)) = x, \forall x \in \mathbb{R}$$. Lúc này trong $$(5)$$ thay $$x$$ bởi $$f(x)$$ ta được:

$$f(y) + f(x) = f(y + x), \quad \forall x, y \in \mathbb{R}.$$

- Tính chất $$f(x) = 0 \iff x = 0$$ trong lời giải trên có thể hiểu nôm na là hàm $$f$$ "đơn ánh tại 0" (nghĩa là, nếu có 2 số thực $$a, b$$ sao cho $$f(a) = f(b) = 0$$ thì $$a = b$$). Sở dĩ ta cần phải có tính chất này là để phép thế $$y = \frac{1}{f(x)}$$ thực hiện được với mọi $$x \ne 0$$, đó cũng là lý do mà bài toán được chia thành 2 trường hợp như trong lời giải trên.

Việc chứng minh hàm $$f$$ đơn ánh tại 0 sẽ còn xuất hiện nhiều trong những ví dụ tiếp theo.

**Bài toán 2 (Ninh Bình TST 2023-2024).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x f(y) + y^{2023}) = y f(x) + f(y)^{2023}, \quad \forall x, y \in \mathbb{R}. \qquad (6)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(6)$$ cho $$y = 0$$ thì được:

$$f(x f(0)) = f(0)^{2023}, \quad \forall x \in \mathbb{R}.$$

Nếu $$f(0) \ne 0$$ thì từ đẳng thức trên ta suy ra $$f$$ là hàm hằng. Thay vào $$(6)$$ ta tìm được $$f \equiv 0$$, vô lý! Do đó $$f(0) = 0$$.

Trong $$(6)$$ cho $$x = 0$$ thì được:

$$f(y^{2023}) = f(y)^{2023}, \quad \forall y \in \mathbb{R}.$$

Từ đó ta viết lại $$(6)$$ như sau:

$$f(x f(y) + y^{2023}) = y f(x) + f(y^{2023}), \quad \forall x, y \in \mathbb{R}. \qquad (7)$$

Đến đây ta xét 2 trường hợp:

**TH1:** Tồn tại $$a \ne 0$$ để mà $$f(a) = 0$$. Khi đó trong $$(6)$$ cho $$y = a$$ ta được:

$$a f(x) = f(a^{2023}) = f(a)^{2023} = 0, \quad \forall x \in \mathbb{R} \implies f(x) = 0, \quad \forall x \in \mathbb{R}.$$

Thử lại thấy $$f \equiv 0$$ là một nghiệm hàm của bài toán.

**TH2:** $$f(x) = 0 \iff x = 0$$. Ta có $$f(1)^{2023} = f(1)$$ và $$f(1) \ne 0$$ nên $$f(1) = \pm 1$$.

Nếu $$f(1) = -1$$ thì trong $$(7)$$ cho $$x = y = 1$$ ta được: $$f(0) = -2$$, vô lý! Do đó $$f(1) = 1$$.

Trong $$(7)$$ cho $$y = 1$$ thì được:

$$f(x + 1) = f(x) + 1, \quad \forall x \in \mathbb{R}. \qquad (8)$$

Trong $$(7)$$ cho $$x = \frac{1}{f(y)}$$ và sử dụng $$(8)$$ thì được:

$$\begin{aligned}
f(y^{2023}) + 1 &= y f\left(\frac{1}{f(y)}\right) + f(y^{2023}), \quad \forall y \ne 0 \\
\implies f\left(\frac{1}{f(y)}\right) &= \frac{1}{y}, \quad \forall y \ne 0. \qquad (9)
\end{aligned}$$

Trong $$(7)$$ thay $$x$$ bởi $$x + \frac{1}{f(y)}$$ và sử dụng $$(8)$$ thì được:

$$\begin{aligned}
f(x f(y) + y^{2023}) + 1 &= y f\left(x + \frac{1}{f(y)}\right) + f(y^{2023}), \quad \forall x \in \mathbb{R}, y \ne 0 \\
\stackrel{(7)}{\implies} y f(x) + f(y^{2023}) + 1 &= y f\left(x + \frac{1}{f(y)}\right) + f(y^{2023}), \quad \forall x \in \mathbb{R}, y \ne 0 \\
\implies f(x) + \frac{1}{y} &= f\left(x + \frac{1}{f(y)}\right), \quad \forall x \in \mathbb{R}, y \ne 0.
\end{aligned}$$

Từ đây thay $$y$$ bởi $$\frac{1}{f(y)}$$ và sử dụng $$(9)$$ thì được:

$$f(x) + f(y) = f(x + y), \quad \forall x \in \mathbb{R}, y \ne 0.$$

Đến đây làm tiếp như bài toán trước ta thu được $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại thấy đúng.

Vậy có 2 hàm số thỏa mãn các yêu cầu bài toán là $$f(x) = 0, \forall x \in \mathbb{R}$$ và $$f(x) = x, \forall x \in \mathbb{R}$$. $$\square$$

**Bài toán 3.** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(f(x) + y f(x^2)) = x[1 + x f(y)], \quad \forall x, y \in \mathbb{R}. \qquad (10)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(10)$$ cho $$x = 0$$ và $$y = -1$$ thì được: $$f(0) = 0$$.

Trong $$(10)$$ cho $$y = 0$$ thì được:

$$f(f(x)) = x, \quad \forall x \in \mathbb{R}. \qquad (11)$$

Đẳng thức trên chứng tỏ $$f$$ là song ánh, dẫn đến $$f(x) \ne 0, \forall x \ne 0$$.

Trong $$(10)$$ cho $$x = 1$$ và $$y = -1$$ thì được: $$f(-1) = -1$$.

Trong $$(10)$$ cho $$x = -1$$ và $$y = f(1)$$, với chú ý $$f(f(1)) = 1$$ thì được:

$$f(-1 + f(1)^2) = 0 = f(0) \implies f(1)^2 - 1 = 0 \implies f(1) \in \{-1, 1\}.$$

Lại có $$f(-1) = -1$$ và $$f$$ là song ánh nên $$f(1) = 1$$.

Trong $$(10)$$ cho $$x = 1$$ thì được:

$$f(y + 1) = f(y) + 1, \quad \forall y \in \mathbb{R}. \qquad (12)$$

Trong $$(10)$$ thay $$y$$ bởi $$y + \frac{1}{f(x^2)}$$ và sử dụng $$(12)$$ ta được:

$$\begin{aligned}
f(f(x) + y f(x^2)) + 1 &= x\left[1 + x f\left(y + \frac{1}{f(x^2)}\right)\right], \quad \forall x \ne 0, y \in \mathbb{R} \\
\stackrel{(10)}{\implies} x[1 + x f(y)] + 1 &= x\left[1 + x f\left(y + \frac{1}{f(x^2)}\right)\right], \quad \forall x \ne 0, y \in \mathbb{R} \\
\implies f\left(y + \frac{1}{f(x^2)}\right) &= f(y) + \frac{1}{x^2}, \quad \forall x \ne 0, y \in \mathbb{R}. \qquad (13)
\end{aligned}$$

Đến đây cho $$y = 0$$ rồi sử dụng $$(11)$$ ta có ngay:

$$\begin{aligned}
f\left(\frac{1}{f(x^2)}\right) &= \frac{1}{x^2} = f\left(f\left(\frac{1}{x^2}\right)\right), \quad \forall x \ne 0 \\
\implies \frac{1}{f(x^2)} &= f\left(\frac{1}{x^2}\right), \quad \forall x \ne 0 \text{ (do } f \text{ là đơn ánh)}.
\end{aligned}$$

Thay ngược trở lại vào $$(13)$$ ta được:

$$f\left(y + f\left(\frac{1}{x^2}\right)\right) = f(y) + \frac{1}{x^2}, \quad \forall x \ne 0, y \in \mathbb{R}.$$

Nói cách khác,

$$f(y + f(x)) = f(y) + x, \quad \forall x > 0, y \in \mathbb{R}. \qquad (14)$$

Tiếp tục thay $$y$$ bởi $$f(y)$$ rồi sử dụng $$(11)$$ ta được:

$$\begin{aligned}
f(f(y) + f(x)) &= y + x = f(f(x + y)), \quad \forall x > 0, y \in \mathbb{R} \\
\implies f(x) + f(y) &= f(x + y), \quad \forall x > 0, y \in \mathbb{R} \text{ (do } f \text{ là đơn ánh)}.
\end{aligned}$$

Đến đây cho $$y = -x$$ ta thu được $$f$$ là hàm lẻ, và vì thế, đẳng thức trên trở thành:

$$f(x) + f(y) = f(x + y), \quad \forall x, y \in \mathbb{R}.$$

Như vậy ta có thể viết lại $$(10)$$ như sau:

$$\begin{aligned}
f(f(x)) + f(y f(x^2)) &= x + x^2 f(y), \quad \forall x, y \in \mathbb{R} \\
\stackrel{(11)}{\implies} f(y f(x^2)) &= x^2 f(y), \quad \forall x, y \in \mathbb{R} \\
\implies f(y f(x)) &= x f(y), \quad \forall x, y \in \mathbb{R} \text{ (do } f \text{ là hàm lẻ)}.
\end{aligned}$$

Đến đây thay $$x$$ bởi $$f(x)$$ và sử dụng $$(11)$$ ta suy ra $$f$$ là hàm nhân tính trên $$\mathbb{R}$$. Hơn nữa $$f$$ cũng là hàm cộng tính trên $$\mathbb{R}$$ nên $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại thấy thỏa mãn.

Vậy có duy nhất một hàm số thỏa mãn yêu cầu bài toán là $$f(x) = x, \forall x \in \mathbb{R}$$. $$\square$$

*Chú ý.*

- Sau khi thu được $$(14)$$, ta chưa thể thực hiện phép thế $$x$$ bởi $$f(x)$$ vào đẳng thức này được vì ta chưa có tính chất: $$f(x) > 0, \forall x > 0$$.
- Việc tính được $$f(1)$$ đóng một vai trò quan trọng trong lời giải trên. Ta có thể làm việc này bằng cách khác như sau:

Đầu tiên ta thay $$x = 1$$ vào $$(10)$$ thì được:

$$f(f(1) + y f(1)) = 1 + f(y), \quad \forall y \in \mathbb{R}. \qquad (15)$$

Quan sát đẳng thức trên, ta mong muốn triệt tiêu hàm $$f$$ ở cả hai vế bằng cách lựa chọn $$y$$ sao cho:

$$f(1) + y f(1) = y \iff [1 - f(1)] y = f(1).$$

Nếu $$f(1) \ne 1$$ thì $$y = \frac{f(1)}{1 - f(1)}$$ chính là số cần tìm. Tuy nhiên với số $$y$$ được chọn như vậy thì đẳng thức $$(15)$$ lại trở thành: $$0 = 1$$, vô lý!

Điều vô lý đó chứng tỏ $$f(1) = 1$$.

**Bài toán 4 (Gặp gỡ Toán học 2023).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x y - 1) + f(x) f(y) = 2x y - 1, \quad \forall x, y \in \mathbb{R}. \qquad (16)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(16)$$ cho $$y = 0$$ thì được:

$$f(-1) + f(x) \cdot f(0) = -1, \quad \forall x \in \mathbb{R}.$$

Nếu $$f(0) \ne 0$$ thì từ đẳng thức trên ta suy ra $$f$$ là hàm hằng, tuy nhiên không có hàm hằng nào thỏa $$(16)$$ cả! Vì vậy $$f(0) = 0$$, kéo theo $$f(-1) = -1$$.

Trong $$(16)$$ cho $$x = y = 1$$ thì được: $$f(1)^2 = 1$$. Suy ra $$f(1) = \pm 1$$.

**TH1:** $$f(1) = 1$$. Trong $$(16)$$ cho $$y = 1$$ thì được:

$$f(x - 1) + f(x) = 2x - 1, \quad \forall x \in \mathbb{R}. \qquad (17)$$

Trong $$(16)$$ thay $$y$$ bởi $$\frac{1}{x}$$ thì được:

$$f(x) \cdot f\left(\frac{1}{x}\right) = 1, \quad \forall x \ne 0. \qquad (18)$$

Trong $$(16)$$ thay $$y$$ bởi $$1 + \frac{1}{x}$$ ta được:

$$\begin{aligned}
f(x) + f(x) \cdot f\left(1 + \frac{1}{x}\right) &= 2x + 1, \quad \forall x \ne 0 \\
\stackrel{(17)}{\implies} f(x) + f(x)\left[\frac{2}{x} + 1 - f\left(\frac{1}{x}\right)\right] &= 2x + 1, \quad \forall x \ne 0 \\
\stackrel{(18)}{\implies} f(x)\left(\frac{2}{x} + 2\right) &= 2x + 2, \quad \forall x \ne 0 \\
\implies f(x) &= x, \quad \forall x \ne 0; -1.
\end{aligned}$$

Kết hợp với $$f(0) = 0$$ và $$f(-1) = -1$$ ta suy ra $$f(x) = x, \forall x \in \mathbb{R}$$. Thử lại đúng.

**TH2:** $$f(1) = -1$$. Làm tương tự như TH1 ta tìm được $$f(x) = -x^2, \forall x \in \mathbb{R}$$.

Vậy có 2 hàm số thỏa mãn các yêu cầu bài toán là $$f(x) = x, \forall x \in \mathbb{R}$$ và $$f(x) = -x^2, \forall x \in \mathbb{R}$$. $$\square$$

*Chú ý.*

- Mặc dù không thu được tính chất $$f(x + 1) = f(x) + 1, \forall x \in \mathbb{R}$$ như những bài toán trước, song ta vẫn có mối liên hệ giữa $$f(x + 1)$$ và $$f(x)$$ (đẳng thức $$(17)$$), và kĩ thuật của ta vẫn tỏ ra hữu ích.
- Một bài toán "họ hàng" với bài toán trên là bài toán xuất hiện trong đề thi **VMO 2021**: Tìm tất cả hàm $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x) f(y) = f(x y - 1) + x f(y) + y f(x), \quad \forall x, y \in \mathbb{R}.$$

Thật vậy, đặt $$g(x) = x - f(x), \forall x \in \mathbb{R}$$ thì giả thiết đã cho trở thành:

$$g(x) g(y) + g(x y - 1) = 2x y - 1, \quad \forall x, y \in \mathbb{R}.$$

**Bài toán 5 (India IMO Training Camp 2018).** Tìm tất cả hàm $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x) f(y f(x) - 1) = x^2 f(y) - f(x), \quad \forall x, y \in \mathbb{R}. \qquad (19)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(19)$$ cho $$y = 0$$ thì được:

$$f(x)[f(-1) + 1] = x^2 f(0), \quad \forall x \in \mathbb{R}.$$

**TH1:** $$f(-1) \ne -1$$. Khi đó từ đẳng thức trên ta suy ra: $$f(x) = a x^2, \forall x \in \mathbb{R}$$ ($$a$$ là hằng số). Thay vào $$(19)$$ ta được:

$$a x^2 f(a x^2 y - 1) = a x^2 (y^2 - 1), \quad \forall x, y \in \mathbb{R} \implies a = 0.$$

Thử lại thấy hàm $$f \equiv 0$$ là nghiệm hàm của bài toán.

**TH2:** $$f(-1) = -1$$, kéo theo $$f(0) = 0$$.

Trong $$(19)$$ cho $$x = -1$$ thì được:

$$f(-y - 1) = -f(y) - 1, \quad \forall y \in \mathbb{R}. \qquad (20)$$

Trong $$(19)$$ cho $$y = -1$$ thì được:

$$\begin{aligned}
f(x) f(-f(x) - 1) &= -x^2 - f(x), \quad \forall x \in \mathbb{R} \\
\stackrel{(20)}{\implies} f(x)[-f(f(x)) - 1] &= -x^2 - f(x), \quad \forall x \in \mathbb{R} \\
\implies f(x) f(f(x)) &= x^2, \quad \forall x \in \mathbb{R}. \qquad (21)
\end{aligned}$$

Từ đây ta suy ra $$f$$ đơn ánh tại 0. Thật vậy, nếu tồn tại $$a \ne 0$$ để $$f(a) = 0$$ thì thay $$x = a$$ vào đẳng thức trên ta được: $$a^2 = 0 \implies a = 0$$, vô lý!

Trong $$(21)$$ cho $$x = 1$$ và đặt $$a = f(1)$$ thì được: $$a f(a) = 1$$.

Trong $$(19)$$ cho $$x = y = a$$ thì được:

$$a^2 f(a) - f(a) = 0 \implies a^2 - 1 = 0 \implies a = \pm 1.$$

Nếu $$f(1) = -1$$ thì trong $$(20)$$ cho $$y = 1$$ ta được: $$f(-2) = 0$$, vô lý vì $$f$$ đơn ánh tại 0. Do đó $$f(1) = 1$$. Lúc này trong $$(19)$$ cho $$x = 1$$ thì được:

$$f(y - 1) = f(y) - 1, \quad \forall y \in \mathbb{R}. \qquad (22)$$

Đến đây thay $$y$$ bởi $$-y$$ rồi so sánh với $$(20)$$ ta được $$f$$ là hàm lẻ.

Áp dụng $$(22)$$ đối với $$(19)$$ thì được:

$$f(x) f(y f(x)) = x^2 f(y), \quad \forall x, y \in \mathbb{R}. \qquad (23)$$

Đến đây cho $$y = x$$ ta được:

$$f(x)[f(x f(x)) - x^2] = 0, \quad \forall x \in \mathbb{R}.$$

Chú ý rằng $$f(x) = 0$$ khi và chỉ khi $$x = 0$$ nên từ đẳng thức trên ta suy ra:

$$f(x f(x)) = x^2, \quad \forall x \ne 0.$$

Kết hợp với $$f(0) = 0$$, ta được:

$$f(x f(x)) = x^2, \quad \forall x \in \mathbb{R}. \qquad (24)$$

Đẳng thức trên cho thấy $$f$$ có thể nhận mọi giá trị không âm tùy ý. Lại có $$f$$ là hàm lẻ nên $$f$$ là toàn ánh. Trong $$(23)$$ cho $$y = \frac{1}{f(x)}$$ ta được:

$$f\left(\frac{1}{f(x)}\right) = \frac{f(x)}{x^2}, \quad \forall x \ne 0. \qquad (25)$$

Trong $$(19)$$ thay $$y$$ bởi $$y + \frac{1}{f(x)}$$ thì được:

$$\begin{aligned}
f(x) f(y f(x)) &= x^2 f\left(y + \frac{1}{f(x)}\right) - f(x), \quad \forall x \ne 0, y \in \mathbb{R} \\
\stackrel{(23)}{\implies} x^2 f(y) &= x^2 f\left(y + \frac{1}{f(x)}\right) - f(x), \quad \forall x \ne 0, y \in \mathbb{R} \\
\implies f\left(y + \frac{1}{f(x)}\right) &= f(y) + \frac{f(x)}{x^2}, \quad \forall x \ne 0, y \in \mathbb{R} \\
\stackrel{(25)}{\implies} f\left(y + \frac{1}{f(x)}\right) &= f(y) + f\left(\frac{1}{f(x)}\right), \quad \forall x \ne 0, y \in \mathbb{R}.
\end{aligned}$$

Do $$f$$ là toàn ánh nên $$\frac{1}{f(x)}$$ có thể nhận mọi giá trị khác 0 tùy ý. Do đó từ đẳng thức trên ta suy ra:

$$f(y + z) = f(y) + f(z), \quad \forall z \ne 0, y \in \mathbb{R}.$$

Cộng thêm việc $$f(0) = 0$$, ta kết luận được $$f$$ là hàm cộng tính trên $$\mathbb{R}$$.

Trong $$(21)$$ thay $$x$$ bởi $$x f(x)$$ và sử dụng $$(24)$$ ta được:

$$\begin{aligned}
x^2 f(x^2) &= x^2 f(x)^2, \quad \forall x \in \mathbb{R} \\
\implies f(x^2) &= f(x)^2, \quad \forall x \in \mathbb{R} \text{ (chú ý } f(0) = 0\text{)}.
\end{aligned}$$

Nói cách khác, $$f(x) \ge 0$$ với mọi $$x \ge 0$$. Hơn nữa, $$f$$ còn là hàm cộng tính trên $$\mathbb{R}$$ nên theo kết quả của phương trình hàm Cauchy, ta suy ra $$f(x) = \alpha x, \forall x \in \mathbb{R}$$ (với $$\alpha$$ là hằng số).

Thay vào $$(19)$$ ta tìm được $$\alpha = 1$$.

Vậy bài toán có duy nhất một nghiệm hàm là $$f(x) = x, \forall x \in \mathbb{R}$$. $$\square$$

*Chú ý.* Ngoài phép thế $$y$$ bởi $$y + \frac{1}{f(x)}$$ theo đúng tinh thần của bài viết, ta còn có thể giải bài toán chỉ với phép thay $$x$$ bởi $$x + 1$$ như sau:

Trong $$(21)$$ thay $$x$$ bởi $$x + 1$$ rồi sử dụng $$(22)$$ ta được:

$$\begin{aligned}
[f(x) + 1][f(f(x)) + 1] &= (x - 1)^2, \quad \forall x \in \mathbb{R} \\
\stackrel{(21)}{\implies} f(x) + f(f(x)) &= 2x, \quad \forall x \in \mathbb{R}.
\end{aligned}$$

Kết hợp với $$(21)$$, theo định lý Viete đảo thì $$f(x)$$ và $$f(f(x))$$ là các nghiệm của phương trình:

$$Y^2 - 2x Y + x^2 = 0 \iff Y = x.$$

Nói tóm lại, $$f(x) = f(f(x)) = x, \forall x \in \mathbb{R}$$.

Qua các ví dụ vừa rồi, có lẽ bạn đọc đã làm quen được với cách sử dụng phép thế mà tác giả đã đề cập ở đầu bài viết để giải quyết một số bài toán phương trình hàm. Tuy vậy, dường như sức mạnh của kĩ thuật này chưa được phát huy tối đa, bằng chứng là có những bài toán chỉ cần sử dụng các phép thế đơn giản hơn mà vẫn cho ra được lời giải gọn và đẹp (chẳng hạn như bài toán 5). Vậy thì chúng ta hãy cùng nhau tiếp tục khám phá thêm vẻ đẹp của phương pháp này qua các ví dụ tiếp theo sau đây.

## 2. Các bài toán $$f : \mathbb{R}^+ \to \mathbb{R}^+$$

**Bài toán 6 (Quảng Bình TST 2023-2024).** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(1 + x y + f(x)) = x f(y) + x + 1, \quad \forall x, y > 0. \qquad (1)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(1)$$ cho $$x = 1$$ và đặt $$c = f(1) + 1$$ thì được:

$$f(y + c) = f(y) + 2, \quad \forall y > 0.$$

Trong $$(1)$$ thay $$y$$ bởi $$y + \frac{c}{x}$$ và sử dụng kết quả vừa thu được ở trên thì được:

$$\begin{aligned}
f(1 + x y + f(x)) + 2 &= x f\left(y + \frac{c}{x}\right) + x + 1, \quad \forall x, y > 0 \\
\stackrel{(1)}{\implies} x f(y) + x + 1 + 2 &= x f\left(y + \frac{c}{x}\right) + x + 1, \quad \forall x, y > 0 \\
\implies x f(y) + 2 &= x f\left(y + \frac{c}{x}\right), \quad \forall x, y > 0 \\
\implies f(y) + \frac{2}{x} &= f\left(y + \frac{c}{x}\right), \quad \forall x, y > 0.
\end{aligned}$$

Đến đây thay $$x$$ bởi $$\frac{c}{x}$$ và đặt $$a = \frac{2}{c}$$ thì được:

$$f(y) + a x = f(x + y), \quad \forall x, y > 0.$$

Đến đây đổi vị trí của $$x$$ và $$y$$ cho nhau rồi so sánh với đẳng thức trên ta được:

$$\begin{aligned}
f(y) + a x &= f(x) + a y, \quad \forall x, y > 0 \\
\implies f(x) - a x &= f(y) - a y, \quad \forall x, y > 0 \\
\implies f(x) - a x &= b, \quad \forall x > 0 \text{ (với } b \text{ là hằng số)} \\
\implies f(x) &= a x + b, \quad \forall x > 0.
\end{aligned}$$

Thay công thức trên vào $$(1)$$ ta tìm được $$a = 1$$ và $$b = 0$$.

Vậy bài toán có duy nhất một nghiệm hàm là $$f(x) = x, \forall x > 0$$. $$\square$$

**Bài toán 7 (Tạp chí Pi tháng 8/2024, Trần Nhật Quang).** Tìm tất cả cặp hàm số $$(f, g)$$ với $$f, g : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(x y + f(x)) = x f(y) + g(x), \quad \forall x, y > 0. \qquad (2)$$

*Lời giải.* Giả sử tồn tại các hàm số $$f, g$$ thỏa mãn các yêu cầu bài toán.

Trong $$(2)$$ cho $$x = 1$$ và đặt $$a = f(1), b = g(1)$$ thì được:

$$f(y + a) = f(y) + b, \quad \forall y > 0. \qquad (3)$$

Trong $$(2)$$ thay $$y$$ bởi $$y + \frac{a}{x}$$ rồi sử dụng $$(3)$$ thì được:

$$\begin{aligned}
f(x y + f(x)) + b &= x f\left(y + \frac{a}{x}\right) + g(x), \quad \forall x, y > 0 \\
\stackrel{(3)}{\implies} x f(y) + g(x) + b &= x f\left(y + \frac{a}{x}\right) + g(x), \quad \forall x, y > 0 \\
\implies f(y) + \frac{b}{x} &= f\left(y + \frac{a}{x}\right), \quad \forall x, y > 0.
\end{aligned}$$

Đến đây thay $$x$$ bởi $$\frac{a}{x}$$ và đặt $$A = \frac{b}{a}$$ thì được:

$$f(y) + A x = f(y + x), \quad \forall x, y > 0.$$

Đến đây hoán đổi vị trí của $$x$$ và $$y$$ cho nhau rồi so sánh với đẳng thức cũ, ta được:

$$\begin{aligned}
f(y) + A x &= f(x) + A y, \quad \forall x, y > 0 \\
\implies f(y) - A y &= f(x) - A x, \quad \forall x, y > 0.
\end{aligned}$$

Dẫn đến $$f(x) = A x + B, \forall x > 0$$, với $$A, B$$ là hằng số. Chú ý rằng $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ nên $$A, B \ge 0$$ và $$A^2 + B^2 > 0$$. Thật vậy,

- Nếu $$A < 0$$ thì $$\lim_{x \to +\infty} f(x) = -\infty$$.
- Nếu $$B < 0$$ thì $$\lim_{x \to 0^+} f(x) = B < 0$$.
- Nếu $$A^2 + B^2 = 0$$ thì $$A = B = 0$$, dẫn đến $$f \equiv 0$$.

Cuối cùng, thay $$f(x) = A x + B$$ vào $$(2)$$ ta tìm được:

$$g(x) = A(x y + A x + B) + B - x(A y + B) = (A^2 - B)x + (A B + B), \quad \forall x > 0.$$

Tương tự như trên, ta tìm được điều kiện cần và đủ để $$g : \mathbb{R}^+ \to \mathbb{R}^+$$ là $$A^2 \ge B$$. Nói tóm lại, tất cả các cặp hàm $$(f, g)$$ thỏa mãn yêu cầu bài toán là $$f(x) = A x + B, \forall x > 0$$ và $$g(x) = (A^2 - B)x + (A B + B), \forall x > 0$$, với $$A, B$$ là các số thực thỏa mãn $$A, B \ge 0, A^2 \ge B$$ và $$A^2 + B^2 > 0$$. $$\square$$

Đối với một số bài toán mà hàm cần tìm là đơn ánh, việc sử dụng kĩ thuật trên có thể có chút khác biệt so với những ví dụ trước, song vẫn tận dụng được triệt để giả thiết $$(*)$$. Mời bạn đọc quan sát 2 ví dụ sau đây.

**Bài toán 8 (Trường Đông miền Nam 2019).** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(x f(y) + f(x)) = 2f(x) + x y, \quad \forall x, y > 0. \qquad (4)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(4)$$ cho $$x = 1$$ thì được:

$$f(f(y) + f(1)) = 2f(1) + y, \quad \forall y > 0. \qquad (5)$$

Từ đây ta có ngay $$f$$ là đơn ánh. Cũng từ đẳng thức trên, thay $$y$$ bởi $$f(y) + f(1)$$ và đặt $$c = 3f(1)$$ thì được:

$$f(y + c) = f(y) + c, \quad \forall y > 0. \qquad (6)$$

*Phân tích:* Sau khi thu được $$(6)$$, nếu ta thực hiện phép thế $$x$$ bởi $$x + \frac{c}{f(y)}$$ vào $$(4)$$ như những bài toán trước thì tình huống sẽ trở nên vô cùng phức tạp. Mặt khác, do $$f$$ đã là đơn ánh nên ta mong muốn biến đổi vế phải của phương trình $$(4)$$ về dạng $$f(B)$$. Từ đó ta nghĩ đến việc tịnh tiến $$2f(x) + x y$$ thành $$2f(x) + x y + c$$, cụ thể như sau:

Trong $$(4)$$ thay $$y$$ bởi $$y + \frac{c}{x}$$ thì được:

$$\begin{aligned}
f\left(x f\left(y + \frac{c}{x}\right) + f(x)\right) &= 2f(x) + x y + c, \quad \forall x, y > 0 \\
\stackrel{(4)}{\implies} f\left(x f\left(y + \frac{c}{x}\right) + f(x)\right) &= f(x f(y) + f(x)) + c, \quad \forall x, y > 0 \\
\stackrel{(6)}{\implies} f\left(x f\left(y + \frac{c}{x}\right) + f(x)\right) &= f(x f(y) + f(x) + c), \quad \forall x, y > 0.
\end{aligned}$$

Lại có $$f$$ là đơn ánh nên:

$$\begin{aligned}
x f\left(y + \frac{c}{x}\right) + f(x) &= x f(y) + f(x) + c, \quad \forall x, y > 0 \\
\implies f\left(y + \frac{c}{x}\right) &= f(y) + \frac{c}{x}, \quad \forall x, y > 0.
\end{aligned}$$

Đến đây thay $$x$$ bởi $$\frac{c}{x}$$ ta được:

$$f(y + x) = f(y) + x, \quad \forall x, y > 0.$$

Đến đây đổi vị trí của $$x$$ và $$y$$ cho nhau rồi so sánh với đẳng thức trên ta được:

$$\begin{aligned}
f(y) + x &= f(x) + y, \quad \forall x, y > 0 \\
\implies f(x) - x &= f(y) - y, \quad \forall x, y > 0 \\
\implies f(x) - x &= b, \quad \forall x > 0 \text{ (với } b \text{ là hằng số)} \\
\implies f(x) &= x + b, \quad \forall x > 0.
\end{aligned}$$

Thay công thức trên vào $$(4)$$ ta tìm được $$b = 1$$.

Vậy bài toán có duy nhất một nghiệm hàm là $$f(x) = x + 1, \forall x > 0$$. $$\square$$

*Chú ý.* Sau khi thu được $$(6)$$, ta vẫn có thể giải tiếp bài toán bằng cách sử dụng phép thế $$y$$ bởi $$y + c$$. Đó cũng là lời giải của Ban tổ chức kỳ thi [1], xin được nêu ra để bạn đọc tham khảo.

*Cách 2.* Từ $$(6)$$, bằng quy nạp, ta suy ra:

$$f(y + n c) = f(y) + n c, \quad \forall y > 0, n \in \mathbb{N}^*. \qquad (7)$$

Trong $$(4)$$ thay $$y$$ bởi $$y + c$$ và sử dụng $$(6)$$ thì được:

$$\begin{aligned}
f(x f(y) + f(x) + c x) &= 2f(x) + x y + c x, \quad \forall x, y > 0 \\
\stackrel{(4)}{\implies} f(x f(y) + f(x) + c x) &= f(x f(y) + f(x)) + c x, \quad \forall x, y > 0. \qquad (8)
\end{aligned}$$

Đến đây ta mong muốn thu được $$f(z + c x) = f(z) + c x, \forall x, z > 0$$. Lấy $$x, z > 0$$ tùy ý và chọn $$n \in \mathbb{N}$$ (đủ lớn) sao cho $$\frac{z + n c - f(x)}{x} > 2f(1)$$. Lúc này, kết hợp với $$(5)$$ ta thấy tồn tại $$y > 0$$ thỏa mãn $$\frac{z + n c - f(x)}{x} = f(y)$$, hay là $$x f(y) + f(x) = z + n c$$. Thay $$y$$ vừa tìm được vào $$(8)$$ ta thu được

$$f(z + c x) = f(z) + c x, \quad \forall x, z > 0.$$

Đến đây giải tiếp như **Cách 1**.

**Bài toán 9.** Cho trước số nguyên dương $$n$$. Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(x^n + f(x) f(y)) = x^n + y f(x), \quad \forall x, y > 0. \qquad (9)$$

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Rõ ràng $$f$$ là đơn ánh, ta chứng minh $$f$$ là toàn ánh. Thật vậy, lấy $$c > 0$$ tùy ý và đặt $$x_0 = \sqrt[n]{\frac{c}{2}}$$, $$y_0 = \frac{c}{2f(x_0)}$$. Khi đó theo $$(9)$$ ta có:

$$f(x_0^n + f(x_0) f(y_0)) = \frac{c}{2} + \frac{c}{2} = c.$$

Do đó $$f$$ là toàn ánh. Suy ra tồn tại $$\alpha > 0$$ để $$f(\alpha) = 1$$. Lúc này trong $$(9)$$ cho $$x = \alpha$$, đồng thời đặt $$d = \alpha^n$$ thì được:

$$f(d + f(y)) = y + d, \quad \forall y > 0.$$

Đến đây thay $$y$$ bởi $$f(y) + d$$ ta được:

$$f(y + 2d) = f(y) + 2d, \quad \forall y > 0. \qquad (10)$$

Trong $$(9)$$ thay $$y$$ bởi $$y + \frac{2d}{f(x)}$$ thì được:

$$\begin{aligned}
f\left(x^n + f(x) f\left(y + \frac{2d}{f(x)}\right)\right) &= x^n + y f(x) + 2d, \quad \forall x, y > 0 \\
\stackrel{(9)}{\implies} f\left(x^n + f(x) f\left(y + \frac{2d}{f(x)}\right)\right) &= f(x^n + f(x) f(y)) + 2d, \quad \forall x, y > 0 \\
\stackrel{(10)}{\implies} f\left(x^n + f(x) f\left(y + \frac{2d}{f(x)}\right)\right) &= f(x^n + f(x) f(y) + 2d), \quad \forall x, y > 0.
\end{aligned}$$

Lại có $$f$$ là đơn ánh nên

$$\begin{aligned}
x^n + f(x) f\left(y + \frac{2d}{f(x)}\right) &= x^n + f(x) f(y) + 2d, \quad \forall x, y > 0 \\
\implies f\left(y + \frac{2d}{f(x)}\right) &= f(y) + \frac{2d}{f(x)}, \quad \forall x, y > 0.
\end{aligned}$$

Chú ý rằng $$f$$ là toàn ánh nên đẳng thức trên có thể viết lại thành:

$$f(y + z) = f(y) + z, \quad \forall y, z > 0.$$

Đến đây hoán đổi vị trí của $$y$$ và $$z$$ cho nhau rồi so sánh với đẳng thức cũ, ta được:

$$\begin{aligned}
f(y) + z &= f(z) + y, \quad \forall y, z > 0 \\
\implies f(y) - y &= f(z) - z, \quad \forall y, z > 0 \\
\implies f(y) &= y + a, \quad \forall y > 0 \text{ (với } a \text{ là hằng số)}.
\end{aligned}$$

Thay công thức trên vào đẳng thức $$f(d + f(y)) = y + d, \forall y > 0$$, ta tìm được $$a = 0$$. Thử lại thấy $$f(x) = x, \forall x > 0$$ là nghiệm hàm của bài toán. $$\square$$

*Chú ý.* Với $$n = 2023$$ ta có bài toán trong *Balkan MO Shortlist 2023*.

**Bài toán 10 (USAMO 2023).** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(x y + f(x)) = x f(y) + 2, \quad \forall x, y > 0. \qquad (11)$$

Bài toán này thực ra chỉ là một trường hợp đặc biệt của bài toán 7, khi $$g(x) = 2, \forall x > 0$$. Vì lẽ đó, sẽ là rất nhàm chán nếu "copy paste" lời giải của bài 7 vào đây. Với mong muốn giúp bạn đọc có cái nhìn đa chiều hơn về kĩ thuật sử dụng phép thế đã nêu, tác giả xin lựa chọn một cách tiếp cận khác cho bài này. Dẫu lời giải này không ngắn gọn như của bài toán 7 hay 6, song nó lại phô bày được nhiều kĩ thuật cơ bản để giải phương trình hàm như: chứng minh đơn ánh, toàn ánh, phương trình hàm Cauchy,... [2]

*Lời giải.* Giả sử tồn tại hàm $$f$$ thỏa mãn các yêu cầu bài toán.

Trong $$(11)$$ cho $$x = 1$$ và đặt $$c = f(1)$$ thì được:

$$f(y + c) = f(y) + 2, \quad \forall y > 0. \qquad (12)$$

Ta chứng minh $$f$$ là đơn ánh. Thật vậy, giả sử có $$a, b > 0$$ sao cho $$f(a) = f(b) = m$$. Trong $$(11)$$ lần lượt cho $$x = a, y = b$$ và $$x = b, y = a$$ rồi so sánh 2 đẳng thức thu được, ta thấy:

$$a m + 2 = f(a b + m) = b m + 2 \implies a = b.$$

Do đó $$f$$ là đơn ánh. Bây giờ, trong $$(11)$$ thay $$x$$ bởi $$x + \frac{2}{f(y)}$$ thì được:

$$\begin{aligned}
f\left(x y + \frac{2y}{f(y)} + f\left(x + \frac{2}{f(y)}\right)\right) &= x f(y) + 2 + 2 \\
&\stackrel{(11)}{=} f(x y + f(x)) + 2 \\
&\stackrel{(12)}{=} f(x y + f(x) + c), \quad \forall x, y > 0.
\end{aligned}$$

Mà $$f$$ là đơn ánh nên:

$$\begin{aligned}
x y + \frac{2y}{f(y)} + f\left(x + \frac{2}{f(y)}\right) &= x y + f(x) + c, \quad \forall x, y > 0 \\
\implies f\left(x + \frac{2}{f(y)}\right) &= f(x) + c - \frac{2y}{f(y)}, \quad \forall x, y > 0.
\end{aligned}$$

Đến đây cho $$x = c$$ và sử dụng $$(12)$$ thì được: $$f\left(\frac{2}{f(y)}\right) = f(c) + c - 2 - \frac{2y}{f(y)}, \forall y > 0$$. Thay ngược trở lại vào đẳng thức trước, ta được:

$$f\left(x + \frac{2}{f(y)}\right) = f(x) + f\left(\frac{2}{f(y)}\right) - f(c) - 2, \quad \forall x, y > 0.$$

Đến đây ta quan tâm tập giá trị của $$\frac{2}{f(y)}$$ khi $$y$$ chạy trong khoảng $$(0, +\infty)$$.

Bằng việc thay $$x$$ bởi $$\frac{x}{f(y)}$$ vào $$(11)$$, ta thấy hàm $$f$$ có thể nhận mọi giá trị trong khoảng $$(2, +\infty)$$. Dẫn đến $$\frac{2}{f(y)}$$ có thể nhận bất cứ giá trị nào thuộc khoảng $$(0, 1)$$. Vì vậy, ta có thể viết lại đẳng thức trên như sau:

$$f(x + z) = f(x) + f(z) - A, \quad \forall x > 0, z \in (0, 1) \quad (\text{với } A = f(c) + 2 > 0).$$

Xét ánh xạ $$g : \mathbb{R}^+ \to (-A, +\infty)$$ xác định bởi công thức: $$g(x) = f(x) - A, \forall x > 0$$. Thế thì từ đẳng thức trên ta có:

$$g(x + z) = g(x) + g(z), \quad \forall x > 0, z \in (0, 1). \qquad (13)$$

Ta sẽ chứng minh $$g(x + z) = g(x) + g(z), \forall x, z > 0$$. Đầu tiên, từ $$(13)$$ ta chứng minh được

$$g(n x) = n \cdot g(x), \quad \forall x \in (0, 1), n \in \mathbb{N}^*. \qquad (14)$$

Bây giờ, lấy 2 số thực $$x, z > 0$$ bất kỳ. Ta chọn số nguyên dương $$n$$ (đủ lớn) sao cho $$\frac{x}{n}, \frac{z}{n} < \frac{1}{2}$$, kéo theo là $$\frac{x + z}{n} < 1$$. Lúc này ta có:

$$g(x + z) = g\left(n \cdot \frac{x + z}{n}\right) \stackrel{(14)}{=} n \cdot g\left(\frac{x + z}{n}\right) \stackrel{(13)}{=} n\left[g\left(\frac{x}{n}\right) + g\left(\frac{z}{n}\right)\right] \stackrel{(14)}{=} g(x) + g(z).$$

Nói tóm lại, $$g(x + z) = g(x) + g(z), \forall x, z > 0$$. Nói riêng, ta có $$g(n x) = n g(x), \forall x > 0, n \in \mathbb{N}^*$$. Suy ra, với mỗi $$x > 0$$ ta đều có:

$$g(x) = \frac{g(n x)}{n} > \frac{-A}{n}, \quad \forall n \in \mathbb{N}^*.$$

Đến đây cho $$n \to \infty$$ ta thu được $$g(x) \ge 0$$. Như vậy $$g(x) \ge 0, \forall x > 0$$. Kết hợp với sự kiện $$g$$ là hàm cộng tính trên $$\mathbb{R}^+$$, ta suy ra $$g(x) = a x, \forall x > 0$$ ($$a$$ là hằng số).

Dẫn đến $$f(x) = a x + A, \forall x > 0$$. Thay công thức này vào $$(11)$$ ta tìm được duy nhất một nghiệm hàm của bài toán là $$f(x) = x + 1, \forall x > 0$$. $$\square$$

## 3. Các bài toán rèn luyện

**Bài 1 (VMO 2021).** Tìm tất cả hàm $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x) f(y) = f(x y - 1) + x f(y) + y f(x), \quad \forall x, y \in \mathbb{R}.$$

**Bài 2.** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(f(x) + x f(y)) = x y + f(x), \quad \forall x, y > 0.$$

**Bài 3 (Balkan MO 2022).** Tìm tất cả hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn:

$$f(y f(x)^3 + x) = x^3 f(y) + f(x), \quad \forall x, y > 0.$$

**Bài 4 (Brazil 2006).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x f(y) + f(x)) = 2f(x) + x y, \quad \forall x, y > 0.$$

**Bài 5 (Tạp chí Crux 3/2024).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x + y f(x^2)) = f(x) + x^2 f(y), \quad \forall x, y \in \mathbb{R}.$$

**Bài 6 (Balkan MO Shortlist 2017).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x + y f(x^2)) = f(x) + x f(x y), \quad \forall x, y \in \mathbb{R}.$$

**Bài 7 (Trung Quốc TST 2021).** Tìm tất cả hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x f(y) + y^3) = y f(x) + f(y)^3, \quad \forall x, y \in \mathbb{R}.$$

## Tài liệu

[1] Đội Huấn luyện viên Trường Đông miền Nam, *Đáp án Trường Đông miền Nam 2019*.

[2] Trần Nhật Quang, *Bài toán phương trình hàm trong đề thi USAMO 2023*. `https://s.net.vn/6VCv`

[3] Diễn đàn *Art of Problem Solving*. `https://artofproblemsolving.com/community`

[4] Nhóm Facebook *Hướng tới Olympic Toán VN*. `https://www.facebook.com/groups/vmo.tst/`
