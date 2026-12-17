---
layout: epsilon_article
issue_slug: "so-22"
slug: "11-hai-day-so-sinh-boi-cac-dai-luong-trung-binh"
section: "Toán học & Olympic"
title: "Hai dãy số sinh bởi các đại lượng trung bình"
author: "Trương Ngọc Đắc"
pages: "136–146"
year: 2022
lang: vi
permalink: /epsilon/so-22/hai-day-so-sinh-boi-cac-dai-luong-trung-binh/
---

*Trương Ngọc Đắc*  
*Trường THPT chuyên Lê Quý Đôn, Bình Định*

Các dãy số thông thường có dạng $$x_n = f(n)$$, trong đó $$f(x)$$ là một hàm số, hoặc cho bởi một công thức truy hồi $$x_{n+1} = f(x_1, x_2, \ldots, x_n)$$ và việc xác định công thức tổng quát của dãy số đã cho phải sử dụng đến phương trình sai phân (chương trình toán cao cấp). Trong phần này, chúng ta xét hai dãy số mà các số hạng của chúng có quan hệ đan xen nhau bởi các đại lượng trung bình và làm thế nào xác định được công thức tổng quát của dãy.

## 1. Hai dãy số xác định bởi trung bình cộng và trung bình nhân

Ta xét hai dãy số xác định bởi công thức truy hồi dạng trung bình cộng và trung bình nhân.

**Bài toán 1.** *Cho dãy số $$(u_n)$$ và $$(v_n)$$ xác định bởi*

$$\begin{cases} u_0 = a,\; v_0 = 1 \\ u_{n+1} = \dfrac{u_n + v_n}{2} \\ v_{n+1} = \sqrt{u_{n+1} \cdot v_n} \end{cases} \quad \forall n \in \mathbb{N}.$$

*Xác định công thức của hai dãy số $$(u_n)$$ và $$(v_n)$$ tùy theo tham số thực $$a \in [-1, +\infty)$$.*

Ta thấy:

- Nếu $$a = 1 \Rightarrow u_n = v_n = 1,\; \forall n \in \mathbb{N}$$.
- Nếu $$a = -1 \Rightarrow u_n = v_n = 0,\; \forall n \geqslant 2$$.
- Nếu $$a \in (-1, 1)$$ thì việc xác định các phần tử ban đầu của dãy số như: $$u_2, v_2, u_3, v_3, \ldots$$ không giúp ta xác định được quy luật để xác định được công thức của dãy số.

  Nhận thấy

  $$u_1 = \frac{u_0 + v_0}{2} = \frac{a + 1}{2} = A^2, \quad v_1 = \sqrt{u_1 \cdot v_0} = \sqrt{A^2 \cdot 1} = A, \quad A > 0.$$

  Khi đó $$a = 2A^2 - 1$$ có dạng một công thức lượng giác, ta đặt

  $$a = \cos \varphi = 2\cos^2 \frac{\varphi}{2} - 1, \quad \varphi \in (0, \pi).$$

- Số thực $$a > 1$$ đều tồn tại số thực $$m = a + \sqrt{a^2 - 1} > 1$$, $$\dfrac{1}{2}\left(m + \dfrac{1}{m}\right) = a$$.

**Lời giải.** Ta xét các trường hợp sau:

- Nếu $$a = 1 \Rightarrow u_n = v_n = 1,\; \forall n \in \mathbb{N}$$.
- Nếu $$a = -1 \Rightarrow u_n = v_n = 0,\; \forall n \in \mathbb{N}^*$$.
- Nếu $$a \in (-1, 1)$$, đặt $$a = \cos \varphi$$, với $$\varphi \in (0, \pi)$$. Khi đó

  $$u_1 = \frac{\cos \varphi + 1}{2} = \cos^2 \frac{\varphi}{2}, \quad v_1 = \sqrt{\cos^2 \frac{\varphi}{2} \cdot 1} = \cos \frac{\varphi}{2},$$

  $$u_2 = \frac{u_1 + v_1}{2} = \frac{\cos^2 \frac{\varphi}{2} + \cos \frac{\varphi}{2}}{2} = \cos \frac{\varphi}{2} \cdot \cos^2 \frac{\varphi}{2^2},$$

  $$v_2 = \sqrt{u_2 v_1} = \sqrt{\cos \frac{\varphi}{2} \cdot \cos^2 \frac{\varphi}{2^2} \cdot \cos \frac{\varphi}{2}} = \cos \frac{\varphi}{2} \cdot \cos \frac{\varphi}{2^2}.$$

  Từ đó ta dự đoán và chứng minh bằng phương pháp quy nạp

  $$\begin{cases} u_n = \cos \dfrac{\varphi}{2} \cdot \cos \dfrac{\varphi}{2^2} \cdot \cos \dfrac{\varphi}{2^3} \cdots \cos^2 \dfrac{\varphi}{2^n} \\ v_n = \cos \dfrac{\varphi}{2} \cdot \cos \dfrac{\varphi}{2^2} \cdot \cos \dfrac{\varphi}{2^3} \cdots \cos \dfrac{\varphi}{2^n} \end{cases} \quad \forall n \in \mathbb{N}^*$$

  $$\Leftrightarrow \begin{cases} u_n = \dfrac{1}{2^n} \sin \varphi \cot \dfrac{\varphi}{2^n} \\ v_n = \dfrac{1}{2^n} \sin \varphi \dfrac{1}{\sin \frac{\varphi}{2^n}} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{1}$$

  Thật vậy, với $$n = 1, n = 2$$ thì $$(1)$$ đúng. Giả sử công thức $$(1)$$ đúng đến $$n \geqslant 2$$.

  Từ công thức truy hồi của hai dãy số và áp dụng giả thiết quy nạp, ta có:

  $$u_{n+1} = \frac{u_n + v_n}{2} = \frac{1}{2} \left(\frac{1}{2^n} \sin \varphi \cot \frac{\varphi}{2^n} + \frac{1}{2^n} \sin \varphi \frac{1}{\sin \frac{\varphi}{2^n}}\right) = \frac{1}{2^{n+1}} \sin \varphi \left(\frac{\cos \frac{\varphi}{2^n} + 1}{\sin \frac{\varphi}{2^n}}\right)$$

  $$= \frac{1}{2^{n+1}} \sin \varphi \frac{2\cos^2 \frac{\varphi}{2^{n+1}}}{2 \sin \frac{\varphi}{2^{n+1}} \cos \frac{\varphi}{2^{n+1}}} = \frac{1}{2^{n+1}} \sin \varphi \cot \frac{\varphi}{2^{n+1}}.$$

  Tương tự, ta cũng có:

  $$v_{n+1} = \sqrt{u_{n+1} v_n} = \sqrt{\frac{1}{2^{n+1}} \sin \varphi \cot \frac{\varphi}{2^{n+1}} \cdot \frac{1}{2^n} \sin \varphi \frac{1}{\sin \frac{\varphi}{2^n}}}$$

  $$= \sqrt{\frac{1}{2^{n+1}} \sin \varphi \frac{\cos \frac{\varphi}{2^{n+1}}}{\sin \frac{\varphi}{2^{n+1}}} \cdot \frac{1}{2^n} \sin \varphi \frac{1}{2 \sin \frac{\varphi}{2^{n+1}} \cos \frac{\varphi}{2^{n+1}}}} = \frac{1}{2^{n+1}} \sin \varphi \frac{1}{\sin \frac{\varphi}{2^{n+1}}}.$$

  Vậy theo nguyên lý quy nạp, công thức $$(1)$$ đúng với mọi $$n$$ nguyên dương.

  Chú ý công thức $$(1)$$ cũng đúng khi $$n = 0$$.

- Nếu $$a \in (1, +\infty)$$. Khi đó tồn tại số thực

  $$m = a + \sqrt{a^2 - 1} > 1, \quad \frac{1}{2}\left(m + \frac{1}{m}\right) = a \Rightarrow u_1 = \frac{1 + \frac{1}{2}\left(m + \frac{1}{m}\right)}{2} = \left(\frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right)^2.$$

  $$v_1 = \frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}.$$

  $$u_2 = \frac{u_1 + v_1}{2} = \frac{1}{2}\left[\left(\frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right)^2 + \left(\frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right)\right] = \left(\frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right) \cdot \left(\frac{m^{\frac{1}{2^2}} + \frac{1}{m^{\frac{1}{2^2}}}}{2}\right)^2.$$

  $$v_2 = \sqrt{u_2 v_1} = \left(\frac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right) \cdot \left(\frac{m^{\frac{1}{2^2}} + \frac{1}{m^{\frac{1}{2^2}}}}{2}\right).$$

  Khi đó, ta dự đoán và chứng minh bằng phương pháp quy nạp:

  $$\begin{cases} u_n = \left(\dfrac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right) \cdot \left(\dfrac{m^{\frac{1}{2^2}} + \frac{1}{m^{\frac{1}{2^2}}}}{2}\right) \cdots \left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{2}\right)^2 \\ v_n = \left(\dfrac{m^{\frac{1}{2}} + \frac{1}{m^{\frac{1}{2}}}}{2}\right) \cdot \left(\dfrac{m^{\frac{1}{2^2}} + \frac{1}{m^{\frac{1}{2^2}}}}{2}\right) \cdots \left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{2}\right) \end{cases} \quad \forall n \in \mathbb{N}^*$$

  $$\Leftrightarrow \begin{cases} u_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \\ v_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \end{cases} \quad \forall n \in \mathbb{N}^* \tag{2}$$

  Thật vậy, với $$n = 1, n = 2$$ thì $$(2)$$ đúng. Giả sử công thức $$(2)$$ đúng đến $$n \geqslant 2$$. Từ công thức truy hồi của hai dãy số và áp dụng giả thiết quy nạp, ta có:

  $$u_{n+1} = \frac{u_n + v_n}{2} = \frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)\left(\frac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}} + 2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right)$$

  $$= \frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)\frac{\left(m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}\right)^2}{\left(m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}\right)\left(m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}\right)}$$

  $$= \frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)\left(\frac{m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}}{m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}}\right).$$

  $$v_{n+1} = \sqrt{u_{n+1} v_n} = \sqrt{\frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)\left(\frac{m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}}{m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}}\right) \cdot \frac{1}{2^n}\left(\frac{m - \frac{1}{m}}{2}\right)\left(\frac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right)}$$

  $$= \sqrt{\frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)^2\left(\frac{m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}}{m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}}\right) \cdot \frac{1}{2^{n+1}}\left(\frac{4}{\left(m^{\frac{1}{2^{n+1}}} + \frac{1}{m^{\frac{1}{2^{n+1}}}}\right)\left(m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}\right)}\right)}$$

  $$= \frac{1}{2^{n+1}}\left(\frac{m - \frac{1}{m}}{2}\right)\left(\frac{2}{m^{\frac{1}{2^{n+1}}} - \frac{1}{m^{\frac{1}{2^{n+1}}}}}\right).$$

  Vậy theo nguyên lý quy nạp, công thức $$(2)$$ đúng với mọi $$n$$ nguyên dương.

  Lưu ý công thức $$(2)$$ cũng đúng khi $$n = 0$$. $$\square$$

## 2. Hai dãy số xác định bởi trung bình điều hòa và trung bình nhân

Xét hai dãy số xác định bởi hệ công thức truy hồi dạng trung bình điều hòa và trung bình nhân

**Bài toán 2.** *Cho dãy số $$(u_n)$$ và $$(v_n)$$ xác định bởi*

$$\begin{cases} u_0 = a,\; v_0 = 1 \\ u_{n+1} = \dfrac{2u_n v_n}{u_n + v_n} \\ v_{n+1} = \sqrt{u_{n+1} \cdot v_n} \end{cases} \quad \forall n \in \mathbb{N}$$

*Xác định công thức của hai dãy số $$(u_n)$$ và $$(v_n)$$ tùy theo tham số thực dương $$a$$.*

**Phân tích**

- Hai dãy số này được xác định bởi hệ công thức truy hồi dạng trung bình điều hòa và trung bình nhân là một dạng mới, để xác định được công thức của hai dãy đòi hỏi học sinh phải có kỹ năng thực hiện thành thạo các phép biến đổi.
- Nhưng với cách nhìn của *bài toán 1*, ta thực hiện phép biến đổi:

  $$u_{n+1} = \frac{2}{\frac{1}{u_n} + \frac{1}{v_n}}, \quad \frac{1}{v_{n+1}} = \sqrt{\frac{1}{u_{n+1}} \cdot \frac{1}{v_n}}.$$

- Ta đặt $$\dfrac{1}{u_n} = x_n$$, $$\dfrac{1}{v_n} = y_n$$, $$\forall n \in \mathbb{N}$$. Khi đó, ta có

  $$\begin{cases} x_0 = \dfrac{1}{a},\; y_0 = 1 \\ x_{n+1} = \dfrac{x_n + y_n}{2} \\ y_{n+1} = \sqrt{x_{n+1} \cdot y_n} \end{cases} \quad \forall n \in \mathbb{N}.$$

- Hoàn toàn tương tự cách giải *bài toán 1*, ta thực hiện lời giải *bài toán 2*.

**Lời giải.** Ta đặt $$\dfrac{1}{u_n} = x_n$$, $$\dfrac{1}{v_n} = y_n$$, $$\forall n \in \mathbb{N}$$ hai dãy đã cho trở thành

$$\begin{cases} x_0 = \dfrac{1}{a},\; y_0 = 1 \\ x_{n+1} = \dfrac{x_n + y_n}{2} \\ y_{n+1} = \sqrt{x_{n+1} \cdot y_n} \end{cases}, \quad \forall n \in \mathbb{N}.$$

Theo *bài toán 1*, ta xét các trường hợp sau:

- Nếu $$a = 1 \Rightarrow x_n = y_n = 1,\; \forall n \in \mathbb{N} \Rightarrow u_n = v_n = 1,\; \forall n \in \mathbb{N}$$.
- Nếu $$a \in (1, +\infty) : a = \dfrac{1}{\cos \varphi},\; \varphi \in \left(0, \dfrac{\pi}{2}\right)$$, thì

  $$\begin{cases} x_n = \dfrac{1}{2^n} \sin \varphi \cot \dfrac{\varphi}{2^n} \\ y_n = \dfrac{1}{2^n} \sin \varphi \dfrac{1}{\sin \frac{\varphi}{2^n}} \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Vậy công thức xác định hai dãy số

  $$\begin{cases} u_n = 2^n \cdot \tan \dfrac{\varphi}{2^n} \cdot \dfrac{1}{\sin \varphi} \\ v_n = 2^n \cdot \sin \dfrac{\varphi}{2^n} \cdot \dfrac{1}{\sin \varphi} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{3}$$

  Chú ý công thức $$(3)$$ cũng đúng khi $$n = 0$$.

- Nếu $$a \in (0, 1) \Rightarrow \dfrac{1}{a} = b \in (1, +\infty)$$. Theo *bài toán 1*, tồn tại số thực $$m = b + \sqrt{b^2 - 1} > 1$$ và

  $$\begin{cases} x_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \\ y_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Vậy công thức xác định hai dãy số $$(u_n)$$ và $$(v_n)$$

  $$\begin{cases} u_n = 2^n\left(\dfrac{2}{m - \frac{1}{m}}\right)\left(\dfrac{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}\right) \\ v_n = 2^n\left(\dfrac{2}{m - \frac{1}{m}}\right)\left(\dfrac{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}{2}\right) \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Chú ý công thức trên cũng đúng khi $$n = 0$$. $$\square$$

## 3. Hai dãy số xác định bởi trung bình bình phương và trung bình nhân

Xét hai dãy số xác định bởi công thức truy hồi dạng trung bình bình phương và trung bình nhân

**Bài toán 3.** *Cho dãy số $$(u_n)$$ và $$(v_n)$$ xác định bởi*

$$u_0 = a,\; v_0 = 1,\quad u_{n+1} = \sqrt{\frac{u_n^2 + v_n^2}{2}},\quad v_{n+1} = \sqrt{u_{n+1} \cdot v_n},\quad \forall n \in \mathbb{N}.$$

*Xác định công thức của hai dãy số $$(u_n)$$ và $$(v_n)$$ tùy theo tham số thực dương $$a$$.*

**Phân tích**

- Nếu biến đổi thông thường để tìm ra quy luật xác định công thức hai dãy số là việc làm rất phức tạp và khó thực hiện được.
- Nhưng với giả thiết đã cho, ta nhận thấy các số hạng của hai dãy số đều dương và thực hiện phép biến đổi:

  $$u_{n+1}^2 = \frac{u_n^2 + v_n^2}{2},\quad v_{n+1}^2 = \sqrt{u_{n+1}^2 \cdot v_n^2},\quad \forall n \in \mathbb{N}.$$

  Và đặt $$u_n^2 = x_n$$, $$v_n^2 = y_n$$, $$\forall n \in \mathbb{N}$$, theo *bài toán 1*, ta có lời giải sau.

**Lời giải.** Ta xét các trường hợp sau:

- Nếu $$a = 1 \Rightarrow u_n = v_n = 1,\; \forall n \in \mathbb{N}$$.
- Nếu $$a \in (0, 1)$$. Từ công thức truy hồi của hai dãy số, ta nhận thấy $$u_n > 0$$, $$v_n > 0$$, $$\forall n \in \mathbb{N}^*$$ và

  $$u_{n+1}^2 = \frac{u_n^2 + v_n^2}{2},\quad v_{n+1}^2 = \sqrt{u_{n+1}^2 \cdot v_n^2},\quad \forall n \in \mathbb{N}.$$

  Đặt $$u_n^2 = x_n$$, $$v_n^2 = y_n$$, $$\forall n \in \mathbb{N}$$

  $$\Rightarrow x_0 = a^2,\; y_0 = 1,\; x_{n+1} = \frac{x_n + y_n}{2},\; y_{n+1} = \sqrt{x_{n+1} \cdot y_n},\quad \forall n \in \mathbb{N} \tag{4}$$

  Theo *bài toán 1*, ta có

  $$x_0 = a^2 = \cos \varphi,\quad \varphi \in \left(0, \frac{\pi}{2}\right),$$

  và công thức xác định hai dãy số

  $$\begin{cases} x_n = \dfrac{1}{2^n} \sin \varphi \cot \dfrac{\varphi}{2^n} \\ y_n = \dfrac{1}{2^n} \sin \varphi \dfrac{1}{\sin \frac{\varphi}{2^n}} \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Từ đó, suy ra công thức xác định dãy số $$(u_n)$$ và $$(v_n)$$

  $$\begin{cases} u_n = \sqrt{\dfrac{1}{2^n} \sin \varphi \cot \dfrac{\varphi}{2^n}} \\ v_n = \sqrt{\dfrac{1}{2^n} \sin \varphi \dfrac{1}{\sin \frac{\varphi}{2^n}}} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{5}$$

  Chú ý công thức $$(5)$$ cũng đúng khi $$n = 0$$ khi $$a \in (0, 1)$$.

- Nếu $$a > 1 \rightarrow a^2 \in (1, +\infty) \Rightarrow \exists m \in \mathbb{R} : m = a^2 + \sqrt{a^4 - 1} > 1$$, $$\dfrac{1}{2}\left(m + \dfrac{1}{m}\right) = a^2$$.

  Theo *bài toán 1*, ta có công thức $$(4)$$ xác định hai dãy số $$(x_n), (y_n)$$

  $$\begin{cases} x_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \\ y_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Suy ra công thức xác định dãy số $$(u_n)$$ và $$(v_n)$$

  $$\begin{cases} u_n = \sqrt{\dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right)} \\ v_n = \sqrt{\dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right)} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{6}$$

  Chú ý công thức $$(6)$$ cũng đúng khi $$n = 0$$ khi $$a > 1$$. $$\square$$

## 4. Hai dãy số xác định bởi tựa trung bình bình phương và trung bình nhân

Ta xét hai dãy số xác định bởi hệ công thức truy hồi dạng tựa trung bình bình phương và trung bình nhân

**Bài toán 4.** *Cho dãy số $$(u_n)$$ và $$(v_n)$$ xác định bởi*

$$u_0 = a,\; v_0 = 1,\; u_{n+1} = \frac{u_n v_n}{\sqrt{\frac{u_n^2 + v_n^2}{2}}},\; v_{n+1} = \sqrt{u_{n+1} \cdot v_n},\quad \forall n \in \mathbb{N}.$$

*Xác định công thức của hai dãy số $$(u_n)$$ và $$(v_n)$$ tùy theo tham số thực dương $$a$$.*

**Phân tích**

- Hai dãy số có các số hạng quan hệ đan xen giữa tựa trung bình bình phương và trung bình nhân, để xác định được công thức của hai dãy số là một việc làm rất khó.
- Nhưng nếu biến đổi hai công thức truy hồi của dãy về dạng

  $$\frac{1}{u_{n+1}^2} = \frac{\frac{1}{u_n^2} + \frac{1}{v_n^2}}{2},\quad \frac{1}{v_{n+1}^2} = \sqrt{\frac{1}{u_{n+1}^2 \cdot v_n^2}},\quad \forall n \in \mathbb{N},$$

  và sử dụng phép đặt đưa về *bài toán 1*.

**Lời giải.** Ta xét các trường hợp sau:

- Nếu $$a = 1 \Rightarrow u_n = v_n = 1,\; \forall n \in \mathbb{N}$$.
- Nếu $$a \in (1, +\infty) : a^2 = \dfrac{1}{\cos \varphi}$$, $$\varphi \in \left(0, \dfrac{\pi}{2}\right)$$. Từ công thức truy hồi của hai dãy số, ta nhận thấy $$u_n > 0$$, $$v_n > 0$$, $$\forall n \in \mathbb{N}^*$$ và

  $$\frac{1}{u_{n+1}^2} = \frac{\frac{1}{u_n^2} + \frac{1}{v_n^2}}{2},\quad \frac{1}{v_{n+1}^2} = \sqrt{\frac{1}{u_{n+1}^2 \cdot v_n^2}},\quad \forall n \in \mathbb{N}.$$

  Ta đặt $$u_n^2 = \dfrac{1}{x_n}$$, $$v_n^2 = \dfrac{1}{y_n}$$, $$\forall n \in \mathbb{N}$$

  $$\Rightarrow x_0 = \frac{1}{a^2},\; y_0 = 1,\; x_{n+1} = \frac{x_n + y_n}{2},\; y_{n+1} = \sqrt{x_{n+1} \cdot y_n},\quad \forall n \in \mathbb{N} \tag{7}$$

  Theo *bài toán 1*, từ $$(7)$$ công thức xác định hai dãy số $$(x_n), (y_n)$$

  $$\begin{cases} x_n = \dfrac{1}{2^n} \sin \varphi \cot \dfrac{\varphi}{2^n} \\ y_n = \dfrac{1}{2^n} \sin \varphi \dfrac{1}{\sin \frac{\varphi}{2^n}} \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Từ đó, suy ra công thức xác định hai dãy số $$(u_n)$$ và $$(v_n)$$

  $$\begin{cases} u_n = \sqrt{\dfrac{2^n \cdot \tan \frac{\varphi}{2^n}}{\sin \varphi}} \\ v_n = \sqrt{\dfrac{2^n \cdot \sin \frac{\varphi}{2^n}}{\sin \varphi}} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{8}$$

  Chú ý công thức $$(8)$$ cũng đúng khi $$n = 0$$ khi $$a > 1$$.

- Nếu $$a \in (0, 1)$$, thì $$\dfrac{1}{a^2} \in (1, +\infty)$$, tồn tại số thực

  $$m = \frac{1 + \sqrt{1 - a^4}}{a^2} > 1 : \frac{m^2 + 1}{2m} = \frac{1}{a^2}.$$

  Theo *bài toán 1*, từ $$(7)$$ ta có công thức xác định hai dãy số $$(x_n), (y_n)$$

  $$\begin{cases} x_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \\ y_n = \dfrac{1}{2^n}\left(\dfrac{m - \frac{1}{m}}{2}\right)\left(\dfrac{2}{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}\right) \end{cases} \quad \forall n \in \mathbb{N}^*$$

  Từ đó, suy ra công thức xác định dãy số $$(u_n)$$ và $$(v_n)$$

  $$\begin{cases} u_n = \sqrt{2^n\left(\dfrac{2}{m - \frac{1}{m}}\right)\left(\dfrac{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}{m^{\frac{1}{2^n}} + \frac{1}{m^{\frac{1}{2^n}}}}\right)} \\ v_n = \sqrt{2^n\left(\dfrac{2}{m - \frac{1}{m}}\right)\left(\dfrac{m^{\frac{1}{2^n}} - \frac{1}{m^{\frac{1}{2^n}}}}{2}\right)} \end{cases} \quad \forall n \in \mathbb{N}^* \tag{9}$$

  Chú ý công thức $$(9)$$ cũng đúng khi $$n = 0$$ khi $$a \in (0, 1)$$. $$\square$$

## 5. Kết luận

Qua các bài toán trên ta thấy nếu ta chọn các giá trị đặc biệt của tham số $$a$$ thì việc xác định công thức của hai dãy số hoặc tìm giới hạn của các dãy số ta được những bài toán về dãy số có tính chất "đẹp".

Khi biết được công thức xác định dãy số, ta xây dựng các bài toán về tính chất các phần tử của dãy số hoặc xác định giới hạn của các dãy số, tạo lớp bài tập về dãy số thêm phong phú, tạo hứng thú cho các em học sinh có năng khiếu về toán say mê nghiên cứu.

## Tài liệu tham khảo

[1] V. Adiyasuren (2010), *A Note on integral inequalities involving several convex function*, web: `iom.num.edu.mn/journal/2010/V.Adiyasuren.pdf`.

[2] Nguyễn Văn Mậu (2002), *Một số bài toán chọn lọc về dãy số*, NXB Giáo Dục.

[3] Nguyễn Văn Mậu (1997), *Phương trình hàm*, NXB Giáo Dục.
