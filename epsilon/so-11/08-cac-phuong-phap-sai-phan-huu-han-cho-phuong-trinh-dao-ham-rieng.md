---
layout: epsilon_article
issue_slug: "so-11"
slug: "08-cac-phuong-phap-sai-phan-huu-han-cho-phuong-trinh-dao-ham-rieng"
section: "Toán học ứng dụng"
title: "Các phương pháp sai phân hữu hạn cho phương trình đạo hàm riêng"
author: "Henry Tran (Wayne State University, Michigan, USA)"
pages: "55–78"
year: 2016
lang: vi
permalink: /epsilon/so-11/cac-phuong-phap-sai-phan-huu-han-cho-phuong-trinh-dao-ham-rieng/
---

> **Lời Ban Biên tập:** Bài viết của tác giả Henry Tran có nguyên bản là tiếng Anh, có ba phần chính gồm:
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Parabolic.
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Hyperbolic.
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Elliptic.
>
> Chúng tôi đã tiến hành dịch, biên tập và sẽ trích đăng lần lượt trong các số báo của Epsilon, mở đầu là Parabolic.

## 1. Giới thiệu

Chúng ta sử dụng phương trình đạo hàm riêng (Partial Differential Equations, ký hiệu là PDEs) để biểu diễn cho nhiều hiện tượng vật lý trong thực tế, trong toán học và trong vật lý lý thuyết. Trong bài viết này, chúng ta sẽ tập trung vào phương trình đạo hàm riêng trên phương trình truyền nhiệt, phương trình Laplace, phương trình sóng, phương trình Poisson, phương trình Helmholtz, v.v.

Thông thường, với mỗi dạng phương trình đạo hàm riêng, chúng ta sẽ áp dụng các phương pháp số để tìm nghiệm gần đúng với các điều kiện biên cho trước, và các sai số, độ hội tụ của nghiệm gần đúng tìm được và nghiệm chính xác.

Ở đây, chúng ta sẽ áp dụng hai phương pháp sai phân hữu hạn (Finite Difference Method) là: phương pháp tường minh (Explicit method) và một phương pháp khác cao cấp hơn là phương pháp Crank-Nicolson (viết tắt là CNM). Chúng ta sẽ dùng một dạng đơn giản nhất của bài toán PDEs dạng Parabol, đó là phương trình truyền nhiệt. Chúng ta sẽ dùng phương pháp sai phân hữu hạn cho phương trình sóng trong bài toán PDEs dạng Hyperbolic. Cuối cùng là phương trình Helmholtz trong bài toán PDEs dạng Elliptic để xem xét tính ổn định và hội tụ của nghiệm.

Thông qua việc biểu diễn đồ họa của các phương trình đã nêu và tính toán bằng phần mềm lập trình cho toán ứng dụng MATLAB trong không gian hai chiều và ba chiều, chúng ta sẽ so sánh được các phương pháp ở các khía cạnh nhất định. Hơn nữa, dựa vào các giá trị khác nhau của các bước không gian $$h$$ và các bước thời gian $$k$$, cũng như các điều kiện biên, chúng ta có thể xác định được tính ổn định, tính hội tụ của các nghiệm qua các dạng của bài toán PDEs.

Chúng ta sẽ lập trình với phần mềm MATLAB để hỗ trợ trong việc tính toán và biểu diễn các nghiệm trong bài toán PDEs bằng các đồ thị. MATLAB phiên bản 14 là một công cụ mạnh cho toán ứng dụng, nó còn chứa các công thức, bảng công cụ dành cho phương trình đạo hàm riêng. Trong tính toán chúng ta sẽ lập trình cho các bài toán PDEs bằng các câu lệnh trong MATLAB qua việc sử dụng các hàm tính toán.

Cuối cùng, thông qua các sự so sánh, chúng ta cũng biểu diễn được tính ứng dụng của các phương pháp sai phân hữu hạn trong mỗi vấn đề, nêu được các kết quả tùy thuộc vào tính ổn định và tính hội tụ.

## 2. Các bài toán dạng Parabolic

### 2.1. Phương trình đạo hàm riêng dạng Parabolic

Một phương trình đạo hàm riêng bậc hai có dạng

$$a\frac{\partial^2 u}{\partial x^2} + 2b\frac{\partial^2 u}{\partial x \partial y} + c\frac{\partial^2 u}{\partial y^2} + d\frac{\partial u}{\partial x} + e\frac{\partial u}{\partial y} + f = 0$$

được gọi là bài toán Parabolic nếu như ma trận

$$M = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$$

thỏa mãn điều kiện $$\det(M) = ac - b^2 = 0$$.

Từ phương trình trên, ta có thể viết ra dạng đơn giản nhất của PDEs trong bài toán Parabolic của không gian 1 chiều, còn gọi là phương trình truyền nhiệt:

$$\frac{\partial u}{\partial t} = a\frac{\partial^2 u}{\partial x^2}$$

trong đó $$0 \le x \le L$$, $$0 \le t \le T$$, $$x = i\Delta x$$, $$t = j\Delta t$$, $$i = \overline{1, n}$$, $$j = \overline{1, m}$$. Với:

- $$L$$: Độ dài cho trước.
- $$T$$: Thời gian cho trước.
- $$\Delta x$$: Bước độ dài.
- $$\Delta t$$: Bước thời gian.

Chúng ta có hai điều kiện biên là $$u(0, t) = b$$ và $$u(L, t) = c$$.

![Lưới sai phân hữu hạn trên miền [0, L] x [0, T]](/public/epsilon/so-11/figures/fig08-1.svg)

### 2.2. Phương pháp tường minh (Explicit method)

#### 2.2.1. Phương pháp tường minh sử dụng công thức

Xét phương trình

$$\frac{\partial u}{\partial t} = a\frac{\partial^2 u}{\partial x^2}$$

Chúng ta sẽ bắt đầu với định lý Taylor theo biến $$h$$ trong công thức tổng quát

$$f(x + h, y) = \sum_{k=0}^{n} \frac{f^{(k)}(x, y)}{k!} h^k + \frac{f^{(n+1)}(\xi, y)}{(n+1)!} h^{n+1}$$

với $$\xi \in (x, x + h)$$. Do đó, hàm số $$f$$ có dạng

$$f(x + h, y) = f(x, y) + h f_x(x, y) + \frac{1}{2} h^2 f''(\xi, y)$$

có thể đưa về dạng

$$f_x(x, y) = \frac{1}{h} \left[ f(x + h, y) - f(x, y) \right] - \frac{1}{2} h f''(\xi, y)$$

hoặc xấp xỉ thành

$$f_x(x, y) \approx \frac{1}{h} \left[ f(x + h, y) - f(x, y) \right].$$

Tương tự, ta cũng có các kết quả sau

$$f(x - h, y) = f(x, y) - h f_x(x, y) + \frac{1}{2} h^2 f_{xx}(x, y) - \frac{1}{3!} h^3 f'''(\xi)$$

và

$$f(x + h, y) = f(x, y) + h f_x(x, y) + \frac{1}{2} h^2 f_{xx}(x, y) + \frac{1}{3!} h^3 f'''(\xi).$$

Cộng từng vế các đẳng thức, ta có biểu thức của $$f_{xx}(x, y)$$ là

$$f_{xx}(x, y) = \frac{1}{h^2} \left[ f(x + h, y) - 2f(x, y) + f(x - h, y) \right].$$

Tiếp theo, ta có phương trình đạo hàm riêng với số bước độ dài $$h$$ trong không gian và giá trị $$k$$ theo thời gian là

$$u_{xx}(x, t) = \frac{\partial^2 u(x, t)}{\partial x^2} = \frac{1}{h^2} \left[ u(x + h, t) - 2u(x, t) + u(x - h, t) \right]$$

và

$$u_t = \frac{\partial u(x, t)}{\partial t} = \frac{1}{k} \left[ u(x, t + k) - u(x, t) \right].$$

Suy ra

$$\frac{1}{h^2} \left[ u(x + h, t) - 2u(x, t) + u(x - h, t) \right] = \frac{1}{k} \left[ u(x, t + k) - u(x, t) \right] \qquad (1)$$

với các điều kiện:

- $$a = 1$$.
- $$h$$ là độ dài của mỗi bước không gian (space steps).
- $$k$$ là giá trị của mỗi bước thời gian (time steps).

Hình minh họa bên dưới biểu diễn bốn điểm của phương trình $$(1)$$ ở trên:

![Sơ đồ 4 điểm phương pháp tường minh](/public/epsilon/so-11/figures/fig08-2.svg)

Phương trình $$(1)$$ còn có thể viết thành dạng

$$u(x, t + k) = \sigma u(x + h, t) + (1 - 2\sigma) u(x, t) + \sigma u(x - h, t) \qquad (2)$$

trong đó $$\sigma = \frac{k}{h^2}$$.

Chúng ta có điều kiện ổn định cho bài toán dạng Parabolic là: $$\sigma = \frac{k}{h^2} \le \frac{1}{2}$$.

#### 2.2.2. Công thức tường minh theo dạng ma trận

Chúng ta sử dụng phương trình $$(1)$$ với bốn điểm như sau:

$$u(x, t + k) = \sigma u(x + h, t) + (1 - 2\sigma) u(x, t) + \sigma u(x - h, t).$$

Bằng cách viết $$u_j = [u_{0j}, u_{1j}, u_{2j}, \dots, u_{nj}]^T$$ thì phương trình $$(2)$$ có thể đưa về dạng với các giá trị $$i, j$$ cho hàm $$u$$ như sau:

$$u_{i,j+1} = \sigma u_{i+1,j} + (1 - 2\sigma) u_{i,j} + \sigma u_{i-1,j}.$$

trong đó $$u(x_i, t_j) = u_{ij} = u(i\,dx, j\,dt)$$ và $$i = 1, \dots, n$$; $$j = 1, \dots, m$$.

Bây giờ chúng ta sẽ viết phương trình $$(2)$$ thành dạng ma trận là:

$$u_{j+1} = A u_j$$

trong đó

$$A = \begin{bmatrix} 1 - 2\sigma & \sigma & 0 & \cdots & \cdots & 0 \\ \sigma & 1 - 2\sigma & \sigma & \ddots & & \vdots \\ 0 & \sigma & 1 - 2\sigma & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & \ddots & \ddots & 0 \\ \vdots & & \ddots & \sigma & 1 - 2\sigma & \sigma \\ 0 & \cdots & \cdots & 0 & \sigma & 1 - 2\sigma \end{bmatrix}.$$

#### 2.2.3. Phương trình truyền nhiệt: bài toán mẫu và lập trình tính toán

Xét hệ sau

$$\begin{cases} \dfrac{\partial^2}{\partial x^2} u(x, t) = \dfrac{\partial}{\partial t} u(x, t) \\ u(0, t) = u(1, t) = 0 \\ u(x, 0) = \sin \pi x \end{cases}$$

trong đó $$0 \le x \le 1$$, $$0 \le t \le 1$$. Chúng ta được phương trình vi phân với các tham số $$h, k$$ là

$$\frac{1}{h^2} \left[ u(x + h, t) - 2u(x, t) + u(x - h, t) \right] = \frac{1}{k} \left[ u(x, t + k) - u(x, t) \right]$$

$$\iff u(x, t + k) = \sigma u(x + h, t) + (1 - 2\sigma) u(x, t) + \sigma u(x - h, t)$$

Điều kiện ổn định ở đây là $$\sigma = \frac{k}{h^2} \le \frac{1}{2}$$.

#### 2.2.4. Ví dụ và lập trình tính toán

Xét ví dụ sau

$$\begin{cases} \dfrac{\partial^2}{\partial x^2} u(x, t) = \dfrac{\partial}{\partial t} u(x, t) \\ u(0, t) = u(1, t) = 0 \\ u(x, 0) = \sin \pi x \end{cases}$$

Chọn $$L = 1$$, $$T = 0.25$$, $$h = dx = \frac{L}{n_x} = \frac{1}{2^4}$$; $$k = dt = \frac{T}{n_t} = \frac{0.25}{2^{10}}$$, trong đó:

- $$n_t$$ là số bước thời gian.
- $$n_x$$ là số bước độ dài.
- $$dt$$ là giá trị của mỗi bước thời gian.
- $$dx$$ là độ dài của mỗi bước không gian.

Chúng ta sẽ áp dụng công thức tường minh để giải phương trình truyền nhiệt bởi

$$\sigma = \frac{k}{h^2} = \frac{dt}{dx^2}.$$

Nghiệm gần đúng được tính bởi công thức

$$u(x, t + k) = \sigma u(x + h, t) + (1 - 2\sigma) u(x, t) + \sigma u(x - h, t).$$

Trong khi đó, nghiệm chính xác là

$$u_{\text{exact}}(x, t) = e^{-\pi^2 t} \sin \pi x.$$

Tiếp theo là lập trình tính toán (xem thêm phần Phụ lục bên dưới). Chúng ta có kết quả của nghiệm gần đúng bởi phương pháp tường minh và nghiệm chính xác tại $$T = 0.25$$ trong đồ thị sau. Theo cách hình học, chúng ta sẽ vẽ đồ thị của các nghiệm với các giá trị cố định của $$k = \frac{1}{n_t} = \frac{1}{2^{10}}$$ và các giá trị khác nhau của $$h = \frac{1}{n_x}$$ với $$n_x = 4, 8, 16, 32$$ rồi sau đó biểu diễn chúng trên cùng một mặt phẳng hai chiều, ta có:

![Đồ thị so sánh nghiệm chính xác và phương pháp tường minh tại T = 0.25](/public/epsilon/so-11/figures/fig08-4.svg)

*Đồ thị của nghiệm gần đúng bởi phương pháp tường minh và nghiệm chính xác với $$h = \frac{1}{n_x}$$ với $$n_x = 4, 8, 16, 32$$ và $$T = 0.25$$ (khi $$n_x = 16, 32$$ đường cong gần như trùng khít nghiệm chính xác).*

### 2.3. Phương pháp Crank-Nicolson

Dựa vào phương trình $$(1)$$, ta biến đổi lại như sau

$$\frac{1}{h^2} \left[ u(x + h, t) - 2u(x, t) + u(x - h, t) \right] = \frac{1}{k} \left[ u(x, t) - u(x, t - k) \right],$$

trong đó $$r = 2 + s$$, $$s = \frac{h^2}{k}$$. Tiếp theo, ta viết nó dưới dạng

$$-u(x - h, t) + r u(x, t) - u(x + h, t) = s u(x, t - k).$$

Do đó, ta ký hiệu thành $$s u_{i,j-1} = -u_{i-1,j} + r u_{i,j} - u_{i+1,j}$$. Bốn điểm biểu diễn của công thức như hình bên dưới:

![Sơ đồ 4 điểm phương pháp Crank-Nicolson](/public/epsilon/so-11/figures/fig08-3.svg)

Đặt $$b_i = s u(x, t - k)$$, từ phương trình $$(2)$$, chúng ta viết lại dạng ma trận thành

$$\begin{bmatrix} r & -1 & 0 & \cdot & \cdot & 0 \\ -1 & r & -1 & 0 & 0 & \cdot \\ 0 & -1 & r & \ddots & 0 & \cdot \\ \cdot & 0 & \ddots & \ddots & -1 & 0 \\ \cdot & 0 & 0 & -1 & r & -1 \\ 0 & \cdot & \cdot & 0 & -1 & r \end{bmatrix} \begin{bmatrix} u_1 \\ u_2 \\ u_3 \\ \vdots \\ u_{n-2} \\ u_{n-1} \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \\ b_3 \\ \vdots \\ b_{n-2} \\ b_{n-1} \end{bmatrix}$$

Phương trình có thể viết thành dạng đơn giản như dưới đây

$$b_j = M u_j$$

trong đó

$$M = \begin{bmatrix} r & -1 & & \cdot & \cdot & 0 \\ -1 & r & -1 & & & \cdot \\ & -1 & r & \ddots & & \cdot \\ \cdot & & \ddots & \ddots & -1 & \\ \cdot & & & -1 & r & -1 \\ 0 & \cdot & \cdot & & -1 & r \end{bmatrix}.$$

#### 2.3.1. Ví dụ

Xét ví dụ sau đây

$$\begin{cases} \dfrac{\partial^2}{\partial x^2} u(x, t) = \dfrac{\partial}{\partial t} u(x, t) \\ u(0, t) = u(1, t) = 0 \\ u(x, 0) = \sin \pi x \end{cases}$$

Chọn các tham số:

$$L = 1, \quad T = 0.25; \quad h = dx = \frac{L}{n_x} = \frac{1}{2^4}; \quad k = dt = \frac{T}{n_T} = \frac{1}{2^{10}}; \quad n_x = 2^4, \; n_t = 2^{10}$$

trong đó:

- $$n_t$$ là số bước thời gian.
- $$n_x$$ là số bước không gian.
- $$dt$$ là giá trị của mỗi bước thời gian.
- $$dx$$ là độ dài của mỗi bước không gian.

Ta áp dụng phương pháp sai phân hữu hạn để giải phương trình truyền nhiệt

$$r = 2 + s, \quad s = \frac{h^2}{k}, \quad b_i = s u(x, t - k), \quad -u(x - h, t) + r u(x, t) - u(x + h, t) = s u(x, t - k).$$

#### 2.3.2. Lập trình tính toán

Chúng ta có kết quả của nghiệm gần đúng bởi phương pháp Crank-Nicolson và nghiệm chính xác với $$T = 0.25$$ trong đồ thị minh họa. Nghiệm chính xác là

$$u_{\text{exact}}(x, t) = e^{-\pi^2 t} \sin \pi x.$$

Theo cách hình học, chúng ta sẽ vẽ đồ thị của nghiệm với các giá trị cố định $$k = \frac{1}{n_t} = \frac{1}{2^{10}}$$ và các giá trị khác nhau của $$h = \frac{1}{n_x}$$ với $$n_x = 4, 8, 16, 32$$ (trong các hình vẽ 2D và 3D từ chương trình MATLAB ở Phụ lục).

## 3. Quá trình hội tụ của các nghiệm

Ta sẽ so sánh giữa nghiệm chính xác, nghiệm cho bởi phương pháp tường minh và phương pháp Crank-Nicolson.

### 3.1. Ví dụ

Xét ví dụ sau

$$\begin{cases} \dfrac{\partial^2}{\partial x^2} u(x, t) = \dfrac{\partial}{\partial t} u(x, t) \\ u(0, t) = u(1, t) = 0 \\ u(x, 0) = \sin \pi x \end{cases}$$

Nghiệm chính xác là

$$u_{\text{exact}}(x, t) = e^{-\pi^2 t} \sin \pi x, \quad \text{tại } T = 0.25.$$

Các điều kiện biên ban đầu là:

$$u(x, 0) = \sin \pi x, \quad u(0, t) = 0, \quad u(1, t) = 0.$$

Chúng ta sẽ dùng chuẩn vô hạn (infinity norm) để tìm các sai số của nghiệm:

$$\lVert u_{\text{exact}} - u_h \rVert_\infty \le C \cdot h^\alpha$$

$$\lVert u_{\text{exact}} - u_h \rVert_\infty = \max_{0 \le j \le n} \lvert (u - u_h)(x_j) \rvert$$

trong đó:

- $$u_{\text{exact}}$$: là nghiệm chính xác.
- $$u_h$$: là các nghiệm gần đúng.
- $$\alpha$$: là độ hội tụ của nghiệm.

Sai số giữa nghiệm gần đúng và nghiệm chính xác của phương pháp sai phân hữu hạn

$$e = \lVert u_{\text{exact}} - u_h \rVert_\infty = \max_{0 \le j \le n} \lvert (u - u_h)(x_j) \rvert.$$

### 3.2. Độ hội tụ

Từ việc tìm ra các sai số của nghiệm, ta có thể tìm ra độ hội tụ của nghiệm ($$\alpha_{2^i}$$) bởi công thức. Tổng quát, ta có

$$\frac{e_{2^i}}{e_{2^{i+1}}} = \left( \frac{h_{2^i}}{h_{2^{i+1}}} \right)^{\alpha_{2^i}} = \left( \frac{\frac{1}{2^i}}{\frac{1}{2^{i+1}}} \right)^{\alpha_{2^i}} = 2^{\alpha_{2^i}}$$

$$\alpha_{2^i} = \log_2 \left( \frac{e_{2^i}}{e_{2^{i+1}}} \right).$$

Với $$i = 2$$, ta có công thức như sau:

$$\frac{e_4}{e_8} = \left( \frac{h_4}{h_8} \right)^{\alpha_4} = \left( \frac{1/4}{1/8} \right)^{\alpha_4} = 2^{\alpha_4} \Rightarrow \alpha_4 = \log_2 \left( \frac{e_4}{e_8} \right),$$

trong đó:

- $$e_{2^i}, i = \overline{1, n}$$: là sai số giữa các nghiệm gần đúng và nghiệm chính xác.
- $$\alpha_{2^i}$$: là độ hội tụ của các nghiệm.

### 3.3. Lập trình tính toán (xem thêm phần Phụ lục bên dưới)

Chúng ta có bảng các giá trị hội tụ của các nghiệm gần đúng và nghiệm chính xác từ hai phương pháp trên là:

| $$N$$ | The errors of the explicit method and the exact solution | The order of the explicit and exact solution | The errors of the CN method and the exact solution | The order of the CN method and the exact solution |
| :---: | :---: | :---: | :---: | :---: |
| $$4$$ | $$1.0978\text{e-}02$$ | $$0$$ | | $$0$$ |
| $$8$$ | $$2.4678\text{e-}03$$ | $$\alpha_4 = 2.1533$$ | $$8.1877\text{e-}08$$ | $$\alpha_4 = 1.9746$$ |
| $$16$$ | $$4.2216\text{e-}04$$ | $$\alpha_8 = 2.5474$$ | $$2.0728\text{e-}08$$ | $$\alpha_8 = 1.9819$$ |
| $$32$$ | $$8.4166\text{e-}05$$ | $$\alpha_{16} = 2.3265$$ | $$5.3673\text{e-}09$$ | $$\alpha_{16} = 1.9493$$ |
| $$64$$ | | | $$1.5224\text{e-}09$$ | $$\alpha_{32} = 1.8178$$ |

trong đó:

- *The errors of the explicit method and the exact solution*: các sai số của các nghiệm theo phương pháp tường minh và nghiệm chính xác.
- *The order of the explicit and exact solution*: Độ hội tụ của các nghiệm theo phương pháp tường minh và nghiệm chính xác.
- *The errors of the CN method and the exact solution*: các sai số của các nghiệm theo phương pháp Crank-Nicolson và nghiệm chính xác.
- *The order of the CN method and the exact solution*: Độ hội tụ của các nghiệm theo phương pháp Crank-Nicolson và nghiệm chính xác.

## 4. Kết luận

Trong phần này, chúng ta đã trình bày phương pháp sai phân hữu hạn cho PDEs trong Parabolic với dạng đơn giản nhất, đó là phương trình truyền nhiệt.

Bằng cách tính toán và biểu diễn bằng đồ thị theo các giá trị của $$h$$ và $$k$$, chúng ta đã thấy được các giá trị khác nhau cũng như các đồ thị khác nhau của hàm $$u$$. Điều này chứng tỏ độ ổn định và độ hội tụ của nghiệm. Hơn nữa, chúng ta cũng có thể áp dụng một dạng khác của phương pháp sai phân hữu hạn, đó là phương pháp Crank-Nicolson để biểu diễn tính ổn định và tính hội tụ của nghiệm (do tính ổn định của phương pháp), và do đó chúng ta có thể sử dụng các giá trị lớn của $$k$$.

Phần này còn biểu diễn các sai số của nghiệm gần đúng và nghiệm chính xác trong hai phương pháp (tường minh và Crank-Nicolson) bằng các giá trị khác nhau của $$h$$ và với giá trị cố định của $$k$$. Điều này cũng thể hiện được tính xấp xỉ của nghiệm gần đúng.

Xét về mặt giải tích, chúng ta không thể biết được nghiệm chính xác của hai phương pháp sai phân hữu hạn ở trên, quá trình hội tụ trong bảng trên cho biết sai số và độ hội tụ của các nghiệm trong hai phương pháp, mặc dù hai phương pháp này cho các kết quả khác nhau nhưng chúng luôn hội tụ về nghiệm chính xác.

Xét về mặt hình học, chúng ta biểu diễn kết quả của ba nghiệm bao gồm nghiệm gần đúng của phương pháp tường minh, phương pháp Crank-Nicolson và nghiệm chính xác trên cùng một đồ thị với các giá trị khác của $$h$$ trong không gian 2 chiều. Trong không gian ba chiều, chúng ta đã biểu diễn được hai đồ thị trong mỗi phương pháp và chúng cho ta thấy rõ dáng điệu của hình ảnh các đồ thị của các nghiệm.

Phương trình truyền nhiệt được sử dụng trong việc mô phỏng các hiện tượng vật lý và nó cũng thường dùng trong toán tài chính để mô hình hóa các sự lựa chọn. Một ứng dụng nổi tiếng của nó là phương trình vi phân của mô hình định giá Black–Scholes. Hơn thế nữa, phương trình PDE Parabolic có nhiều ứng dụng trong phương trình Diffusion, chuyển động Brownian, phương trình Schrödinger, v.v.

## 5. Phụ lục

### 5.1. Chương trình MATLAB 1: Phương pháp tường minh và nghiệm chính xác

```matlab
function fdm_para(L,T,nT,nx)
% Matlab Program 1 : The explicit method and the exact solution
%L = 1.; % Length of space
%T = 0.25; % Length of time
%Parameters needed to solve the equation within the explicit method
%Choose nT= 2^10. Number of time steps
dt = T/nT; %dt = 2^(-10);
%nx = 2^4; %Choose nx= 2^4. Number of space steps
dx = L/nx; %Change with dx = h = 1/4,1/8, . . .
s = (dx^2)/dt;
r = 2 + s;
sigma = dt/(dx^2) %Stability parameter (sigma = <1/2)
%Initial temperature of the wire:
%initilalize u
u = zeros(nx+1,nT+1);
u2 = zeros(nx+1,nT+1);
x = zeros(nx+1,1);
b = zeros(nx+1,1);
time = zeros(nT+1,1);
for i = 1:nx+1
    x(i) = (i-1)*dx;
    u(i,1) = u0(x(i));
end
% Temperature at the boundary (t=0)
for k = 1:nT+1
    u(1,k) = 0;
    u(nx+1,k) = 0.;
    time(k) = (k-1)*dt;
end
% Implementation of Finite Difference method by matrix form
A = zeros(nx-1,nx-1);
A(1,1) = 1-2*sigma;
A(1,2) = sigma;
A(nx-1,nx-2) = sigma;
A(nx-1,nx-1) = 1-2*sigma;
for i = 2:nx-2 % Matrix form
    A(i,i) = 1-2*sigma;
    A(i,i+1) = sigma;
    A(i,i-1) = sigma;
end
for k = 1:nT %Time Loop
    u(2:nx,k+1) = A*u(2:nx,k);
end
%Implementation of the exact equation
for i = 1:nx+1
    for k=1:nT+1
        u2(i,k) = exact_u(x(i),time(k));
    end
end
%Graphical representation of the temperature at different selected times
% Plot explicit method in 2D
plot(x,u(:,nT),'-k','MarkerFaceColor','k'); hold on
%Plot the exact solution in 2D
plot(x,u2(:,nT),'-b','MarkerFaceColor','b'); hold on
xlabel('x')
ylabel('temperature')
legend({'Explicit method' 'Exact solution'},'location','NE');
title('The explicitmethod & the exact solution for h=1/32, at T=0.25')
hold off
% Plot explicit method in 3D
figure
mesh(x,time,u')
title('Temperature within the explicit method for h=1/32,at T=0.25')
xlabel('x')
ylabel('time')
zlabel('Temperature')
%Plot the exact solution in 3D
figure
mesh(x,time,u2')
title('Temperature within the exact solutions for h=1/32,at T=0.25')
xlabel('x')
ylabel('time')
zlabel('Temperature')
```

Nghiệm chính xác:

```matlab
function u2 = exact_u(x,t)
u2 = exp(-(pi^2)*t)*sin(pi*x);
end
```

Trong đó, chúng ta sử dụng chương trình con để tính:

```matlab
function u = u0(x)
% Initial condition
u = sin(pi*x);
```

### 5.2. Chương trình MATLAB 2: Phương pháp Crank-Nicolson và nghiệm chính xác

```matlab
function cn_para(L,T,nT,nx)
%Matlab Program 2 : The Crank-Nicolson method and the exact solutions
%L = 1.; % Length of the wire
%T = 0.25; % Final time
% Parameters needed to solve the equation
%Choose nT= 2^10. Number of time steps
dt = T/nT; %dt = 2^(-10); nT is fixed 2^10
%nx = 2^4; %Choose nx= 2^4. Number of space steps
dx = L/nx; %Change with dx =h = 1/4,1/8, . . .
s = (dx^2)/dt;
r = 2 + s;
% Initial temperature of the wire
% Initilalize u
u = zeros(nx+1,nT+1);
u2 = zeros(nx+1,nT+1);
x = zeros(nx+1,1);
b = zeros(nx+1,1);
time = zeros(nT+1,1);
for i = 1:nx+1
    x(i) = (i-1)*dx;
    u(i,1) = u0(x(i));
end
%Temperature at the boundary (t=0)
for k = 1:nT+1
    u(1,k) = 0;
    u(nx+1,k) = 0.;
    time(k) = (k-1)*dt;
end
%Implementation of the exact equation
for i = 1:nx+1
    for k = 1:nT+1
        u2(i,k) = exact_u(x(i),time(k));
    end
end
%Implementation of the Crank - Nicolson method by matrix
M = zeros(nx-1,nx-1);
M(1,1) = r;
M(1,2) = -1;
M(nx-1,nx-2) = -1;
M(nx-1,nx-1) = r;
for i = 2:nx-2
    M(i,i) = r;
    M(i,i+1) = -1;
    M(i,i-1) = -1;
end
for k = 2:nT+1 %Time Loop
    u(2:nx,k) = M\(s*u(2:nx,k-1));
    error2 = max(abs(u2(2:nx,k) - u(2:nx,k)));
end
disp(error2);
%Graphical representation of the temperature at different selected times
figure
%Plot the exact solution in 2D
plot(x,u2(:,nT),'-k','MarkerFaceColor','k'); hold on
%Plot Crank -Nicolson method in 2D
plot(x,u(:,nT),'-r','MarkerFaceColor','r'); hold off
%Plot Crank -Nicolson method in 3D
figure
mesh(x,time,u')
title('Temperature within the Crank-Nicolson method for h=1/32,at T=0.25')
xlabel('x')
ylabel('time')
zlabel('Temperature')
%Plot the exact solution in 3D
figure
mesh(x,time,u2')
title('Temperature within the exact solutions for h=1/32,at T=0.25')
xlabel('x')
ylabel('time')
zlabel('Temperature')
```

Nghiệm chính xác:

```matlab
function u2 = exact_u(x,t)
u2 = exp(-(pi^2)*t)*sin(pi*x);
end
```

Trong đó, chúng ta sử dụng chương trình con để tính:

```matlab
function u = u0(x)
% Initial condition
u = sin(pi*x);
```

## Tài liệu

1. W. Cheney, D. Kincaid. 2008. *Numerical Mathematics and Computing*, Sixth edition. Belmont, CA: Thomson, 582–624.
2. E. K. P. Chong, S. H. Zak. 2001. *An Introduction to Optimization*, Second edition. New York: John Wiley & Sons, Inc.
3. R. J. Lopez. 2001. *Advanced Engineering Mathematics*. Addison Wesley.
4. G. E. Forsythe, W. R. Wasow. 1960. *Finite Difference Methods for Partial Differential Equations*. New York: John Wiley & Sons, Inc.
5. G. F. D. Duff, D. Naylor. 1966. *Differential Equations of Applied Mathematics*. New York: John Wiley & Sons, Inc.
6. G. F. D. Duff, D. Naylor. 1966. *Differential Equations of Applied Mathematics*. New York: John Wiley & Sons, Inc.
7. R. J. LeVeque. 2007. *Finite Difference Methods for Ordinary and Partial Differential Equations*. Philadelphia: SIAM.
8. E. D. Rainville, P. E. Bedient, R. E. Bedient. 1997. *Elementary Differential Equations*, Eighth edition. New Jersey: Prentice Hall, Inc.
9. S. C. Chapra. 2012. *Applied Numerical Methods with Matlab for Engineers and Scientists*, Third edition. New York: McGraw-Hill.
10. P. D. Lax. *Hyperbolic Systems of Conservation Laws and the Mathematical Theory of Shock Waves*. Society for Industrial and Applied Mathematics, Philadelphia, 1973, October 8.
11. B. L. Keyfitz. *Self-similar solutions of two-dimensional conservation laws*. Journal of Hyperbolic Differential Equations, 2004.
12. W. Boyce and R. D. Prima. *Elementary Differential Equations and Boundary Value Problems*. John Wiley & Sons Ltd., Hoboken, N.J., Eighth edition, 2005.
13. L. C. Evans. *Partial Differential Equations*, volume 19 of Graduate Studies in Mathematics. American Mathematical Society, Providence, RI, Second edition, 2010.
14. R. Haberman. *Applied Partial Differential Equations*. Prentice Hall Inc., Upper Saddle River, N.J., Fourth edition, 2004.
15. T. Myint-U, L. Debnath. *Linear Partial Differential Equations for Scientists and Engineers*. Birkhäuser Boston Inc., Boston, MA, Fourth edition, 2007.
16. F. John. *Partial Differential Equations*, volume 1 of Applied Mathematical Sciences. Springer-Verlag, New York, Fourth edition, 1982.
17. M. A. Pinsky. *Partial Differential Equations and Boundary Value Problems with Applications*. Waveland Press Inc., Prospect Heights, Illinois, Third edition, 2003.
18. I. P. Stavroulakis, S. A. Tersian. *Partial Differential Equations*. World Scientific Publishing Co. Inc., River Edge, NJ, second edition, 2004. An introduction with Mathematica and MAPLE.
19. W. A. Strauss. *Partial Differential Equations*. John Wiley & Sons Ltd., Chichester, Second edition, 2008.
20. S. Attaway. *MATLAB: A Practical Introduction to Programming and Problem Solving*, Elsevier Science, Burlington, MA, 2009.
21. D. Hanselman, B. Littlefield. *Mastering MATLAB 7*, Prentice Hall, Upper Saddle River, NJ, 2005.
22. C. B. Moler. *Numerical Computing with MATLAB*, SIAM, Philadelphia, 2004.
23. W. J. Palm. *A Concise Introduction to MATLAB*, McGraw-Hill, New York, 2007.
