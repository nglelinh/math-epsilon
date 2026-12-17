---
layout: epsilon_article
issue_slug: "so-04"
slug: "02-xap-xi-diophantine-va-lien-phan-so"
section: "Số học"
title: "Xấp xỉ Diophantine và liên phân số"
author: "Lý Ngọc Tuệ"
pages: "25–36"
year: 2015
lang: vi
permalink: /epsilon/so-04/xap-xi-diophantine-va-lien-phan-so/
---

**Lý Ngọc Tuệ** *(Đại học South Florida, Mỹ)*

Trong bài này, chúng tôi giới thiệu một số kết quả cơ bản của lý thuyết xấp xỉ Diophantine trên tập số thực $$\mathbb{R}$$, cùng với một trong những công cụ mạnh nhất của nó: Liên phân số.

## 1. Xấp xỉ Diophantine là gì?

Lý thuyết xấp xỉ Diophantine có thể bắt đầu với câu hỏi/vấn đề cơ bản sau:

**Câu hỏi 1.1.** *Mỗi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$ có thể được xấp xỉ bởi các số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ tốt đến thế nào?*

Vì tập hợp các số hữu tỉ dày đặc trong tập các số thực, ta có được kết luận đầu tiên:

**Quan sát 1.2.** *Gọi $$x \in \mathbb{R} \setminus \mathbb{Q}$$ là một số vô tỉ bất kỳ. Với mọi $$\varepsilon > 0$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \varepsilon.$$

Vậy ta có thể lượng hóa được độ dày đặc của tập số hữu tỉ trong tập số thực không? Để làm được như vậy, ta cần phải có cách đo độ phức tạp của các số hữu tỉ, và ước lượng mức độ dày đặc của tập số hữu tỉ theo độ phức tạp ấy. Lưu ý rằng vì ta đo độ dày đặc, nên với mỗi số hữu tỉ $$\frac{p}{q}$$, độ lớn của mẫu số $$q$$ đóng vai trò quan trọng hơn là tử số $$p$$. Vì thế một trong những cách đơn giản nhất để đo độ phức tạp của phân số $$\frac{p}{q}$$ là giá trị tuyệt đối $$\lvert q\rvert$$ của mẫu số. Để cho đơn giản, ta sẽ giả sử là phân số $$\frac{p}{q}$$ có mẫu số dương $$q > 0$$. Vì hai phân số có mẫu số bằng $$q$$ liên tiếp cách nhau đúng bằng $$\frac{1}{q}$$, ta có được:

**Quan sát 1.3.** *Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{2q}.$$

Câu hỏi tiếp theo được đặt ra là: hàm số $$\frac{1}{2q}$$ trong Quan sát 1.3 đã là tối ưu chưa? Hay nói một cách khác, ta có thể xấp xỉ số vô tỉ tốt hơn Quan sát 1.3 được không? Nhà toán học vĩ đại Leonhard Euler đã trả lời câu hỏi này vào năm 1748 khi ông phát triển lý thuyết về liên phân số với định lý sau đây:

**Định lý 1.4** *(Euler 1748 [3]).* *Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2}. \qquad (1.1)$$

**Lưu ý 1.5.** Định lý 1.4 thường được gọi là Định lý Dirichlet theo tên của nhà toán học Peter Gustav Lejeune Dirichlet mặc dù ông chứng minh lại kết quả này gần 100 năm sau Euler. Tuy nhiên cách chứng minh của Dirichlet vừa đơn giản hơn, vừa giúp mở rộng Định lý 1.4 ra các không gian khác. Chúng ta sẽ quay trở lại với phương pháp của Dirichlet sau.

Trong các phần tiếp theo, chúng ta sẽ giới thiệu về liên phân số, một trong những công cụ mạnh nhất của lý thuyết xấp xỉ Diophantine trên tập số thực $$\mathbb{R}$$, và chứng minh Định lý 1.4. Liên phân số đã được đề cập đến trong số đầu tiên của Epsilon bởi Nguyễn Hùng Sơn [8]. Một số tài liệu tham khảo khác của phần này: Davenport [1, Chương IV], Hardy & Wright [4, Chương X], Khintchine [6], Niven & Zuckerman [9, Chương 7], và Schmidt [10, Chương I].

## 2. Liên phân số đơn hữu hạn và số hữu tỉ

Một *liên phân số hữu hạn* có độ dài $$(n + 1)$$ là một biểu thức có dạng:

$$[a_0; a_1, \dots, a_n] := a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{\ddots + \cfrac{1}{a_n}}}}.$$

với một dãy số thực hữu hạn $$a_0 \in \mathbb{R}$$, $$a_1, a_2, \dots, a_n \in \mathbb{R} \setminus \{0\}$$.

Khi $$a_0 \in \mathbb{Z}$$, $$a_1, \dots, a_n \in \mathbb{N}$$, ta gọi biểu thức dạng như trên là một *liên phân số đơn hữu hạn*.

Tuy trông có vẻ phức tạp, nhưng thật ra liên phân số đơn hữu hạn bắt nguồn từ thuật toán chia số nguyên Euclid như sau: Xét phân số $$\frac{p}{q}$$ ở dạng tối giản, đặt $$u_0 = p, u_1 = q$$ (trong bản in viết $$u_1 = p$$) và áp dụng thuật toán Euclid, ta có được:

$$\begin{aligned}
u_0 &= u_1 a_0 + u_2, & 1 \le u_2 < u_1 \\
u_1 &= u_2 a_1 + u_3, & 1 \le u_3 < u_2 \\
&\;\;\vdots \\
u_{n-1} &= u_n a_{n-1} + u_{n+1}, & 1 \le u_{n+1} < u_n \\
u_n &= u_{n+1} a_n
\end{aligned}$$

Với $$0 \le i \le n$$, đặt $$\xi_i = \frac{u_i}{u_{i+1}}$$, ta có được mối quan hệ sau đây:

$$\xi_i = a_i + \frac{1}{\xi_{i+1}} \quad \text{với } 0 \le i \le n - 1, \quad \text{và} \quad \xi_n = a_n.$$

Thay thế lần lượt vào phân số ban đầu, ta sẽ có:

$$\frac{p}{q} = \xi_0 = a_0 + \frac{1}{\xi_1} = a_0 + \cfrac{1}{a_1 + \cfrac{1}{\xi_2}} = \dots = a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{\ddots + \cfrac{1}{a_n}}}} = [a_0; a_1, \dots, a_n].$$

**Lưu ý 2.1.** Định nghĩa trên của $$\xi_i$$ tương đương với $$\xi_i = [a_i; a_{i+1}, \dots, a_n]$$.

**Bài tập 2.2.** Áp dụng phép chia Dirichlet để viết các phân số $$\frac{355}{113}$$ và $$\frac{113}{355}$$ thành các liên phân số đơn hữu hạn.

**Bài tập 2.3.** Cho $$a_0$$ là một số thực, $$a_1, \dots, a_n$$, và $$c$$ là các số thực $$> 0$$. So sánh $$[a_0; a_1, \dots, a_n + c]$$ với $$[a_0; a_1, \dots, a_n]$$.

**Bổ đề 2.4.** *Một số tính chất của liên phân số hữu hạn:*

*(i) Với mọi $$1 \le m \le n$$: $$[a_0; a_1, \dots, a_n] = [a_0; a_1, \dots, a_{m-1}, [a_m; a_{m+1}, \dots, a_n]]$$.*

*(ii) Trong liên phân số đơn $$[a_0; a_1, \dots, a_n]$$, nếu như $$a_n > 1$$ thì:*

$$[a_0; a_1, \dots, a_n] = [a_0; a_1, \dots, a_n - 1, 1].$$

Như vậy, (hiển nhiên) mỗi liên phân số đơn hữu hạn cho ta một số hữu tỉ, và theo chiều ngược lại, mỗi số hữu tỉ ngoài $$0$$ và $$1$$ cho ta **ít nhất** $$2$$ liên phân số. Và thực chất đấy là $$2$$ cách duy nhất để biểu diễn một số hữu tỉ dưới dạng liên phân số đơn hữu hạn:

**Định lý 2.5.** *Cho $$2$$ liên phân số đơn hữu hạn bất kỳ $$[a_0; a_1, \dots, a_n]$$ và $$[b_0; b_1, \dots, b_m]$$ sao cho $$a_n > 1$$ và $$b_m > 1$$. Nếu như $$[a_0; a_1, \dots, a_n] = [b_0; b_1, \dots, b_m]$$ thì $$n = m$$ và $$a_i = b_i$$ với mọi $$i = 0, 1, \dots, n$$.*

*Chứng minh.* Với $$0 \le i \le n$$ và $$0 \le j \le m$$, đặt:

$$\xi_i = [a_i; a_{i+1}, \dots, a_n] \quad \text{và} \quad \gamma_j = [b_j; b_{j+1}, \dots, b_m].$$

Khi ấy, giả thuyết $$[a_0; a_1, \dots, a_n] = [b_0; b_1, \dots, b_m]$$ có thể được viết lại thành $$\xi_0 = \gamma_0$$.

Vì $$\xi_i = a_i + \frac{1}{\xi_{i+1}}$$ với $$0 \le i \le n - 1$$, và $$\xi_n = a_n$$:

$$\xi_{i+1} > 1 \quad \text{và} \quad a_i = \lfloor \xi_i \rfloor \quad \text{với mọi } 0 \le i \le n - 1.$$

Tương tự:

$$\gamma_{i+1} > 1 \quad \text{và} \quad b_i = \lfloor \gamma_i \rfloor \quad \text{với mọi } 0 \le i \le m - 1.$$

Giả sử với một $$0 \le i < \min\{n, m\}$$ bất kỳ sao cho $$\xi_i = \gamma_i$$, ta có được:

$$a_i = \lfloor \xi_i \rfloor = \lfloor \gamma_i \rfloor = b_i \quad \text{và} \quad \frac{1}{\xi_{i+1}} = \xi_i - a_i = \gamma_i - b_i = \frac{1}{\gamma_{i+1}}.$$

Điều đó dẫn đến: $$\xi_{i+1} = \gamma_{i+1}$$ và $$a_{i+1} = b_{i+1}$$. Theo quy nạp, ta có được $$\xi_i = \gamma_i$$ và $$a_i = b_i$$ với mọi $$0 \le i \le \min\{n, m\}$$.

Giả sử như $$n > m$$. Khi đấy

$$\xi_m = a_m + \frac{1}{\xi_{m+1}} > a_m = b_m = \gamma_m$$

trái với điều ta vừa chứng minh. Vậy $$n = m$$ và $$a_i = b_i$$ với mọi $$0 \le i \le n$$. $$\square$$

Áp dụng định lý trên, ta có được mối tương quan giữa số hữu tỉ và liên phân số đơn hữu hạn như sau:

**Định lý 2.6.** *Mỗi liên phân số đơn hữu hạn đại diện cho $$1$$ số hữu tỉ, và ngược lại, mỗi số hữu tỉ khác $$0$$ và $$1$$ có thể được biểu diễn bằng đúng $$2$$ liên phân số đơn hữu hạn.*

## 3. Liên phân số đơn vô hạn và số vô tỉ

Cho một dãy $$a_0, a_1, a_2, \dots$$ với $$a_0 \in \mathbb{Z}$$, $$a_i \in \mathbb{N}$$ với mọi $$i \ge 1$$. Để định nghĩa được liên phân số đơn vô hạn, đầu tiên ta phải chứng minh rằng dãy các liên phân số đơn hữu hạn tạo bởi $$n$$ phần tử đầu tiên hội tụ. Với mọi $$n \ge 0$$, liên phân số đơn hữu hạn $$[a_0; a_1, \dots, a_n]$$ được gọi là *phân số hội tụ thứ $$n$$*. Tử số và mẫu số của phân số hội tụ thứ $$n$$ có thể được tính theo công thức quy hồi như sau:

$$\begin{aligned}
p_{-2} &= 0, & p_{-1} &= 1, & p_i &= a_i p_{i-1} + p_{i-2}, & \text{với } i \ge 0 \\
q_{-2} &= 1, & q_{-1} &= 0, & q_i &= a_i q_{i-1} + q_{i-2}, & \text{với } i \ge 0
\end{aligned} \qquad (3.1)$$

**Bổ đề 3.1.** *Với mọi $$n \ge 0$$,*

$$\frac{p_n}{q_n} = [a_0; a_1, \dots, a_n].$$

*Chứng minh.* Ta sẽ chứng minh bổ đề bằng quy nạp theo độ dài $$n$$. Dễ dàng có thể kiểm tra được điều kiện ban đầu cho $$n = 0$$ và $$n = 1$$. Giả sử bổ đề đúng cho **mọi** liên phân số đơn hữu hạn với độ dài $$n = k$$. Gọi $$p_n, q_n$$ có được từ công thức (3.1) với dãy $$a_0, a_1, \dots$$ và $$p'_n, q'_n$$ dựa theo dãy $$a_1, a_2, \dots$$.

**Bài tập 3.2.** Chứng minh rằng với mọi $$n \ge 1$$,

$$p_n = a_0 p'_{n-1} + q'_{n-1} \quad \text{và} \quad q_n = p'_{n-1}.$$

**Bài tập 3.3.** Áp dụng Bài tập 3.2 để chứng minh Bổ đề 3.1. $$\square$$

**Bài tập 3.4.** Tìm tất cả các phân số hội tụ của $$\frac{43}{13}$$.

**Bổ đề 3.5.**
*(i) Với mọi $$n \ge 0$$:*

$$p_{n+1}q_n - p_n q_{n+1} = (-1)^n \quad \text{và} \quad \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n q_{n+1}}.$$

*(ii) Với mọi $$n \ge 0$$:*

$$p_{n+2}q_n - p_n q_{n+2} = (-1)^n a_n \quad \text{và} \quad \frac{p_{n+2}}{q_{n+2}} - \frac{p_n}{q_n} = \frac{(-1)^n a_n}{q_n q_{n+2}}.$$

**Bài tập 3.6.** Chứng minh Bổ đề 3.5 (trong bản in ghi bổ đề 2.6).

Một số hệ quả đơn giản nhưng quan trọng của Bổ đề 3.5 như sau:

**Hệ quả 3.7.**
*(i) Với mọi $$n \ge 0$$, $$p_n$$ và $$q_n$$ nguyên tố cùng nhau, hay nói cách khác, phân số $$\frac{p_n}{q_n}$$ là phân số tối giản.*

*(ii) Dãy các phân số hội tụ thỏa mãn tính chất sau:*

$$\frac{p_0}{q_0} < \frac{p_2}{q_2} < \frac{p_4}{q_4} < \dots < \frac{p_5}{q_5} < \frac{p_3}{q_3} < \frac{p_1}{q_1}.$$

Lưu ý rằng vì $$a_n \ge 1$$ với $$n \ge 1$$, dãy $$q_n$$ là dãy tăng thực sự: $$q_1 < q_2 < \dots$$, và vì thế $$\lim_{n \to \infty} q_n = \infty$$. Áp dụng Bổ đề 3.5, ta có được dãy $$\frac{p_n}{q_n}$$ là một dãy Cauchy:

**Định lý 3.8.** *Với mọi dãy $$a_0, a_1, a_2, \dots$$ với $$a_0 \in \mathbb{Z}$$, $$a_n \in \mathbb{N}$$, $$n \ge 1$$, giới hạn*

$$\lim_{n \to \infty} [a_0; a_1, \dots, a_n]$$

*tồn tại.*

Một *liên phân số đơn vô hạn* từ dãy $$a_0, a_1, \dots$$ được định nghĩa là giới hạn có được trong Định lý 3.8:

$$[a_0; a_1, \dots] := \lim_{n \to \infty} [a_0; a_1, \dots, a_n]. \qquad (3.2)$$

Mối tương quan giữa liên phân số đơn vô hạn và số vô tỉ được tổng kết lại trong định lý sau của Euler:

**Định lý 3.9** *(Euler 1748).* *Mỗi số vô tỉ $$\xi \in \mathbb{R} \setminus \mathbb{Q}$$ có thể được biểu diễn bằng duy nhất một liên phân số đơn vô hạn $$[a_0; a_1, a_2, \dots]$$. Và ngược lại, mỗi liên phân số đơn vô hạn $$[a_0; a_1, \dots]$$ đại diện cho một số vô tỉ duy nhất.*

Ta sẽ chứng minh định lý trên từng bước một qua ba bổ đề sau:

**Bổ đề 3.10** *(Thuật toán Euler).* *Giả sử $$\xi \in \mathbb{R} \setminus \mathbb{Q}$$ là một số vô tỉ bất kì. Đặt $$\xi_0 = \xi$$. Định nghĩa hai dãy $$\xi_n \in \mathbb{R}$$ và $$a_n \in \mathbb{Z}$$ với $$n \ge 0$$ lần lượt như sau:*

$$a_n = \lfloor \xi_n \rfloor \quad \text{và} \quad \xi_{n+1} = \frac{1}{\{\xi_n\}} = \frac{1}{\xi_n - a_n}. \qquad (3.3)$$

*Ta có được: $$a_0 \in \mathbb{Z}$$, $$a_n \in \mathbb{N}$$ với mọi $$n \ge 1$$, và*

$$\xi = [a_0; a_1, a_2, \dots].$$

*Chứng minh.* Theo định nghĩa, hiển nhiên mọi $$a_n$$ là số nguyên, và theo quy nạp, $$\xi_n$$ là số vô tỉ với mọi $$n \ge 0$$. Vì thế, với mọi $$n \ge 0$$,

$$0 < \xi_n - a_n < 1.$$

Điều đó dẫn đến:

$$\xi_{n+1} = \frac{1}{\xi_n - a_n} > 1 \quad \text{và} \quad a_{n+1} = \lfloor \xi_{n+1} \rfloor \ge 1 \quad \text{với mọi } n \ge 0.$$

Áp dụng đẳng thức: $$\xi_n = a_n + \frac{1}{\xi_{n+1}}$$, ta có được:

$$\xi = [a_0; a_1, \dots, a_n, \xi_{n+1}] \quad \text{với mọi } n \ge 0.$$

Áp dụng Bài tập 2.3, khi $$n$$ là một số chẵn,

$$[a_0; a_1, \dots, a_n] < \left[a_0; a_1, \dots, a_n + \frac{1}{\xi_{n+1}}\right] = [a_0; a_1, \dots, a_n, \xi_{n+1}] < [a_0; a_1, \dots, a_n, a_{n+1}],$$

và tương tự với $$n$$ lẻ:

$$[a_0; a_1, \dots, a_n] > \xi > [a_0; a_1, \dots, a_{n+1}].$$

Theo định lý kẹp của giới hạn,

$$\xi = \lim_{n \to \infty} [a_0; a_1, \dots, a_n] = [a_0; a_1, a_2, \dots]. \qquad \square$$

**Bài tập 3.11.** Với ký hiệu như trong Bổ đề 3.10, chứng minh rằng với mọi $$n \ge 0$$:

$$\xi = \frac{\xi_{n+1} p_n + p_{n-1}}{\xi_{n+1} q_n + q_{n-1}}.$$

**Bổ đề 3.12.** *Với mọi dãy số $$a_0, a_1, \dots$$ với $$a_0 \in \mathbb{Z}$$, $$a_n \in \mathbb{N}$$, $$n \ge 1$$, $$[a_0; a_1, \dots]$$ là một số vô tỉ.*

*Chứng minh.* Giả sử như $$[a_0; a_1, \dots] = \frac{p}{q}$$ là một số hữu tỉ, $$p, q \in \mathbb{Z}$$. Khi đấy theo phần (ii) của Hệ quả 3.7 và Bổ đề 3.5, với mọi $$n \ge 0$$:

$$0 < \left\lvert \frac{p}{q} - \frac{p_n}{q_n} \right\rvert < \left\lvert \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} \right\rvert = \frac{1}{q_n q_{n+1}}.$$

Điều đó dẫn đến:

$$0 < \lvert q_n p - p_n q \rvert < \frac{q}{q_{n+1}}.$$

Khi $$n$$ đủ lớn, $$q < q_{n+1}$$, ta có được:

$$0 < \lvert q_n p - p_n q \rvert < 1,$$

vô lý vì $$q_n p - p_n q \in \mathbb{Z}$$. Vậy liên phân số đơn vô hạn $$[a_0; a_1, \dots]$$ là một số vô tỉ. $$\square$$

**Bổ đề 3.13.** *Hai liên phân số đơn vô hạn khác nhau hội tụ về hai giá trị khác nhau.*

*Chứng minh.* Giả sử ta có $$2$$ liên phân số đơn vô hạn $$[a_0; a_1, \dots]$$ và $$[b_0; b_1, \dots]$$ sao cho:

$$[a_0; a_1, \dots] = \xi = [b_0; b_1, \dots].$$

Ta có được:

$$\begin{aligned}
\xi &= \lim_{n \to \infty} [a_0; a_1, \dots, a_n] \\
&= \lim_{n \to \infty} \left(a_0 + \frac{1}{[a_1; a_2, \dots, a_n]}\right) \\
&= a_0 + \frac{1}{\lim_{n \to \infty} [a_1; a_2, \dots, a_n]} \\
&= a_0 + \frac{1}{[a_1; a_2, \dots]}
\end{aligned}$$

Vì $$[a_1; a_2, \dots] > a_1 \ge 1$$, $$a_0 < \xi < a_0 + 1$$, ta có được: $$a_0 = \lfloor \xi \rfloor$$.

Tương tự với liên phân số $$[b_0; b_1, \dots]$$:

$$b_0 = \lfloor \xi \rfloor \quad \text{và} \quad \xi = b_0 + \frac{1}{[b_1; b_2, \dots]}.$$

Kết hợp lại, ta có được:

$$a_0 = b_0 \quad \text{và} \quad [a_1; a_2, \dots] = [b_1; b_2, \dots].$$

Áp dụng quy nạp, $$a_n = b_n$$ với mọi $$n \ge 0$$. $$\square$$

Sử dụng mối tương quan giữa liên phân số đơn và tập số thực, ta có thể chứng minh Định lý 1.4:

**Định lý 1.4.** *Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{q^2}.$$

*Chứng minh.* Theo Định lý 3.9, số vô tỉ $$x$$ có thể được biểu diễn bằng duy nhất một liên phân số đơn vô hạn:

$$x = [a_0; a_1, \dots].$$

Gọi $$\frac{p_n}{q_n}$$ là phân số hội tụ thứ $$n$$ của $$x$$. Theo Định lý 3.8 và phần (ii) của Hệ quả 3.7,

$$\begin{aligned}
\left\lvert x - \frac{p_n}{q_n} \right\rvert &< \left\lvert \frac{p_n}{q_n} - \frac{p_{n+1}}{q_{n+1}} \right\rvert \\
&= \frac{1}{q_n q_{n+1}} && \text{(theo phần (i) của Bổ đề 3.5)} \\
&< \frac{1}{q_n^2} && \text{(theo (3.1)).}
\end{aligned}$$

Theo phần (i) của Hệ quả 3.7, tất cả các phân số hội tụ $$\frac{p_n}{q_n}$$ đều khác nhau, và ta có được vô số phân số thỏa mãn Định lý 1.4. $$\square$$

## 4. Phân số xấp xỉ tốt nhất

Gọi $$x \in \mathbb{R} \setminus \mathbb{Q}$$ là một số vô tỉ bất kì. Các phân số hội tụ của $$x$$ không hội tụ về $$x$$ một cách ngẫu nhiên, mà lần lượt tiến gần $$x$$ hơn:

**Bổ đề 4.1.**

$$\left\lvert x - \frac{p_0}{q_0} \right\rvert > \left\lvert x - \frac{p_1}{q_1} \right\rvert > \left\lvert x - \frac{p_2}{q_2} \right\rvert > \dots$$

*Chứng minh.* Giả sử $$x$$ có mở rộng liên phân số đơn $$x = [a_0; a_1, a_2, \dots]$$, và $$\frac{p_n}{q_n}$$ là các phân số hội tụ của $$x$$. Đặt $$x_n = [a_n; a_{n+1}, a_{n+2}, \dots]$$ như trong Bổ đề 3.10, ta có được:

$$\begin{aligned}
\left\lvert x - \frac{p_n}{q_n} \right\rvert &= \left\lvert \frac{x_{n+1} p_n + p_{n-1}}{x_{n+1} q_n + q_{n-1}} - \frac{p_n}{q_n} \right\rvert && \text{(Bài tập 3.11)} \\
&= \frac{1}{q_n (x_{n+1} q_n + q_{n-1})} && \text{(Bổ đề 3.5)} \\
&> \frac{1}{q_n ((a_{n+1} + 1) q_n + q_{n-1})} && (x_{n+1} < a_{n+1} + 1) \\
&= \frac{1}{q_n (q_{n+1} + q_n)} && \text{(3.1)} \\
&\ge \frac{1}{q_n (a_{n+1} q_{n+1} + q_n)} && (a_n \ge 1) \\
&= \frac{1}{q_n q_{n+2}} > \frac{1}{q_{n+1} q_{n+2}} > \left\lvert x - \frac{p_{n+1}}{q_{n+1}} \right\rvert. \qquad \square
\end{aligned}$$

Phân số $$\frac{p}{q}$$ ($$q > 0$$) được gọi là *phân số xấp xỉ tốt nhất* của $$x$$ nếu như với mọi phân số $$\frac{r}{s}$$ ($$s > 0$$):

$$\left\lvert x - \frac{r}{s} \right\rvert < \left\lvert x - \frac{p}{q} \right\rvert \implies s > q.$$

**Định lý 4.2.** *Phân số hội tụ $$\frac{p_n}{q_n}$$ của $$x$$ là phân số xấp xỉ tốt nhất của $$x$$.*

Để chứng minh Định lý 4.2, ta sẽ dùng bổ đề sau:

**Bổ đề 4.3.** *Nếu như hai số nguyên $$p, q$$ với $$q > 0$$ thỏa mãn:*

$$\lvert xq - p \rvert < \lvert x q_n - p_n \rvert,$$

*thì $$q \ge q_{n+1}$$.*

*Lời giải.* Ta sẽ chứng minh bằng phản chứng. Giả sử như $$q < q_{n+1}$$. Xét ma trận với hệ số nguyên:

$$\begin{pmatrix} p_n & p_{n+1} \\ q_n & q_{n+1} \end{pmatrix}.$$

Theo Bổ đề 3.5, định thức của ma trận này là $$\pm 1$$. Vì thế hệ phương trình tuyến tính:

$$\begin{pmatrix} p_n & p_{n+1} \\ q_n & q_{n+1} \end{pmatrix} \begin{pmatrix} y \\ z \end{pmatrix} = \begin{pmatrix} p \\ q \end{pmatrix}$$

có nghiệm nguyên $$(y, z) \ne (0, 0)$$. Hơn nữa, $$z \ne 0$$ vì $$\frac{p}{q} \ne \frac{p_n}{q_n}$$. Mặt khác, nếu $$y = 0$$ thì $$q = z q_{n+1} \ge q_{n+1}$$ trái với giả thuyết $$q < q_{n+1}$$. Vậy $$y \ne 0$$.

Vì $$q = y q_n + z q_{n+1} < q_{n+1}$$, $$y$$ và $$z$$ trái dấu với nhau. Theo phần (ii) của Hệ quả 3.7, $$y(x q_n - p_n)$$ và $$z(x q_{n+1} - p_{n+1})$$ có cùng dấu, và ta có được:

$$\begin{aligned}
\lvert xq - p \rvert &= \lvert x(y q_n + z q_{n+1}) - (y p_n + z p_{n+1}) \rvert \\
&= \lvert y(x q_n - p_n) + z(x q_{n+1} - p_{n+1}) \rvert \\
&= \lvert y(x q_n - p_n) \rvert + \lvert z(x q_{n+1} - p_{n+1}) \rvert \\
&> \lvert x q_n - p_n \rvert
\end{aligned}$$

trái với giả thuyết. Vậy $$q \ge q_{n+1}$$. $$\square$$

*Chứng minh Định lý 4.2.* Vì $$x$$ là số vô tỉ, nên không tồn tại một số hữu tỉ $$\frac{p}{q} \ne \frac{p_n}{q_n}$$ với:

$$\left\lvert x - \frac{p}{q} \right\rvert = \left\lvert x - \frac{p_n}{q_n} \right\rvert.$$

Giả sử như tồn tại $$\frac{p}{q}$$ ($$q > 0$$) sao cho:

$$\left\lvert x - \frac{p}{q} \right\rvert < \left\lvert x - \frac{p_n}{q_n} \right\rvert \quad \text{và} \quad q \le q_n.$$

Nhân cả hai bất phương trình trên dẫn đến:

$$\lvert xq - p \rvert < \lvert x q_n - p_n \rvert.$$

Theo Bổ đề 4.3, $$q \ge q_{n+1} > q_n$$ trái với giả thuyết. Vậy $$\frac{p_n}{q_n}$$ là phân số xấp xỉ tốt nhất của $$x$$. $$\square$$

Theo chiều ngược lại, Định lý sau chỉ ra rằng khi một phân số xấp xỉ $$x$$ 'đủ gần' thì phân số đó phải là một phân số hội tụ của $$x$$:

**Định lý 4.4.** *Nếu như số hữu tỉ $$\frac{p}{q}$$ ($$q > 0$$) thỏa mãn:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{2q^2},$$

*thì tồn tại một phân số hội tụ $$\frac{p_n}{q_n} = \frac{p}{q}$$.*

*Lời giải.* Giả sử mọi phân số hội tụ của $$x$$ đều không bằng $$\frac{p}{q}$$. Gọi $$n$$ là số nguyên dương sao cho $$q_n \le q < q_{n+1}$$ (trong bản in viết $$b$$). Theo Bổ đề 4.3:

$$\lvert x q_n - p_n \rvert \le \lvert xq - p \rvert < \frac{1}{2q}.$$

Từ đó ta suy ra:

$$\begin{aligned}
\frac{1}{q q_n} &\le \frac{\lvert q p_n - p q_n \rvert}{q q_n} = \left\lvert \frac{p_n}{q_n} - \frac{p}{q} \right\rvert \\
&\le \left\lvert x - \frac{p_n}{q_n} \right\rvert + \left\lvert x - \frac{p}{q} \right\rvert \\
&< \frac{1}{2q q_n} + \frac{1}{2q^2}
\end{aligned}$$

Điều này dẫn đến $$q < q_n$$, trái với giả thuyết. Vậy $$\frac{p}{q} = \frac{p_n}{q_n}$$ với $$n \ge 0$$ nào đó. $$\square$$

## 5. Số mũ Dirichlet tối ưu và Số xấp xỉ kém

Trở lại về tính tối ưu của Định lý 1.4, ta có thể đặt câu hỏi cụ thể hơn như sau: Liệu hàm số $$q^{-2}$$ trong Định lý 1.4 có thể được thay thế bởi một hàm số theo $$q$$ khác tiến về $$0$$ nhanh hơn khi $$q$$ tiến ra vô cùng hay không?

Câu trả lời cho câu hỏi trên là không, hay nói cách khác, số mũ $$-2$$ trong Định lý 1.4 là tối ưu. Chúng ta sẽ chứng minh điều này bằng sự tồn tại của các số *xấp xỉ kém* được định nghĩa như sau: Số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$ được gọi là một *số xấp xỉ kém* nếu như tồn tại một hằng số $$c > 0$$ (có thể phụ thuộc vào $$x$$) sao cho với mọi phân số $$\frac{p}{q}$$:

$$\left\lvert x - \frac{p}{q} \right\rvert > \frac{c}{q^2}. \qquad (5.1)$$

**Định lý 5.1.** *Tồn tại vô số số xấp xỉ kém.*

Định lý 5.1 có thể được suy ra bởi mối liên hệ giữa số xấp xỉ kém và liên phân số đơn như sau:

**Định lý 5.2.** *Số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$ là một số xấp xỉ kém khi và chỉ khi mở rộng liên phân số đơn của $$x$$ bị chặn. Nói cách khác, tồn tại $$M > 0$$ sao cho $$a_n < M$$ với mọi $$n \ge 0$$ với $$x = [a_0; a_1, a_2, \dots]$$.*

Ta sẽ dùng Bổ đề sau để chứng minh Định lý 5.2:

**Bổ đề 5.3.** *Với mọi $$n \ge 0$$:*

$$\frac{1}{q_n^2 (a_{n+1} + 2)} < \left\lvert x - \frac{p_n}{q_n} \right\rvert < \frac{1}{q_n^2 a_{n+1}}.$$

*Lời giải.* Theo như tính toán như trong phần chứng minh của Bổ đề 4.1:

$$\left\lvert x - \frac{p_n}{q_n} \right\rvert = \frac{1}{q_n (x_{n+1} q_n + q_{n-1})} = \frac{1}{q_n^2 \left(x_{n+1} + \frac{q_{n-1}}{q_n}\right)} < \frac{1}{q_n^2 x_{n+1}} \le \frac{1}{q_n^2 a_{n+1}}.$$

Mặt khác,

$$\left\lvert x - \frac{p_n}{q_n} \right\rvert > \frac{1}{q_n [(a_{n+1} + 1) q_n + q_{n-1}]} = \frac{1}{q_n^2 \left(a_{n+1} + 1 + \frac{q_{n-1}}{q_n}\right)} > \frac{1}{q_n^2 (a_{n+1} + 2)}. \qquad \square$$

*Chứng minh Định lý 5.2.* Giả sử như $$x = [a_0; a_1, a_2, \dots]$$ là một số xấp xỉ kém, với mọi $$n \ge 0$$, ta có được:

$$\frac{c}{q_n^2} < \left\lvert x - \frac{p_n}{q_n} \right\rvert < \frac{1}{q_n^2 a_{n+1}}.$$

Từ đó dẫn đến mở rộng liên phân số của $$x$$ bị chặn:

$$\sup_{n \ge 0} a_n \le \max\left\{a_0, \frac{1}{c}\right\}.$$

Theo chiều ngược lại, giả sử như $$x$$ không phải là một số xấp xỉ kém. Điều đấy tương đương với tồn tại các dãy số $$c_i > 0$$, $$\frac{r_i}{s_i}$$ sao cho:

$$\lim_{i \to \infty} c_i = 0 \quad \text{và} \quad \left\lvert x - \frac{r_i}{s_i} \right\rvert \le \frac{c_i}{s_i^2}.$$

Không mất tính tổng quát, ta có thể đặt giả thiết là $$c_i < \frac{1}{2}$$. Theo Định lý 4.4, $$\frac{r_i}{s_i} = \frac{p_n}{q_n}$$ là một phân số hội tụ của $$x$$. Vì vậy:

$$\frac{1}{q_n^2 (a_{n+1} + 2)} < \left\lvert x - \frac{p_n}{q_n} \right\rvert \le \frac{c_i}{q_n^2}.$$

Từ đó suy ra:

$$a_{n+1} > \frac{1}{c_i} - 2.$$

Vế phải $$\to \infty$$ khi $$i \to \infty$$, hay nói cách khác, dãy $$a_n$$ không bị chặn. Ta có được điều phải chứng minh. $$\square$$

**Hệ quả 5.4.** *Tập các số xấp xỉ kém là không đếm được.*

Ví dụ cụ thể và gần gũi nhất về các số xấp xỉ kém là các số đại số bậc $$2$$ như $$\sqrt{2}$$, $$\frac{1+\sqrt{5}}{2}$$, ...:

**Định lý 5.5** *(Lagrange 1770 [7]).* *Số vô tỉ $$x$$ là số đại số bậc $$2$$ khi và chỉ khi mở rộng liên phân số của $$x$$ là vô hạn tuần hoàn.*

**Lưu ý 5.6.** Mệnh đề đủ trong Định lý 5.5 đã được chứng minh trước đấy bởi Euler [2]. Chiều khó hơn là mệnh đề cần được Lagrange chứng minh trong [7].

## 6. Hàm số Dirichlet tối ưu

Trong phần trước, chúng ta đã chứng minh rằng phần $$q^{-2}$$ trong Định lý 1.4 là không thể cải thiện được. Tuy nhiên, hằng số $$1$$ có thể được thay thế bằng một hằng số khác nhỏ hơn với kết quả sau của Hurwitz:

**Định lý 6.1** *(Hurwitz 1891 [5]).* *Với mọi số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$, tồn tại vô số số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$ với $$q > 0$$ sao cho:*

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{1}{\sqrt{5} q^2}. \qquad (6.1)$$

**Lưu ý 6.2.** Định lý 6.1 thật sự là tối ưu vì với $$x = \frac{\sqrt{5}-1}{2}$$, và với mọi hằng số $$0 < C < \frac{1}{\sqrt{5}}$$, chỉ tồn tại hữu hạn số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$, $$q > 0$$ thỏa mãn bất phương trình:

$$\left\lvert x - \frac{p}{q} \right\rvert < \frac{C}{q^2}.$$

**Bài tập 6.3.** Chứng minh Lưu ý 6.2.

Định lý sau sẽ suy ra Định lý 6.1:

**Định lý 6.4.** *Ít nhất một trong $$3$$ phân số hội tụ liên tiếp bất kỳ của $$x$$ thỏa mãn bất đẳng thức (6.1).*

*Lời giải.* Theo như trong phần chứng minh của Bổ đề 4.1:

$$\left\lvert x - \frac{p_n}{q_n} \right\rvert = \frac{1}{q_n (x_{n+1} q_n + q_{n-1})} = \frac{1}{q_n^2 \left(x_{n+1} + \frac{q_{n-1}}{q_n}\right)} \quad \text{với mọi } n \ge 0.$$

Giả sử như tồn tại $$n$$ sao cho:

$$x_{i+1} + \frac{q_{i-1}}{q_i} \le \sqrt{5} \quad \text{với } i = n - 2, n - 1, n.$$

Vì $$x_{n-1} = a_{n-1} + \frac{1}{x_n}$$, và

$$\frac{q_{n-1}}{q_{n-2}} = \frac{a_{n-1} q_{n-2} + q_{n-3}}{q_{n-2}} = a_{n-1} + \frac{q_{n-3}}{q_{n-2}},$$

$$\frac{1}{x_n} + \frac{q_{n-1}}{q_{n-2}} = x_{n-1} + \frac{q_{n-3}}{q_{n-2}} \le \sqrt{5}.$$

Vì vậy:

$$1 = x_n \left(\frac{1}{x_n}\right) = \left(\sqrt{5} - \frac{q_{n-2}}{q_{n-1}}\right)\left(\sqrt{5} - \frac{q_{n-1}}{q_{n-2}}\right).$$

Nói cách khác, phân số $$\frac{q_{n-2}}{q_{n-1}}$$ thỏa mãn bất đẳng thức:

$$\left(\frac{q_{n-2}}{q_{n-1}}\right)^2 - \sqrt{5}\left(\frac{q_{n-2}}{q_{n-1}}\right) + 1 \le 0,$$

và ta có được:

$$\frac{q_{n-2}}{q_{n-1}} > \frac{\sqrt{5} - 1}{2}.$$

Tương tự:

$$\frac{q_{n-1}}{q_n} > \frac{\sqrt{5} - 1}{2}.$$

Vì thế:

$$1 \le a_n = \frac{q_n}{q_{n-1}} - \frac{q_{n-2}}{q_{n-1}} < \frac{2}{\sqrt{5} - 1} - \frac{\sqrt{5} - 1}{2} = 1 \quad (\text{vô lý}).$$

Vậy với mọi $$n \ge 2$$, ít nhất $$1$$ trong $$3$$ phân số hội tụ $$\frac{p_{n-2}}{q_{n-2}}, \frac{p_{n-1}}{q_{n-1}}, \frac{p_n}{q_n}$$ thỏa mãn bất đẳng thức (6.1). $$\square$$

---

## Tài liệu tham khảo

1. Davenport, H., *The higher arithmetic*, 7th ed., Cambridge University Press (1999).
2. Euler, L., *De fractionibus continuis*, Commentarii Acad. Sci. Imperiali Petropolitanae **9** (1737).
3. Euler, L., *Introductio in analysin infinitorum I*, (1748).
4. Hardy, G., Wright, E. M., *An introduction to the theory of numbers*, 5th ed., Clarendon Press (1979).
5. Hurwitz, A., *Über die angenäherte Darstellung der Irrationalzahlen durch rationale Brüche*, Math. Ann. **39**, pp 279–284.
6. Khintchine, A., *Continued fractions*, (1964).
7. Lagrange, J. L., *Additions au mémoire sur la résolution des équations numériques*, Mém. Berl. **24** (1770).
8. Nguyễn Hùng Sơn, *Thuật toán phục hồi số hữu tỉ*, Epsilon **1**, (2015).
9. Niven, I., Zuckerman, H. S., *An introduction to the theory of number*, 4th ed., John Wiley & Sons (1980).
10. Schmidt, W. M., *Diophantine approximation*, Lectures Notes in Mathematics **785**, Springer (1980).
