---
layout: epsilon_article
issue_slug: "so-13"
slug: "06-cac-phuong-phap-sai-phan-huu-han-cho-phuong-trinh-dao-ham-rieng"
section: "Toán học ứng dụng"
title: "Các phương pháp sai phân hữu hạn cho phương trình đạo hàm riêng (tiếp theo)"
author: "Henry Tran"
pages: "43–66"
year: 2017
lang: vi
permalink: /epsilon/so-13/cac-phuong-phap-sai-phan-huu-han-cho-phuong-trinh-dao-ham-rieng/
---

*Henry Tran (Wayne State University, Michigan, USA)*

> **Lời Ban Biên tập:** Bài viết của tác giả Henry Tran có nguyên bản là tiếng Anh, có ba phần chính gồm:
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Parabolic.
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Hyperbolic.
> - Lý thuyết và ứng dụng lập trình MATLAB trong phương trình Elliptic.
>
> Chúng tôi đã đăng phần đầu ở Epsilon số 11. Ở số báo này, chúng tôi sẽ đăng tiếp hai phần còn lại, về Hyperbolic và Elliptic.

## 1. Các dạng toán Hyperbolic

### 1.1. Phương trình đạo hàm riêng dạng Hyperbolic

Một phương trình đạo hàm riêng bậc hai có dạng

$$a\frac{\partial^2 u}{\partial x^2} + 2b\frac{\partial^2 u}{\partial x \partial y} + c\frac{\partial^2 u}{\partial y^2} + d\frac{\partial u}{\partial x} + e\frac{\partial u}{\partial y} + f = 0$$

được gọi là bài toán hyperbolic nếu ma trận

$$M = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$$

thỏa mãn điều kiện $$\det(M) = ac - b^2 < 0$$.

Phương trình sóng là một dạng cơ bản của PDEs trong bài toán hyperbolic của không gian một chiều với $$a = 1$$.

### 1.2. Bài toán mô hình phương trình sóng

Phương trình sóng được viết dưới dạng

$$\frac{\partial^2}{\partial t^2} u(x, t) = \frac{\partial^2}{\partial x^2} u(x, t).$$

Chúng ta có thể viết lại thành

$$\frac{1}{h^2}[u(x + h, t) - 2u(x, t) + u(x - h, t)] = \frac{1}{k^2}[u(x, t + k) - 2u(x, t) + u(x, t - k)].$$

Ta cũng có công thức

$$u(x, t + k) = \rho u(x + h, t) + 2(1 - \rho) u(x, t) + \rho u(x - h, t) - u(x, t - k) \qquad (*).$$

Điều kiện ổn định ở đây là $$\rho = \frac{k^2}{h^2} \le 1$$.

Phương trình sóng và các điều kiện ban đầu là

$$\begin{cases} \dfrac{\partial^2}{\partial t^2} u(x, t) = \dfrac{\partial^2}{\partial x^2} u(x, t) \\ u(x, 0) = f(x) \\ u_t(x, 0) = 0 \\ u(0, t) = u(1, t) = 0 \end{cases}$$

trong đó $$0 \le x \le 1$$ và $$0 \le t$$.

Nhắc lại rằng $$u_t(x, t) = \frac{1}{k}[u(x, t + k) - u(x, t)]$$. Từ $$t = 0$$, ta có $$\frac{1}{k}[u(x, k) - u(x, 0)]$$. Do đó, ta cũng có hệ phương trình tương tự

$$\begin{cases} \dfrac{\partial^2}{\partial t^2} u(x, t) = \dfrac{\partial^2}{\partial x^2} u(x, t) \\ u(x, 0) = f(x) \\ u_t(x, 0) = \dfrac{1}{k}[u(x, k) - u(x, 0)] = 0 \\ u(0, t) = u(1, t) = 0 \end{cases}$$

với $$0 \le x \le 1$$ và $$0 \le t$$.

Từ phương trình của điều kiện ban đầu với điều kiện đầu tiên của $$u_t(x, 0) = 0$$ là $$\frac{1}{k}[u(x, k) - u(x, 0)] = 0$$, chúng ta có thể kết luận điều kiện đầu tiên của $$u(x, k) = u(x, 0) = f(x)$$. Thay $$t = 0$$ trong $$(*)$$, ta được

$$u(x, k) = \rho u(x + h, 0) + 2(1 - \rho) u(x, 0) + \rho u(x - h, 0) - u(x, -k).$$

Sử dụng xấp xỉ sai số trung tâm, ta có

$$\frac{1}{2k}[u(x, k) - u(x, -k)] = 0.$$

Do đó, ta có điều kiện thứ hai của hệ điều kiện biên của $$(x, k)$$ là

$$u(x, k) = \frac{1}{2}\rho[f(x + h) + f(x - h)] + (1 - \rho)f(x).$$

### 1.3. Công thức tường minh

#### 1.3.1. Phương pháp tường minh sử dụng công thức

Từ phương trình ban đầu, bằng việc dùng biến $$h, k$$ lần lượt ký hiệu cho số gia của các biến $$x, t$$, chúng ta có

$$\frac{1}{h^2}[u(x + h, t) - 2u(x, t) + u(x - h, t)] = \frac{1}{k^2}[u(x, t + k) - 2u(x, t) + u(x, t - k)].$$

Nó cũng có thể viết thành dạng

$$u(x, t + k) = \rho u(x + h, t) + 2(1 - \rho) u(x, t) + \rho u(x - h, t) - u(x, t - k).$$

Ở đây, điều kiện ổn định là $$\rho = \frac{k^2}{h^2} \le 1$$.

Chúng ta có năm điểm được biểu diễn ở lược đồ sau:

![Lược đồ 5 điểm cho phương trình sóng](/public/epsilon/so-13/figures/fig06-1.svg)

#### 1.3.2. Giải phương trình sóng và lập trình tính toán

**a) Ví dụ.** Chúng ta có hệ phương trình

$$\begin{cases} \dfrac{\partial^2}{\partial t^2} u(x, t) = \dfrac{\partial^2}{\partial x^2} u(x, t) \\ u(x, 0) = f(x) \\ \dfrac{1}{k}[u(x, k) - u(x, 0)] = 0 \\ u(0, t) = u(1, t) = 0 \end{cases}$$

Sử dụng phần mềm MATLAB để giải với $$f(x) = \sin 2\pi x$$, $$T = 1$$, $$L = 1$$, $$n_t = 200$$, $$n_x = 32$$. Điều kiện ban đầu là $$u(0, t) = u(1, t) = 0$$ và $$\frac{1}{k}[u(x, k) - u(x, 0)] = 0$$ hay

$$u(x, k) = \frac{1}{2}\rho[f(x + h) + f(x - h)] + (1 - \rho)f(x).$$

**b) Lập trình tính toán.** Nghiệm chính xác là

$$u_{\text{exact}}(x, t) = \frac{1}{2}[\sin 2\pi(x + t) + \sin 2\pi(x - t)]$$

tại $$T = 1$$. Bằng cách tính các sai số giữa nghiệm gần đúng và nghiệm chính xác với $$T = 1, L = 1, n_t = 200$$ và $$n_x = 4, 8, 16, 32, 64$$, ta có bảng sau:

| $$N$$ | Sai số (phương pháp tường minh vs. nghiệm chính xác) | Bậc hội tụ |
|---|---|---|
| 4 | `1.5594e-01` | $$0$$ |
| 8 | `4.0052e-02` | $$\alpha_4 = 1{,}9611$$ |
| 16 | `1.0073e-02` | $$\alpha_8 = 1{,}9913$$ |
| 32 | `2.5219e-03` | $$\alpha_{16} = 1{,}9980$$ |
| 64 | `6.3059e-04` | $$\alpha_{32} = 1{,}9997$$ |

## 2. Các dạng toán Elliptic

Một phương trình đạo hàm riêng bậc hai có dạng

$$a\frac{\partial^2 u}{\partial x^2} + 2b\frac{\partial^2 u}{\partial x \partial y} + c\frac{\partial^2 u}{\partial y^2} + d\frac{\partial u}{\partial x} + e\frac{\partial u}{\partial y} + f = 0$$

được gọi là bài toán elliptic nếu ma trận

$$M = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$$

thỏa mãn điều kiện $$\det(M) = ac - b^2 > 0$$.

Phương trình Helmholtz là dạng đơn giản của PDEs trong bài toán elliptic của không gian một chiều với $$a = 1$$.

### 2.1. Bài toán mô hình phương trình Helmholtz

Giả sử hàm số $$u = u(x, y)$$ có hai biến là $$x$$ và $$y$$, hàm này không xác định được cụ thể nhưng là duy nhất. Ta giả sử vùng $$R$$ được cho trước là mặt phẳng hai chiều $$xy$$:

$$\begin{cases} \nabla^2 u + fu = g \\ (x, y) \text{ biết trước trên } R \end{cases} \qquad (**)$$

với $$\nabla^2 u(x, y) = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2}$$, $$f = f(x, y)$$ và $$g = g(x, y)$$ là các hàm được định nghĩa trong $$R$$.

- Nếu $$f$$ là hàm hằng thì $$(**)$$ được gọi là phương trình Helmholtz.
- Nếu thay $$f = g = 0$$ vào $$(**)$$, ta có phương trình Laplace:

$$\nabla^2 u(x, y) = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = 0.$$

- Nếu thay $$f = 0, g \ne 0$$ vào $$(**)$$, ta có phương trình Poisson:

$$\nabla^2 u(x, y) = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = g(x, y).$$

### 2.2. Công thức tường minh

Xét bài toán elliptic:

$$\begin{cases} \nabla^2 u + fu = g & \text{nằm trong } \Omega = [0, 1]^2 \\ u = 0 & \text{trên } \partial\Omega \end{cases}$$

Tương tự các phần trước, ta sẽ tìm nghiệm gần đúng của bài toán trên bằng phương pháp sai phân hữu hạn. Chúng ta bắt đầu bởi công thức đơn giản:

$$f_{xx} = \frac{\partial^2 f}{\partial x^2} \approx \frac{1}{h^2}[f(x + h, y) - 2f(x, y) + f(x - h, y)]$$

$$f_{yy} = \frac{\partial^2 f}{\partial y^2} \approx \frac{1}{h^2}[f(x, y + h) - 2f(x, y) + f(x, y - h)]$$

Sử dụng $$(**)$$, ta có 5 điểm trong phương trình Laplace:

$$\nabla^2 u = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \approx \frac{1}{h^2}[u(x + h, y) + u(x - h, y) + u(x, y + h) + u(x, y - h) - 4u(x, y)].$$

Trở lại bài toán ban đầu, ta định nghĩa $$x_i = ih, y_j = jh$$ với $$i, j \ge 0$$. Ta sẽ viết các hàm như sau $$u_{ij} = u(x_i, y_j)$$, $$f_{ij} = f(x_i, y_j)$$, $$g_{ij} = g(x_i, y_j)$$ và 5 điểm sẽ bao gồm:

$$(\nabla^2 u)_{ij} \approx \frac{1}{h^2}[u_{i+1,j} + u_{i-1,j} + u_{i,j+1} + u_{i,j-1} - 4u_{i,j}].$$

Phương trình $$(**)$$ được viết dưới dạng

$$-u_{i+1,j} - u_{i-1,j} - u_{i,j+1} - u_{i,j-1} + (4 - h^2 f_{i,j})u_{ij} = h^2 g_{i,j}.$$

Dạng của phương trình được mô tả trong lược đồ 5 hệ số sau:

![Lược đồ 5 điểm cho phương trình Helmholtz](/public/epsilon/so-13/figures/fig06-2.svg)

Xét bài toán elliptic trong trường hợp $$n = 3$$. Ta dùng lưới tọa độ gồm 9 điểm bên trong và các điểm trên biên (đều bằng 0 trong trường hợp điều kiện biên thuần nhất; trong một số trường hợp khác có thể khác 0):

![Lưới điểm cho trường hợp n = 3](/public/epsilon/so-13/figures/fig06-3.svg)

Mô hình này bao gồm 9 điểm lưới ở trong. Để xem xét các điểm trên biên, ta có hệ 9 phương trình như sau:

$$\begin{cases}
- u_{21} - u_{01} - u_{12} - u_{10} + (4 - h^2 f_{11})u_{11} = -h^2 g_{11} \\
- u_{31} - u_{11} - u_{22} - u_{20} + (4 - h^2 f_{21})u_{21} = -h^2 g_{21} \\
- u_{41} - u_{21} - u_{32} - u_{30} + (4 - h^2 f_{31})u_{31} = -h^2 g_{31} \\
- u_{22} - u_{02} - u_{13} - u_{11} + (4 - h^2 f_{12})u_{12} = -h^2 g_{12} \\
- u_{32} - u_{12} - u_{23} - u_{21} + (4 - h^2 f_{22})u_{22} = -h^2 g_{22} \\
- u_{42} - u_{22} - u_{33} - u_{31} + (4 - h^2 f_{32})u_{32} = -h^2 g_{32} \\
- u_{23} - u_{03} - u_{14} - u_{12} + (4 - h^2 f_{13})u_{13} = -h^2 g_{13} \\
- u_{33} - u_{13} - u_{24} - u_{22} + (4 - h^2 f_{23})u_{23} = -h^2 g_{23} \\
- u_{43} - u_{23} - u_{34} - u_{32} + (4 - h^2 f_{33})u_{33} = -h^2 g_{33}
\end{cases}$$

Tiếp theo, chúng ta sẽ xây dựng hệ phương trình bởi công thức $$Au = b$$, trong đó $$A$$ là ma trận của hệ tuyến tính với kích thước $$3^2 \times 3^2$$. Ta có

$$u = [u_{11}, u_{21}, u_{31}, u_{12}, u_{22}, u_{32}, u_{13}, u_{23}, u_{33}]^T$$

trong đó

$$A = \begin{bmatrix}
x_{11} & -1 & 0 & -1 & 0 & 0 & 0 & 0 & 0 \\
-1 & x_{22} & -1 & 0 & -1 & 0 & 0 & 0 & 0 \\
0 & -1 & x_{33} & 0 & 0 & -1 & 0 & 0 & 0 \\
-1 & 0 & 0 & x_{44} & -1 & 0 & -1 & 0 & 0 \\
0 & -1 & 0 & -1 & x_{55} & -1 & 0 & -1 & 0 \\
0 & 0 & -1 & 0 & -1 & x_{66} & 0 & 0 & -1 \\
0 & 0 & 0 & -1 & 0 & 0 & x_{77} & -1 & 0 \\
0 & 0 & 0 & 0 & -1 & 0 & -1 & x_{88} & -1 \\
0 & 0 & 0 & 0 & 0 & -1 & 0 & -1 & x_{99}
\end{bmatrix}$$

với $$x_{11} = 4 - h^2 f_{11}$$, $$x_{22} = 4 - h^2 f_{21}$$, $$x_{33} = 4 - h^2 f_{31}$$, $$x_{44} = 4 - h^2 f_{12}$$, $$x_{55} = 4 - h^2 f_{22}$$, $$x_{66} = 4 - h^2 f_{32}$$, $$x_{77} = 4 - h^2 f_{13}$$, $$x_{88} = 4 - h^2 f_{23}$$, $$x_{99} = 4 - h^2 f_{33}$$, và

$$b = \begin{bmatrix}
-h^2 g_{11} + u_{10} + u_{01} \\
-h^2 g_{21} + u_{20} \\
-h^2 g_{31} + u_{30} + u_{41} \\
-h^2 g_{12} + u_{02} \\
-h^2 g_{22} \\
-h^2 g_{32} + u_{42} \\
-h^2 g_{13} + u_{14} + u_{03} \\
-h^2 g_{23} + u_{24} \\
-h^2 g_{33} + u_{34} + u_{43}
\end{bmatrix}$$

trong đó $$u_{10}, u_{01}, u_{20}, u_{30}, u_{41}, u_{02}, u_{42}, u_{14}, u_{03}, u_{24}, u_{34}, u_{43}$$ là các điểm trên biên nên chúng đều phải bằng 0 (với điều kiện biên thuần nhất). Nếu $$f(x, y) < 0$$ thì $$A$$ là ma trận chéo hoá được.

Tổng quát, ta có hệ phương trình $$Mu = b$$, trong đó $$M$$ là ma trận của hệ phương trình tuyến tính với kích thước $$n^2 \times n^2$$,

$$u = [u_{11}, u_{21}, \dots, u_{n1}, u_{12}, u_{22}, \dots, u_{n2}, \dots, u_{1n}, u_{2n}, \dots, u_{nn}]^T.$$

Cụ thể, $$x_{11} = 4 - h^2 f_{11}$$, $$x_{22} = 4 - h^2 f_{21}$$, ..., $$x_{nn} = 4 - h^2 f_{n1}$$, $$x_{(n+1)(n+1)} = 4 - h^2 f_{12}$$, ..., $$x_{n^2 n^2} = 4 - h^2 f_{nn}$$ nằm trên đường chéo chính, và hai đường chéo chứa các số $$-1$$ nằm bên cạnh đường chéo chính: nếu $$\bmod(i, n) \ne 0$$ thì $$M(i, i + 1) = M(i + 1, i) = -1$$, ngược lại bằng $$0$$; và $$M(i, i + n) = -1$$ với $$i = 1, \dots, n^2 - n$$, $$M(i + n, i) = -1$$ với $$i = 1, \dots, n^2 - n$$.

### 2.3. Ví dụ và lập trình tính toán

Xét bài toán elliptic:

$$\begin{cases} \nabla^2 u + fu = g & \text{nằm trong } \Omega = [0, 1]^2 \\ u = q & \text{trên } \partial\Omega \end{cases}$$

với $$u_{\text{exact}} = q = \sin \pi x + \cos \pi y$$ hoặc $$u_{\text{exact}} = q = \sin \pi(x + y)$$, trong đó $$f = 1$$ hoặc $$f = xy$$.

**Bảng hội tụ với $$f = 1$$, $$u_{\text{exact}} = \sin \pi x + \cos \pi y$$:**

| $$N$$ | Sai số (nghiệm xấp xỉ vs. nghiệm chính xác) | Bậc hội tụ |
|---|---|---|
| 2 | `0.0347` | `0` |
| 4 | `0.0093` | `1.9061` |
| 8 | `0.0023` | `1.9913` |
| 16 | `0.0006` | `1.9919` |
| 32 | `0.0001` | `1.9997` |

**Bảng hội tụ với $$f = 1$$, $$u_{\text{exact}} = \sin \pi(x + y)$$:**

| $$N$$ | Sai số (nghiệm xấp xỉ vs. nghiệm chính xác) | Bậc hội tụ |
|---|---|---|
| 2 | `0.0246` | `0` |
| 4 | `0.0061` | `2.0071` |
| 8 | `0.0016` | `1.9727` |
| 16 | `0.0004` | `1.9802` |
| 32 | `0.0001` | `2.000` |

## 3. Kết luận

### 3.1. Các bài toán Hyperbolic

Phương pháp sai phân hữu hạn cho PDEs của bài toán hyperbolic với dạng đơn giản nhất là phương trình sóng một chiều. Giá trị của $$h$$ và $$k$$ thỏa mãn điều kiện ổn định là $$\rho = \frac{k^2}{h^2} \le 1$$. Điều này có nghĩa là $$n_x \le n_T$$ (với $$L=T=1$$) và ta cần chọn giá trị thích hợp cho $$n_T$$ và $$n_x$$ trong chương trình MATLAB. Nghiệm hội tụ khi cố định $$n_T$$ và thay đổi $$n_x$$ phù hợp. Phương trình sóng có nhiều ứng dụng trong vật lý như sóng của chuỗi, sóng giật trong không khí, sóng cơ học lượng tử, các mô hình âm thanh của sóng địa chấn, sóng âm trong chất lỏng và khí...

### 3.2. Các bài toán Elliptic

Phương pháp sai phân hữu hạn cho PDEs của bài toán elliptic phức tạp hơn hai dạng toán trước. Ở đây, chúng ta đã dùng phương trình Helmholtz (bao gồm phương trình Laplace và Poisson) để xét bài toán này. Ta ký hiệu các điểm trên lưới ở trong và ở trên biên, xây dựng ma trận của hệ phương trình tuyến tính tổng quát rồi tìm véc-tơ vế phải $$b$$. Sự hội tụ của nghiệm xảy ra khi chọn giá trị $$N$$ đủ lớn. Các bài toán elliptic có nhiều ứng dụng trong vật lý tĩnh điện, kỹ thuật cơ khí và vật lý lý thuyết.

## 4. Phụ lục: Chương trình MATLAB

### 4.1. Bài toán mô hình phương trình sóng

```matlab
function hyperfdm_sol(L,T,nT,nx)
% Matlab Program : Hyperbolic problems: Wave equation u_xx = u_tt
dt = T/nT;
dx = L/nx;
rho = dt^2/(dx^2); % Stability parameter rho <= 1
u = zeros(nx+1,nT+1);
u3 = zeros(nx+1,nT+1);
x = zeros(nx+1,1);
time = zeros(nT+1,1);
for i = 1:nx+1
  x(i) = (i-1)*dx;
  u(i,1) = f0(x(i));
end
for k = 1:nT+1
  u(1,k) = 0.;
  u(nx+1,k) = 0.;
  time(k) = (k-1)*dt;
end
for k = 1:nT+1
  for i = 1:nx+1
    u3(i,k) = u_exact(x(i),time(k));
  end
end
for i = 2:nx
  u(i,2) = (1/2)*rho*(f0(x(i+1))+f0(x(i-1)))+(1-rho)*f0(x(i));
end
for k = 3:nT+1
  for i = 2:nx
    u(i,k) = rho*u(i+1,k-1)+2*(1-rho)*u(i,k-1)+rho*u(i-1,k-1)-u(i,k-2);
  end
end
end
```

### 4.2. Bài toán mô hình phương trình Helmholtz

```matlab
function FDM_singlerun(N)
% Solves u_xx + u_yy + f u = g in [0,1]^2
h = 1/N;
global x y P
x = zeros(N+1,1); y = zeros(N+1,1); P = zeros(N+1,N+1);
for i = 1:N+1; x(i) = (i-1)*h; end
for j = 1:N+1; y(j) = (j-1)*h; end
for j = 1:N+1
  P(1,j) = exact_u(0,y(j)); P(N+1,j) = exact_u(1,y(j));
end
for i = 1:N+1
  P(i,1) = exact_u(x(i),0); P(i,N+1) = exact_u(x(i),1);
end
A = zeros((N-1)^2,(N-1)^2);
for i = 1:(N-1)^2; A(i,i) = 4; end
for j = 1:N-1
  for i = 1:N-1
    idx = (j-1)*(N-1)+i;
    A(idx,idx) = A(idx,idx) - h^2*f(x(i+1),y(j+1));
  end
end
for i = 1:(N-1)^2-1
  if mod(i,N-1) ~= 0; A(i,i+1) = -1; end
end
for i = 1:(N-1)^2-(N-1); A(i,i+(N-1)) = -1; end
for i = 2:(N-1)^2
  if mod(i,N-1) ~= 1; A(i,i-1) = -1; end
end
for i = N:(N-1)^2; A(i,i-(N-1)) = -1; end
b = zeros((N-1)^2,1);
for j = 1:N-1
  for i = 1:N-1
    b((j-1)*(N-1)+i) = -h^2*g(x(i+1),y(j+1));
  end
end
for i = 1:N-1
  b(i) = b(i) + P(i+1,1);
  b((N-1)^2-(N-1)+i) = b((N-1)^2-(N-1)+i) + P(i+1,N+1);
  b((i-1)*(N-1)+1) = b((i-1)*(N-1)+1) + P(1,i+1);
  b(i*(N-1)) = b(i*(N-1)) + P(N+1,i+1);
end
u = A\b;
end
```

## Tài liệu tham khảo

Xem trong bài viết tại Epsilon số 11.
