---
layout: epsilon_article
issue_slug: "so-13"
slug: "14-song-luu-dong-va-ung-dung-vao-mo-hinh-lan-truyen-dich-benh"
section: "Toán ứng dụng"
title: "Sóng lưu động và ứng dụng vào mô hình lan truyền dịch bệnh"
author: "Võ Hoàng Hưng, Nguyễn Đặng Minh Huy, Võ Hoàng Trọng, Võ Anh Kiệt"
pages: "158–181"
year: 2017
lang: vi
permalink: /epsilon/so-13/song-luu-dong-va-ung-dung-vao-mo-hinh-lan-truyen-dich-benh/
---

**Tác giả:** Võ Hoàng Hưng, Nguyễn Đặng Minh Huy, Võ Hoàng Trọng, Võ Anh Kiệt

---

## 1. Phương trình sóng lưu động

Phương trình Fisher sau khi viết gọn các tham số sẽ có dạng:

$$\frac{\partial \beta}{\partial t} = \frac{\partial^2 \beta}{\partial z^2} + \beta(1 - \beta), \qquad (1)$$

trong đó $$\beta$$ là hàm số theo hai biến $$z, t$$ và không phụ thuộc tham số. Nghiệm của phương trình phụ thuộc vào điều kiện đầu và điều kiện biên:

$$\beta(z, t) \to \beta_{\pm\infty} \text{ khi } z \to \pm\infty, \qquad \beta(z, t = 0) = \beta_0(z), \qquad (2)$$

với $$\beta_{\pm\infty}, \beta_0$$ là những hằng số.

### 1.1. Một số điểm chính

#### 1.1.1. Xây dựng phương trình sóng lưu động

Ta tìm nghiệm có dạng sóng lưu động (hàm không thay đổi hình dạng và chuyển động với vận tốc $$v$$). Xét phép biến đổi $$y = z - vt$$ và hàm số $$B : \mathbb{R} \to \mathbb{R}$$ thỏa $$B(y) = \beta(z, t)$$. Sử dụng quy tắc đạo hàm hàm hợp:

$$\frac{\partial \beta}{\partial z} = \frac{\partial B}{\partial y}, \qquad \frac{\partial^2 \beta}{\partial z^2} = \frac{\partial^2 B}{\partial y^2}, \qquad \frac{\partial \beta}{\partial t} = -v\frac{\partial B}{\partial y}. \qquad (3), (4)$$

Thay vào $$(1)$$ ta được:

$$B'' + vB' + B(1 - B) = 0, \qquad (5)$$

với $$B(y) \to B(\pm\infty)$$ khi $$y \to \pm\infty$$ là các hằng số.

#### 1.1.2. Điều kiện biên

Ta chỉ tìm $$B(y) \in [0, 1]$$ với mọi $$y \in \mathbb{R}$$.

- **Giá trị biên:** Cần $$B(+\infty), B(-\infty), B'(+\infty), B'(-\infty)$$ hữu hạn. Khi đó $$B(+\infty), B(-\infty)$$ chỉ có thể bằng $$0$$ hoặc $$1$$. Thật vậy, nếu $$\lim_{y \to \infty} B(y) = a \in (0, 1)$$, chọn $$\varepsilon = \min\left\{\frac{a}{2}, \frac{1-a}{2}\right\} > 0$$ thì tồn tại $$y_0 > 0$$ sao cho $$B(y)(1 - B(y)) > \frac{a(1-a)}{2}$$ với mọi $$y \ge y_0$$, suy ra $$\int_{-\infty}^{+\infty} B(y)(1 - B(y))\,dy = \infty$$. Lấy tích phân hai vế của $$(5)$$ trên $$\mathbb{R}$$:
  $$[B'(y) + vB(y)]_{-\infty}^{+\infty} + \int_{-\infty}^{+\infty} B(y)(1 - B(y))\,dy = 0, \qquad (7)$$
  vô lý vì số hạng đầu hữu hạn. Không mất tính tổng quát, giả sử $$(B(-\infty), B(+\infty)) = (1, 0)$$, khi đó $$v \ge 0$$.
- **Đạo hàm tại vô cực $$B'(\pm\infty) = 0$$:** Với $$y \to +\infty$$, với mỗi $$n > 2$$ tồn tại $$\delta_n > 0$$ sao cho $$0 < B(y) < \frac{1}{n}$$ với mọi $$y > \delta_n$$. Trên $$(0, \frac{1}{n})$$, hàm $$g(t) = t - t^2$$ thỏa $$0 < g(t) < \frac{1}{n} - \frac{1}{n^2}$$, nên:
  $$-\left(\frac{1}{n} - \frac{1}{n^2}\right) < B''(y) + vB'(y) < 0.$$
  Xét $$u(y) = e^{vy}B'(y)$$ có $$u'(y) < 0$$ nên $$B'(y) < e^{v\delta_n}B'(\delta_n)e^{-vy}$$, cho $$y \to +\infty$$ thu được $$B'(+\infty) \le 0$$. Tương tự xét $$h(y) = e^{vy}\left(B'(y) + \left(\frac{1}{n} - \frac{1}{n^2}\right)\frac{1}{v}\right)$$ có $$h'(y) > 0$$, cho $$y \to +\infty$$ rồi $$n \to +\infty$$ thu được $$B'(+\infty) \ge 0$$. Vậy $$B'(+\infty) = 0$$. Đối xứng qua phép đặt $$\tilde{B}(w) = B(-w)$$ thu được $$B'(-\infty) = 0$$.

#### 1.1.3. Tiệm cận theo thời gian

Kolmogorov đã chứng minh rằng khi $$t \to \infty$$, nghiệm của $$(1)$$–$$(2)$$ với điều kiện đầu dạng hàm có giá compact hoặc dạng Heaviside tiến về nghiệm sóng lưu động thỏa $$(5)$$ với $$v \ge 2$$. Nếu $$B(y)$$ là nghiệm của $$(5)$$ thì $$B(y + A)$$ cũng là nghiệm với mọi hằng số $$A$$ (tương ứng sự tịnh tiến của sóng).

![Đồ thị minh họa nghiệm sóng lưu động Fisher với v = 2](/public/epsilon/so-13/figures/fig14-1.svg)

### 1.2. Sự tồn tại nghiệm và mặt phẳng pha

Đặt $$\gamma = B' = f(B, \gamma)$$ và $$\gamma' = -v\gamma - B(1 - B) = g(B, \gamma)$$.

**Bài tập 1.** Chứng tỏ điểm cân bằng $$(B, \gamma) = (1, 0)$$ luôn là điểm yên ngựa và $$(0, 0)$$ là điểm ổn định (stable node) khi $$v \ge 2$$ và ổn định xoắn ốc (stable spiral) khi $$v < 2$$.

**Giải.** Ma trận Jacobi là:

$$J = \begin{pmatrix} 0 & 1 \\ -1 + 2B & -v \end{pmatrix}.$$

- Tại $$(0, 0)$$: phương trình đặc trưng $$\lambda^2 + v\lambda + 1 = 0$$ cho $$\lambda = \frac{-v \pm \sqrt{v^2 - 4}}{2}$$. Nếu $$v < 2$$, $$\lambda = -v/2 \pm i\mu$$ là nghiệm phức nên $$(0, 0)$$ là điểm xoắn ốc ổn định. Nếu $$v \ge 2$$, hai nghiệm đều thực âm nên $$(0, 0)$$ là nút ổn định.
- Tại $$(1, 0)$$: phương trình đặc trưng $$\lambda^2 + v\lambda - 1 = 0$$ cho hai nghiệm thực trái dấu $$\lambda_\pm = \frac{-v \pm \sqrt{v^2 + 4}}{2}$$, nên $$(1, 0)$$ là điểm yên ngựa.

**Bài tập 2.** Tại sao nghiệm với $$v < 2$$ không thực tế?

**Giải.** Nếu $$v < 2$$, quỹ đạo tiến về $$(0, 0)$$ theo hình xoắn ốc sẽ làm $$B(y) < 0$$ tại một vài điểm, điều này phi lý về mặt vật lý/sinh học.

**Bài tập 3–7 (Tồn tại nghiệm đơn điệu với $$v \ge 2$$).** Tại điểm yên ngựa $$(1, 0)$$, hướng vector riêng của đa tạp không ổn định là $$\nabla = \frac{\pm v + \sqrt{v^2 + 4}}{2}$$. Với $$y < 0$$ đủ nhỏ, quỹ đạo đi ra từ $$(1, 0)$$ theo hướng giảm $$B$$ ($$B' = \gamma < 0$$) đi vào miền tam giác:

$$R = \{(B, \gamma) : \gamma \le 0,\ B \in [0, 1],\ \gamma \ge -B\}.$$

Kiểm tra trên ba biên $$L_1 = \{\gamma = 0, B \in (0, 1)\}$$, $$L_2 = \{B = 1, \gamma \in (-1, 0)\}$$, $$L_3 = \{\gamma = -B, B \in (0, 1]\}$$:
- Trên $$L_1$$: $$\frac{d\gamma}{dB} = -v - \frac{B(1-B)}{\gamma} \to -\infty$$, hướng vào trong $$R$$.
- Trên $$L_2$$: $$\frac{d\gamma}{dB} = -v < 0$$ và $$\gamma < 0$$, quỹ đạo tiếp tục đi vào $$R$$.
- Trên $$L_3$$: $$\frac{d\gamma}{dB}\big\rvert_{\gamma = -B} = -v + (1 - B) = (-v + 2) - (1 + B) < -1$$, quỹ đạo giữ trong $$R$$.

Do đó quỹ đạo không bao giờ rời khỏi $$R$$ và tiến về $$(0, 0)$$ khi $$y \to +\infty$$, cho nghiệm đơn điệu giảm duy nhất (sai khác tịnh tiến) với mọi $$v \ge 2$$.

---

## 2. Mô hình lan truyền dịch bệnh

### 2.1. Lịch sử và phân lớp SIR

Vào giữa thế kỷ 14, đại dịch "Cái Chết Đen" (dịch hạch) bùng phát ở châu Âu từ Ý (12/1347), lan rộng 200–400 dặm mỗi năm. Để mô hình hóa dịch bệnh trên quần thể cố định, ta chia dân số thành 3 lớp:
- **Lớp dễ bệnh $$S$$:** Chưa mắc bệnh và có nguy cơ nhiễm bệnh.
- **Lớp nhiễm bệnh $$I$$:** Đã mắc bệnh và có khả năng lây truyền.
- **Lớp hết bệnh $$R$$:** Đã khỏi bệnh hoặc đã tử vong.

### 2.2. Mô hình SIR (Kermack–McKendrick, 1927)

Theo định luật tác dụng khối lượng với tốc độ lây nhiễm $$r > 0$$ và tốc độ hết bệnh $$a > 0$$:

$$S + I \xrightarrow{r} 2I, \qquad I \xrightarrow{a} R.$$

Hệ phương trình Kermack–McKendrick:

$$\frac{dS}{dt} = -rSI, \qquad (12)$$

$$\frac{dI}{dt} = rSI - aI, \qquad (13)$$

$$\frac{dR}{dt} = aI. \qquad (14)$$

Vì $$\frac{d}{dt}(S + I + R) = 0$$ nên $$S(t) + I(t) + R(t) = N = S_0 + I_0$$ (với $$R(0) = 0$$).

![Quỹ đạo pha (S, I) của mô hình SIR](/public/epsilon/so-13/figures/fig14-2.svg)

1. **Điều kiện lan rộng:** Đặt $$\rho = \frac{a}{r}$$ (tốc độ hết bệnh tương đối). Vì $$\frac{dS}{dt} \le 0$$ nên $$S \le S_0$$. Nếu $$S_0 < \rho$$ thì $$\frac{dI}{dt} = I(rS - a) \le 0$$ với mọi $$t \ge 0$$, dịch không lan rộng. Nếu $$S_0 > \rho$$ thì $$I(t)$$ tăng ban đầu, dịch bùng phát.
2. **Số người nhiễm cực đại:** Chia $$(13)$$ cho $$(12)$$ thu được phương trình quỹ đạo pha:
   $$\frac{dI}{dS} = -1 + \frac{\rho}{S} \implies I + S - \rho\ln S = I_0 + S_0 - \rho\ln S_0. \qquad (21)$$
   Cực đại đạt tại $$S = \rho$$ (nếu $$S_0 > \rho$$):
   $$I_{\max} = \begin{cases} I_0, & S_0 < \rho, \\ I_0 + S_0 - \rho + \rho\ln\left(\dfrac{\rho}{S_0}\right), & S_0 > \rho. \end{cases} \qquad (23)$$
3. **Tổng số người nhiễm bệnh:** Khi $$t \to \infty$$, $$I(\infty) = 0$$ nên $$R(\infty) = N - S(\infty)$$, với $$S(\infty) \in (0, \rho]$$ là nghiệm của:
   $$S(\infty) - \rho\ln S(\infty) = N - \rho\ln S_0. \qquad (25)$$

### 2.3. Ứng dụng dữ liệu thực tế

Năm 1978, tạp chí *The Lancet* công bố số liệu dịch cúm tại một trường nội trú nam sinh ($$N = 763$$, $$S_0 = 762$$, $$I_0 = 1$$). Khớp mô hình SIR cho $$\rho = 202$$, $$r = 2.18 \times 10^{-3}\ \text{ngày}^{-1}$$.

### 2.4. Mô hình SIR trong không gian không thuần nhất

Xét sự lan truyền bệnh dại trên loài sói đỏ ở châu Âu (bắt đầu từ Ba Lan năm 1939, lan sang Tây Âu với tốc độ 30–60 km/năm). Sói dại di chuyển với hệ số khuếch tán $$D\ \text{km}^2/\text{năm}$$. Mô hình SIR một chiều:

$$\frac{\partial S}{\partial t} = -rIS, \qquad \frac{\partial I}{\partial t} = D\frac{\partial^2 I}{\partial x^2} + rIS - aI, \qquad \frac{\partial R}{\partial t} = aI. \qquad (27)-(29)$$

Đặt các biến không thứ nguyên $$I^* = \frac{I}{S_0}$$, $$S^* = \frac{S}{S_0}$$, $$x^* = \sqrt{\frac{rS_0}{D}}\,x$$, $$t^* = rS_0 t$$, $$\lambda = \frac{a}{rS_0}$$, bỏ dấu sao thu được hệ rút gọn:

$$\frac{\partial S}{\partial t} = -IS, \qquad \frac{\partial I}{\partial t} = \frac{\partial^2 I}{\partial x^2} + I(S - \lambda). \qquad (32)$$

Tìm nghiệm sóng lưu động $$S(x, t) = S(y)$$, $$I(x, t) = I(y)$$ với $$y = x - ct$$:

$$cS' - IS = 0, \qquad I'' + cI' + I(S - \lambda) = 0, \qquad (34)$$

với điều kiện biên $$S(\infty) = 1$$, $$S'(-\infty) = 0$$, $$I(\infty) = I(-\infty) = 0$$ và $$\lambda < 1$$.

- **Tốc độ sóng tối thiểu:** Tuyến tính hóa quanh $$S = 1 - P$$ ($$P$$ nhỏ) thu được $$I'' + cI' + I(1 - \lambda) = 0$$. Để nghiệm không dao động âm tại $$I \to 0$$, biệt thức $$\Delta = c^2 - 4(1 - \lambda) \ge 0$$, suy ra:
  $$c \ge c_{\min} = 2\sqrt{1 - \lambda}.$$
- **Mức độ nghiêm trọng của dịch bệnh:** Thay $$I = \frac{cS'}{S}$$ vào phương trình thứ hai của $$(34)$$ và lấy nguyên hàm:
  $$(I' + cI) + c(S - \lambda\ln S) = c. \qquad (36)$$
  Cho $$y \to -\infty$$ (với $$I(-\infty) = I'(-\infty) = 0$$), đặt $$\sigma = S(-\infty)$$ là mật độ sói khỏe sống sót sau sóng dịch:
  $$\sigma - \lambda\ln\sigma = 1. \qquad (37)$$

![Mật độ sói khỏe sống sót sigma theo tham số lambda](/public/epsilon/so-13/figures/fig14-3.svg)

Hàm $$f(\sigma) = \sigma - \lambda\ln\sigma - 1$$ đạt cực tiểu tại $$\sigma = \lambda$$ và luôn có nghiệm duy nhất $$\sigma \in (0, \lambda)$$. Khi $$\lambda = 0.5$$ thì $$\sigma \approx 0.2$$ (khoảng 20% sói sống sót sau làn sóng đầu tiên).

---

## Tài liệu tham khảo

1. Kermack, W. O. và A. G. McKendrick, *"A contribution to the mathematical theory of epidemics"*, Proceedings of the Royal Society of London A, Vol. 115, No. 772 (1927), pp. 700–721.
2. Murray, J. D., *Mathematical Biology I: An Introduction*, Springer New York, 2002.
3. Murray, J. D., *Mathematical Biology II: Spatial Models and Biomedical Applications*, Springer New York, 2003.
