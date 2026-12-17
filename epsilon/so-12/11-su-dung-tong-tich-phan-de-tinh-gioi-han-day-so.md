---
layout: epsilon_article
issue_slug: "so-12"
slug: "11-su-dung-tong-tich-phan-de-tinh-gioi-han-day-so"
section: "Chuyên đề"
title: "Sử dụng tổng tích phân để tính giới hạn dãy số"
author: "Nguyễn Tài Chung"
pages: "78–106"
year: 2016
lang: vi
permalink: /epsilon/so-12/su-dung-tong-tich-phan-de-tinh-gioi-han-day-so/
---

*Nguyễn Tài Chung (Trường THPT Chuyên Hùng Vương - Gia Lai)*

## Lời dẫn

Đây là phần tiếp theo và cũng là kết thúc của bài viết đã được đăng trên số 9 của tạp chí.

## 2.4. Lôgarit hóa để biến tích thành tổng

Sử dụng công thức $$\log_a(xy) = \log_a x + \log_a y$$, ta có thể biến tích thành tổng. Chú ý rằng để $$\log_a x$$ có nghĩa thì $$0 < a \neq 1$$ và $$x > 0$$. Khi lôgarit hóa ta thường chọn cơ số $$e$$ để việc tính toán đơn giản hơn.

**Bài toán 12.** Tính

$$\lim_{n\to+\infty} \frac{\sqrt[n]{(n^2 + 1)(n^2 + 4)\cdots(n^2 + (2n)^2)}}{n^4}.$$

*Lời giải.* Đặt $$a_n = \frac{\sqrt[n]{(n^2 + 1)(n^2 + 4)\cdots(n^2 + (2n)^2)}}{n^4}, \forall n = 1, 2, \dots$$ Khi đó

$$a_n = \left[(n^2 + 1)(n^2 + 4)\cdots(n^2 + (2n)^2)\right]^{\frac{1}{n}} n^{-4}$$

$$= \left[n^{4n}\left(1 + \left(\frac{1}{n}\right)^2\right)\left(1 + \left(\frac{2}{n}\right)^2\right)\cdots\left(1 + \left(\frac{2n}{n}\right)^2\right)\right]^{\frac{1}{n}} n^{-4}$$

$$= \left[\left(1 + \left(\frac{1}{n}\right)^2\right)\left(1 + \left(\frac{2}{n}\right)^2\right)\cdots\left(1 + \left(\frac{2n}{n}\right)^2\right)\right]^{\frac{1}{n}},$$

$$\ln a_n = \ln\left[\left(1 + \left(\frac{1}{n}\right)^2\right)\left(1 + \left(\frac{2}{n}\right)^2\right)\cdots\left(1 + \left(\frac{2n}{n}\right)^2\right)\right]^{\frac{1}{n}}$$

$$= \frac{1}{n}\left[\ln\left(1 + \left(\frac{1}{n}\right)^2\right) + \ln\left(1 + \left(\frac{2}{n}\right)^2\right) + \dots + \ln\left(1 + \left(\frac{2n}{n}\right)^2\right)\right].$$

Như vậy $$\ln a_n$$ là tổng tích phân của hàm số $$f(x) = \ln(1 + x^2)$$ trên đoạn $$[0, 2]$$ ứng với phép chia đều đoạn $$[0, 2]$$ thành $$2n$$ đoạn, điểm trung gian $$\alpha_i$$ là mút bên phải của đoạn $$\left[\frac{i - 1}{n}, \frac{i}{n}\right]$$. Do đó

$$\lim_{n\to+\infty} (\ln a_n) = \int_{0}^{2} \ln(1 + x^2)\,dx.$$

Đặt $$\begin{cases} u = \ln(1 + x^2) \\ dv = dx \end{cases} \Rightarrow \begin{cases} du = \frac{2x}{1 + x^2}\,dx \\ v = x. \end{cases}$$ Khi đó

$$\int_{0}^{2} \ln(1 + x^2)\,dx = \left. x\ln(1 + x^2) \right|_{0}^{2} - 2\int_{0}^{2} \frac{x^2\,dx}{1 + x^2} = 2\ln 5 - 2\int_{0}^{2} \left(1 - \frac{1}{1 + x^2}\right)dx$$

$$= 2\ln 5 - 2\int_{0}^{2} dx + 2\int_{0}^{2} \frac{dx}{1 + x^2} = 2\ln 5 - 4 + 2\arctan 2.$$

Do hàm số $$e^x$$ liên tục nên

$$\lim_{n\to+\infty} a_n = \lim_{n\to+\infty} e^{\ln a_n} = e^{\lim_{n\to+\infty}(\ln a_n)} = e^{2\ln 5 - 4 + 2\arctan 2} \simeq 4{,}192.$$

Từ đó thu được kết quả của bài toán.

---

**Bài toán 13.** Tính $$\lim_{n\to+\infty} P_n$$, với

$$P_n = \left[\left(2 + \frac{3}{5n}\right)\left(2 + \frac{18}{5n}\right)\cdots\left(2 + \frac{15n - 12}{5n}\right)\right]^{\frac{3}{n}}, \quad \forall n = 1, 2, \dots$$

*Lời giải.* Ta có $$P_n > 0$$ và

$$\ln P_n = \frac{3}{n}\left[\ln\left(2 + \frac{3}{5n}\right) + \ln\left(2 + \frac{18}{5n}\right) + \dots + \ln\left(2 + \frac{15n - 12}{5n}\right)\right] = \frac{3}{n}\sum_{i=1}^{n} \ln\left(2 + \frac{15i - 12}{5n}\right).$$

Xét hàm số $$f(x) = \ln(2 + x)$$ trên đoạn $$[0, 3]$$. Rõ ràng $$f(x)$$ liên tục trên $$[0, 3]$$ nên nó khả tích trên đoạn đó.

Xét phép phân hoạch đều đoạn $$[0, 3]$$ bởi các điểm chia

$$x_0 = 0, \; x_1 = \frac{3\cdot 1}{n}, \; x_2 = \frac{3\cdot 2}{n}, \dots, x_{n-1} = \frac{3(n - 1)}{n}, \; x_n = \frac{3\cdot n}{n} = 3.$$

Khi đó $$\Delta_i = x_i - x_{i-1} = \frac{3}{n}, \forall i = 1, 2, \dots, n$$. Xét $$\alpha_i = \frac{4}{5}x_{i-1} + \frac{1}{5}x_i \in [x_{i-1}, x_i]$$. Ta có

$$\alpha_i = \frac{4}{5}\cdot\frac{3(i - 1)}{n} + \frac{1}{5}\cdot\frac{3i}{n} = \frac{15i - 12}{5n}, \quad f(\alpha_i) = \ln\left(2 + \frac{15i - 12}{5n}\right).$$

Suy ra

$$\ln P_n = \frac{3}{n}\sum_{i=1}^{n} \ln\left(2 + \frac{15i - 12}{5n}\right) = \sum_{i=1}^{n} f(\alpha_i)\Delta_i.$$

Đây chính là tổng tích phân của hàm số $$f(x)$$ trên đoạn $$[0, 3]$$. Theo định nghĩa tích phân ta có

$$\lim_{n\to+\infty} (\ln P_n) = \int_{0}^{3} f(x)\,dx = \int_{0}^{3} \ln(2 + x)\,dx.$$

Đặt $$\begin{cases} u = \ln(2 + x) \\ dv = dx \end{cases} \Rightarrow \begin{cases} du = \frac{dx}{2 + x} \\ v = x. \end{cases}$$ Khi đó

$$\int_{0}^{3} \ln(2 + x)\,dx = \left.[x\ln(2 + x)]\right|_{0}^{3} - \int_{0}^{3} \frac{x\,dx}{2 + x} = 3\ln 5 - \int_{0}^{3}\left(1 - \frac{2}{2 + x}\right)dx$$

$$= 3\ln 5 - \left.[x - 2\ln(2 + x)]\right|_{0}^{3} = 3\ln 5 - \left[(3 - 2\ln 5) + 2\ln 2\right] = 5\ln 5 - 2\ln 2 - 3.$$

Suy ra $$\lim_{n\to+\infty} P_n = \lim_{n\to+\infty} e^{\ln P_n} = e^{\lim_{n\to+\infty}(\ln P_n)} = e^{5\ln 5 - 2\ln 2 - 3}$$.

---

**Bài toán 14.** Tính các giới hạn dưới đây:
- a) $$\lim_{n\to+\infty} \prod_{k=1}^{n} (kn)^{\frac{1}{(n + k)\ln n}}$$
- b) $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{kn}$$

*Hướng dẫn.* a) Đặt $$u_n = \prod_{k=1}^{n} (kn)^{\frac{1}{(n + k)\ln n}}$$, khi đó $$u_n > 0$$. Ta có

$$\ln u_n = \sum_{k=1}^{n} \ln(kn)^{\frac{1}{(n + k)\ln n}} = \sum_{k=1}^{n} \frac{\ln(kn)}{(k + n)\ln n} = \sum_{k=1}^{n} \frac{\ln\left(\frac{k}{n}\cdot n^2\right)}{(k + n)\ln n}$$

$$= \sum_{k=1}^{n} \frac{\ln\frac{k}{n}}{(k + n)\ln n} + \sum_{k=1}^{n} \frac{2\ln n}{(k + n)\ln n} = \alpha_n + \beta_n,$$

trong đó $$\alpha_n = \sum_{k=1}^{n} \frac{\ln\frac{k}{n}}{(k + n)\ln n}$$, $$\beta_n = \sum_{k=1}^{n} \frac{2}{k + n}$$. Ta có

$$\lim_{n\to+\infty} \beta_n = \lim_{n\to+\infty} \sum_{k=1}^{n} \frac{2}{k + n} = \lim_{n\to+\infty}\left(\frac{2}{n}\sum_{k=1}^{n} \frac{1}{\frac{k}{n} + 1}\right) = 2\int_{0}^{1} \frac{dx}{x + 1} = 2\ln 2.$$

*(Phần $$\lim_{n\to+\infty} \alpha_n = 0$$ và ý b) bằng $$0$$ xin dành cho bạn đọc hoàn thiện.)*

## 2.5. Sử dụng tổng tích phân kết hợp với nguyên lí kẹp

Nhiều khi giới hạn cần tính không phải là tổng tích phân của bất kì hàm số nào. Lúc đó ta cần sử dụng các bất đẳng thức để đánh giá tổng đã cho theo tổng tích phân của một hàm số nào đó, sau đó sử dụng nguyên lí kẹp để suy ra kết quả.

**Định lý 1 (Nguyên lí kẹp).** Nếu ba dãy số $$(x_n)$$, $$(y_n)$$, $$(z_n)$$ thỏa mãn điều kiện

$$y_n \leqslant x_n \leqslant z_n, \quad \forall n \geqslant n_0,$$

và $$\lim_{n\to+\infty} y_n = \lim_{n\to+\infty} z_n = L$$ thì $$\lim_{n\to+\infty} x_n = L$$.

---

**Bài toán 15.** Giả sử $$k$$ là số nguyên dương, $$\alpha$$ là số thực bất kì. Hãy tìm giới hạn của dãy số $$(a_n)$$, với

$$a_n = \frac{[1^k\cdot\alpha] + [2^k\cdot\alpha] + \dots + [n^k\cdot\alpha]}{n^{k+1}}, \quad \forall n = 1, 2, \dots$$

*Hướng dẫn.* Với mọi số thực $$x$$, ta có $$x - 1 < [x] \leqslant x$$, nên

$$\frac{\alpha(1^k + 2^k + \dots + n^k)}{n^{k+1}} - \frac{1}{n^k} < a_n \leqslant \frac{\alpha(1^k + 2^k + \dots + n^k)}{n^{k+1}}, \quad \forall n = 1, 2, \dots \quad (1)$$

Tương tự như bài toán 2.5 ở phần trước, ta có

$$\lim_{n\to+\infty} \frac{1^k + 2^k + \dots + n^k}{n^{k+1}} = \int_{0}^{1} x^k\,dx = \left.\frac{x^{k+1}}{k + 1}\right|_{0}^{1} = \frac{1}{k + 1}.$$

Vậy từ $$(1)$$, sử dụng nguyên lí kẹp, suy ra $$\lim_{n\to+\infty} a_n = \frac{\alpha}{k + 1}$$.

---

**Bài toán 16.** Tính $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{n + k^2}{n^3 + k^3}$$.

*Lời giải.* Đặt

$$u_n = \sum_{k=1}^{n} \frac{n + k^2}{n^3 + k^3} = \frac{1}{n}\sum_{k=1}^{n} \frac{n + k^2}{n^2 + \frac{k^3}{n}} = \frac{1}{n}\sum_{k=1}^{n} \frac{\frac{1}{n} + \left(\frac{k}{n}\right)^2}{1 + \left(\frac{k}{n}\right)^3}.$$

Xét $$v_n = \frac{1}{n}\sum_{k=1}^{n} \frac{\left(\frac{k}{n}\right)^2}{1 + \left(\frac{k}{n}\right)^3} = \frac{1}{n}\sum_{k=1}^{n} f\left(\frac{k}{n}\right)$$, với $$f$$ là hàm số $$f(x) = \frac{x^2}{1 + x^3}$$. Khi đó

$$\lim_{n\to+\infty} v_n = \int_{0}^{1} f(x)\,dx = \int_{0}^{1} \frac{x^2\,dx}{1 + x^3} = \frac{1}{3}\int_{0}^{1} \frac{d(1 + x^3)}{1 + x^3} = \left.\frac{1}{3}\ln(1 + x^3)\right|_{0}^{1} = \frac{1}{3}\ln 2.$$

Ta có

$$\lvert u_n - v_n \rvert = \frac{1}{n}\sum_{k=1}^{n} \frac{\frac{1}{n}}{1 + \left(\frac{k}{n}\right)^3} \leqslant \frac{1}{n}, \quad \forall n = 1, 2, \dots,$$

từ đây sử dụng nguyên lí kẹp ta được $$\lim_{n\to+\infty} \lvert u_n - v_n \rvert = 0$$. Như vậy

$$\left\lvert u_n - \frac{1}{3}\ln 2 \right\rvert \leqslant \lvert u_n - v_n \rvert + \left\lvert v_n - \frac{1}{3}\ln 2 \right\rvert, \quad \forall n = 1, 2, \dots$$

Từ đây sử dụng nguyên lí kẹp ta được $$\lim_{n\to+\infty} u_n = \frac{1}{3}\ln 2$$.

---

**Bài toán 17.** Tính

$$\lim_{n\to+\infty} \left(\sin\frac{n}{n^2 + 1^2} + \sin\frac{n}{n^2 + 2^2} + \dots + \sin\frac{n}{n^2 + n^2}\right).$$

*Lời giải.* Ta đã chứng minh được

$$x - \frac{x^3}{6} \leqslant \sin x \leqslant x, \quad \forall x \geqslant 0.$$

Do đó

$$\frac{n}{n^2 + k^2} - \frac{n^3}{6(n^2 + k^2)^3} \leqslant \sin\frac{n}{n^2 + k^2} \leqslant \frac{n}{n^2 + k^2},$$

suy ra

$$\sum_{k=1}^{n} \frac{n}{n^2 + k^2} - \sum_{k=1}^{n} \frac{n^3}{6(n^2 + k^2)^3} \leqslant \sum_{k=1}^{n} \sin\frac{n}{n^2 + k^2} \leqslant \sum_{k=1}^{n} \frac{n}{n^2 + k^2}. \quad (2)$$

Ta có

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{n}{n^2 + k^2} = \lim_{n\to+\infty} \left(\frac{1}{n}\sum_{k=1}^{n} \frac{1}{1 + \left(\frac{k}{n}\right)^2}\right) = \int_{0}^{1} \frac{dx}{1 + x^2} = \frac{\pi}{4}.$$

Mặt khác

$$0 \leqslant \sum_{k=1}^{n} \frac{n^3}{6(n^2 + k^2)^3} \leqslant \frac{n\cdot n^3}{6\cdot n^6} = \frac{1}{6n^2}, \quad \forall n = 1, 2, \dots$$

Từ đây sử dụng nguyên lí kẹp ta được

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{n^3}{6(n^2 + k^2)^3} = 0.$$

Như vậy từ $$(2)$$ sử dụng nguyên lí kẹp ta được $$\lim_{n\to+\infty} \sum_{k=1}^{n} \sin\frac{n}{n^2 + k^2} = \frac{\pi}{4}$$.

---

**Bài toán 18.** Tính $$\lim_{n\to+\infty} \sum_{k=n+1}^{2n} \sin\frac{\pi}{k}$$.

*Lời giải.* Với $$n = 1, 2, \dots$$, đặt $$u_n = \sum_{k=n+1}^{2n} \sin\frac{\pi}{k}$$, $$v_n = \sum_{k=n+1}^{2n} \frac{\pi}{k}$$.

- Ta sẽ tính $$\lim_{n\to+\infty} v_n$$. Ta có

$$v_n = \sum_{k=n+1}^{2n} \frac{\pi}{k} = \sum_{i=1}^{n} \frac{\pi}{i + n} \quad (\text{thay } k \text{ bởi } i + n)$$

$$= \frac{1}{n}\sum_{i=1}^{n} \frac{\pi}{\frac{i}{n} + 1} = \frac{1}{n}\sum_{i=1}^{n} f\left(\frac{i}{n}\right),$$

với $$f$$ là hàm số $$f(x) = \frac{\pi}{x + 1}$$. Chia đoạn $$[0, 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}$$, với $$i = 0, 1, \dots, n$$, tức là chia đoạn $$[0, 1]$$ thành $$n$$ đoạn đều nhau

$$x_0 = \frac{0}{n} = 0 < x_1 = \frac{1}{n} < x_2 = \frac{2}{n} < \dots < x_{n-1} = \frac{n - 1}{n} < x_n = \frac{n}{n} = 1.$$

Chọn $$\alpha_i = \frac{i}{n} \in [x_{i-1}, x_i], \forall i = 1, 2, \dots, n$$. Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0, 1]$$ ứng với phép phân hoạch nói trên là $$\frac{1}{n}\sum_{i=1}^{n} f\left(\frac{i}{n}\right)$$. Như vậy

$$\lim_{n\to+\infty} v_n = \lim_{n\to+\infty}\left[\frac{1}{n}\sum_{i=1}^{n} f\left(\frac{i}{n}\right)\right] = \int_{0}^{1} f(x)\,dx = \pi\int_{0}^{1} \frac{dx}{x + 1} = \left.\pi\ln(x + 1)\right|_{0}^{1} = \pi\ln 2.$$

- Ta sẽ chứng minh $$\lim_{n\to+\infty} \lvert u_n - v_n \rvert = 0$$. Ta chứng minh được

$$x - \frac{x^3}{6} \leqslant \sin x \leqslant x, \quad \forall x \geqslant 0.$$

Vậy $$-\frac{x^3}{6} \leqslant \sin x - x \leqslant 0, \forall x \geqslant 0$$. Suy ra $$\lvert \sin x - x \rvert \leqslant \frac{x^3}{6}, \forall x \geqslant 0$$. Như thế

$$\lvert u_n - v_n \rvert = \left\lvert \sum_{i=1}^{n} \left(\sin\frac{\pi}{i + n} - \frac{\pi}{i + n}\right) \right\rvert \leqslant \sum_{i=1}^{n} \left\lvert \sin\frac{\pi}{i + n} - \frac{\pi}{i + n} \right\rvert$$

$$\leqslant \frac{1}{6}\sum_{i=1}^{n} \left(\frac{\pi}{i + n}\right)^3 \leqslant \frac{1}{6}\sum_{i=1}^{n} \left(\frac{\pi}{n}\right)^3 = \frac{n\cdot\pi^3}{6n^3} = \frac{\pi^3}{6n^2}, \quad n = 1, 2, \dots$$

Từ đây sử dụng nguyên lí kẹp ta được $$\lim_{n\to+\infty} \lvert u_n - v_n \rvert = 0$$.

- Ta có $$\lvert u_n - \pi\ln 2 \rvert \leqslant \lvert u_n - v_n \rvert + \lvert v_n - \pi\ln 2 \rvert, \forall n = 1, 2, \dots$$ Từ đây sử dụng nguyên lí kẹp ta được $$\lim_{n\to+\infty} u_n = \pi\ln 2$$.

Vậy $$\pi\ln 2$$ là kết quả cần tìm.

---

**Bài toán 19.** Tính $$\lim_{n\to+\infty} \left(e^{\frac{1}{n+1}} + e^{\frac{1}{n+2}} + \dots + e^{\frac{1}{n+n}} - n\right)$$.

*Lời giải.* Trước hết, ta chứng minh

$$0 \leqslant e^x - 1 - x \leqslant \frac{x^2}{2}e^x, \quad \forall x > 0. \quad (3)$$

- Xét hàm số liên tục $$h(x) = e^x - (1 + x), \forall x \in \mathbb{R}$$. Ta có $$h'(x) = e^x - 1, \forall x \in \mathbb{R}$$, và $$h'(x) = 0 \Leftrightarrow e^x = 1 \Leftrightarrow x = 0$$.

Lập bảng biến thiên:

| $$x$$ | $$-\infty$$ | $$0$$ | $$+\infty$$ |
| :--- | :---: | :---: | :---: |
| $$h'(x)$$ | $$-$$ | $$0$$ | $$+$$ |
| $$h(x)$$ | $$\searrow$$ | $$0$$ | $$\nearrow$$ |

ta suy ra $$h(x) \geqslant 0, \forall x \in \mathbb{R}$$ hay $$e^x \geqslant 1 + x, \forall x \in \mathbb{R}$$.

- Tiếp theo, ta chứng minh

$$e^x - 1 - x \leqslant \frac{x^2}{2}e^x, \forall x > 0 \Leftrightarrow e^x - 1 - x - \frac{x^2}{2}e^x \leqslant 0, \quad \forall x > 0. \quad (4)$$

Xét hàm số liên tục $$f(x) = e^x - 1 - x - \frac{x^2}{2}e^x, \forall x > 0$$. Với $$x > 0$$, ta có

$$f'(x) = e^x - 1 - \left(xe^x + \frac{x^2}{2}e^x\right),$$

$$f''(x) = e^x - \left(e^x + xe^x + xe^x + \frac{x^2}{2}e^x\right) = -\left(2xe^x + \frac{x^2}{2}e^x\right) < 0.$$

Suy ra hàm số $$f'(x)$$ nghịch biến trên $$(0, +\infty)$$, vì thế nên

$$f'(x) < \lim_{x\to 0^+} f'(x) = 0, \quad \forall x \in (0, +\infty).$$

Như vậy hàm số $$f(x)$$ nghịch biến trên $$(0, +\infty)$$. Ta có $$\lim_{x\to 0^+} f(x) = 0$$. Từ bảng biến thiên:

| $$x$$ | $$0$$ | $$+\infty$$ |
| :--- | :---: | :---: |
| $$f'(x)$$ | $$0$$ | $$-$$ |
| $$f(x)$$ | $$0$$ | $$\searrow$$ |

ta thấy rằng $$f(x) < 0, \forall x \in (0, +\infty)$$. Như vậy $$(4)$$ đúng, ta có điều phải chứng minh.

Với $$n \in \mathbb{N}^*$$, đặt $$u_n = \left(\sum_{k=1}^{n} e^{\frac{1}{n+k}}\right) - n$$. Do $$(3)$$ nên

$$\left\lvert u_n - \sum_{k=1}^{n} \frac{1}{n + k} \right\rvert = \sum_{k=1}^{n} \left(e^{\frac{1}{n+k}} - 1 - \frac{1}{n + k}\right) \leqslant \sum_{k=1}^{n} \frac{e^{\frac{1}{n+k}}}{2(n + k)^2} \leqslant \frac{n e^{\frac{1}{n+1}}}{2(n + 1)^2}, \quad \forall n \in \mathbb{N}^*. \quad (5)$$

Ta có $$\lim_{n\to+\infty} \frac{n e^{\frac{1}{n+1}}}{2(n + 1)^2} = 0$$ và

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k} = \lim_{n\to+\infty} \frac{1}{n}\sum_{k=1}^{n} \frac{1}{1 + \frac{k}{n}} = \int_{0}^{1} \frac{dx}{1 + x} = \left.\ln(1 + x)\right|_{0}^{1} = \ln 2.$$

Như vậy từ $$(5)$$, sử dụng nguyên lí kẹp suy ra $$\lim_{n\to+\infty} u_n = \ln 2$$.

---

**Bài toán 20.** Cho trước $$\alpha > 0$$. Hãy tính

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha}.$$

*Lời giải.* Ta sẽ tính $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha}$$ theo các trường hợp có thể có của $$\alpha > 0$$.

- Nếu $$\alpha = 1$$. Sử dụng kết quả bài toán 25, ta có

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = \lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k} = \ln 2.$$

- Nếu $$0 < \alpha < 1$$. Do hàm số $$g(k) = k^\alpha$$ đồng biến trên $$(0, +\infty)$$ nên

$$\frac{1}{n + 1^\alpha} > \frac{1}{n + 2^\alpha} > \dots > \frac{1}{n + n^\alpha}$$

$$\Rightarrow \frac{n}{n + n^\alpha} < \frac{1}{n + 1^\alpha} + \frac{1}{n + 2^\alpha} + \dots + \frac{1}{n + n^\alpha} < \frac{n}{n + 1^\alpha}$$

$$\Rightarrow \frac{n}{n + n^\alpha} < \sum_{k=1}^{n} \frac{1}{n + k^\alpha} < \frac{n}{n + 1}, \quad \forall n = 1, 2, \dots \quad (6)$$

Do

$$\lim_{n\to+\infty} \frac{n}{n + n^\alpha} = 1 = \lim_{n\to+\infty} \frac{n}{n + 1},$$

nên từ $$(6)$$, sử dụng nguyên lí kẹp, ta được $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = 1$$.

- Nếu $$\alpha > 1$$. Khi đó $$n + k^\alpha \geqslant 2\sqrt{n\cdot k^\alpha} = 2\sqrt{n}\cdot k^{\frac{\alpha}{2}}$$, cho nên

$$0 < \sum_{k=1}^{n} \frac{1}{n + k^\alpha} \leqslant \frac{1}{2\sqrt{n}}\left(\frac{1}{1^{\frac{\alpha}{2}}} + \frac{1}{2^{\frac{\alpha}{2}}} + \dots + \frac{1}{n^{\frac{\alpha}{2}}}\right). \quad (7)$$

Mà dãy số $$\left(\sqrt{n}\right)_n$$ tăng nghiêm ngặt đến dương vô cực nên sử dụng định lí Stolz, ta có

$$\lim_{n\to+\infty} \frac{\frac{1}{1^{\frac{\alpha}{2}}} + \frac{1}{2^{\frac{\alpha}{2}}} + \dots + \frac{1}{n^{\frac{\alpha}{2}}}}{\sqrt{n}} = \lim_{n\to+\infty} \frac{\frac{1}{(n + 1)^{\frac{\alpha}{2}}}}{\sqrt{n + 1} - \sqrt{n}} = \lim_{n\to+\infty} \frac{\sqrt{n + 1} + \sqrt{n}}{(n + 1)^{\frac{\alpha}{2}}} = \lim_{n\to+\infty} \frac{\sqrt{1 + \frac{1}{n}} + 1}{n^{\frac{\alpha - 1}{2}}\left(1 + \frac{1}{n}\right)^{\frac{\alpha}{2}}} = 0.$$

Như vậy, từ $$(7)$$, sử dụng nguyên lí kẹp, ta được $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = 0$$.

Từ đó dẫn đến kết luận:
- Nếu $$0 < \alpha < 1$$ thì $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = 1$$.
- Nếu $$\alpha = 1$$ thì $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = \ln 2$$.
- Nếu $$\alpha > 1$$ thì $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k^\alpha} = 0$$.

**Nhận xét.** Định lí Stolz được phát biểu như sau:

**Định lý 2 (Định lý Stolz).** Cho $$(x_n)$$ và $$(y_n)$$ là hai dãy thỏa mãn
- a) Dãy $$(y_n)$$ tăng thực sự tới $$+\infty$$.
- b) $$\lim_{n\to+\infty} \frac{x_{n+1} - x_n}{y_{n+1} - y_n} = c \in \mathbb{R}$$.

Khi đó $$\lim_{n\to+\infty} \frac{x_n}{y_n} = c$$.

## 2.6. Các bài toán ôn luyện tổng hợp

**Bài toán 21 (Học viện kỹ thuật mật mã - 1999).** Tìm $$\lim_{n\to+\infty} S_n$$ biết

$$S_n = \frac{n}{n^2 + 1^2} + \frac{n}{n^2 + 2^2} + \dots + \frac{n}{n^2 + n^2}.$$

*Hướng dẫn.* $$\lim_{n\to+\infty} S_n = \int_{0}^{1} f(x)\,dx = \int_{0}^{1} \frac{dx}{1 + x^2} = \frac{\pi}{4}$$.

---

**Bài toán 22.** Cho $$S_n = \frac{1}{\sqrt{n^3}}\left(1 + \sqrt{2} + \dots + \sqrt{n}\right)$$. Tìm $$\lim_{n\to+\infty} S_n$$.

*Hướng dẫn.* $$\lim_{n\to+\infty} S_n = \int_{0}^{1} f(x)\,dx = \int_{0}^{1} \sqrt{x}\,dx = \frac{2}{3}$$.

---

**Bài toán 23.** Tính các giới hạn sau:
- a) $$\lim_{n\to+\infty} \left(\frac{1}{\sqrt{4n^2 - 1^2}} + \frac{1}{\sqrt{4n^2 - 2^2}} + \dots + \frac{1}{\sqrt{4n^2 - n^2}}\right)$$.
- b) $$\lim_{n\to+\infty} \frac{1}{n}\left[1 + \cos\frac{\pi}{n} + \cos\frac{2\pi}{n} + \dots + \cos\frac{(n - 1)\pi}{n}\right]$$.
- c) $$\lim_{n\to+\infty} \left(\frac{1^2}{2^3 + n^3} + \frac{2^2}{4^3 + n^3} + \dots + \frac{n^2}{(2n)^3 + n^3}\right)$$.
- d) $$\lim_{n\to+\infty} \left[\left(\frac{1 + n}{n}\right)\left(\frac{2 + n}{n}\right)\left(\frac{3 + n}{n}\right)\cdots\left(\frac{2n}{n}\right)\right]^{\frac{1}{n}}$$.
- e) $$\lim_{n\to+\infty} \left[\sin\frac{\pi}{n}\sin\frac{2\pi}{n}\cdots\sin\frac{(n - 1)\pi}{n}\right]^{\frac{1}{n}}$$.
- f) $$\lim_{n\to+\infty} \left[\left(1 + \frac{1}{n^2}\right)^1\left(1 + \frac{4}{n^2}\right)^2\cdots\left(1 + \frac{(n - 1)^2}{n^2}\right)^{n-1}\cdot 2^n\right]^{\frac{1}{n^2}}$$.
- g) $$\lim_{n\to+\infty} \frac{\pi^2}{n^2}\left[\frac{\sin\frac{\pi}{n}}{1 + \cos^2\frac{\pi}{n}} + \frac{2\sin\frac{2\pi}{n}}{1 + \cos^2\frac{2\pi}{n}} + \dots + \frac{n\sin\frac{n\pi}{n}}{1 + \cos^2\frac{n\pi}{n}}\right]$$.

*Đáp số.* a) $$\frac{\pi}{6}$$, b) $$0$$, c) $$\frac{1}{12}\ln 3$$, d) $$\frac{4}{e}$$ (hay $$e^{2\ln 2 - 1}$$), e) $$\frac{1}{2}$$, f) $$\frac{2}{\sqrt{e}}$$, g) $$\frac{\pi^2}{4}$$.

---

**Bài toán 24.** Tính $$\lim_{n\to+\infty} n\left(\frac{1^k + 2^k + \dots + n^k}{n^{k+1}} - \frac{1}{k + 1}\right)$$, $$k \in \mathbb{N}^*$$.

*Lời giải 1.* Dễ thấy hàm số $$f(x) = x^k$$ có đạo hàm khả tích và bị chặn trên $$[0, 1]$$. Khi đó

$$S_n = \frac{1 - 0}{n}\sum_{i=1}^{n} f\left(0 + i\frac{1 - 0}{n}\right) = \frac{1}{n}\sum_{i=1}^{n} f\left(\frac{i}{n}\right),$$

$$\int_{0}^{1} f(x)\,dx = \int_{0}^{1} x^k\,dx = \left.\frac{x^{k+1}}{k + 1}\right|_{0}^{1} = \frac{1}{k + 1}.$$

Áp dụng kết quả về tốc độ hội tụ của tổng tích phân (đã trình bày ở phần trước), ta có

$$\lim_{n\to+\infty} n\left(\frac{1^k + 2^k + \dots + n^k}{n^{k+1}} - \frac{1}{k + 1}\right) = \lim_{n\to+\infty} n\left(S_n - \int_{0}^{1} f(x)\,dx\right) = \frac{1}{2}\left[f(1) - f(0)\right] = \frac{1}{2}.$$

Từ đó thu được kết quả của bài toán.

*Lời giải 2.* Ta có

$$\frac{1}{n^k}\left(1^k + 2^k + \dots + n^k\right) - \frac{n}{k + 1} = \frac{(k + 1)(1^k + 2^k + \dots + n^k) - n^{k+1}}{(k + 1)n^k}.$$

Xét hai dãy số $$(x_n)$$, $$(y_n)$$ như sau:

$$x_n = (k + 1)(1^k + 2^k + \dots + n^k) - n^{k+1}, \quad y_n = (k + 1)n^k.$$

Khi đó dãy $$(y_n)$$ tăng thực sự và $$\lim_{n\to+\infty} y_n = +\infty$$. Ta có

$$\lim_{n\to+\infty} \left(1 + \frac{1}{n}\right)^k = \lim_{n\to+\infty}\left[C_k^0 + C_k^1\cdot\frac{1}{n} + C_k^2\cdot\frac{1}{n^2} + \dots + C_k^k\cdot\frac{1}{n^k}\right] = \lim_{n\to+\infty}\left(1 + \frac{k}{n}\right)$$

và

$$\lim_{n\to+\infty}\left[\left(1 + \frac{1}{n}\right)^{k+1} - 1\right] = \lim_{n\to+\infty}\left[C_{k+1}^1\cdot\frac{1}{n} + C_{k+1}^2\cdot\frac{1}{n^2} + \dots + C_{k+1}^{k+1}\cdot\frac{1}{n^{k+1}}\right] = \lim_{n\to+\infty}\left[\frac{k + 1}{n} + \frac{k(k + 1)}{2n^2}\right].$$

Vì vậy

$$\lim_{n\to+\infty} \frac{x_{n+1} - x_n}{y_{n+1} - y_n} = \lim_{n\to+\infty} \frac{(k + 1)(n + 1)^k - (n + 1)^{k+1} + n^{k+1}}{(k + 1)\left[(n + 1)^k - n^k\right]}$$

$$= \lim_{n\to+\infty} \frac{(k + 1)n^k\left(1 + \frac{1}{n}\right)^k - n^{k+1}\left[\left(1 + \frac{1}{n}\right)^{k+1} - 1\right]}{(k + 1)n^k\left[\left(1 + \frac{1}{n}\right)^k - 1\right]}$$

$$= \lim_{n\to+\infty} \frac{(k + 1)n^k\left(1 + \frac{k}{n}\right) - n^{k+1}\left[\frac{k + 1}{n} + \frac{k(k + 1)}{2n^2}\right]}{(k + 1)n^k\cdot\frac{k}{n}} = \lim_{n\to+\infty} \frac{(k + 1)n\left(1 + \frac{k}{n}\right) - n^2\left[\frac{k + 1}{n} + \frac{k(k + 1)}{2n^2}\right]}{(k + 1)k}$$

$$= \lim_{n\to+\infty} \frac{(k + 1)k - \frac{(k + 1)k}{2}}{(k + 1)k} = \lim_{n\to+\infty} \frac{1}{2} = \frac{1}{2}.$$

Từ đó cũng thu được kết quả như trên.

**Nhận xét.** Ngoài ra ta có thể làm sơ cấp hơn như sau:

$$(k + 1)(n + 1)^k = (k + 1)\left[C_k^0 n^k + C_k^1 n^{k-1} + C_k^2 n^{k-2} + \dots + C_k^k\cdot 1\right] = (k + 1)\left[n^k + \frac{k}{1}n^{k-1} + \frac{k(k - 1)}{2}n^{k-2} + \dots + 1\right]$$

và

$$(n + 1)^{k+1} - n^{k+1} = C_{k+1}^1 n^k + C_{k+1}^2 n^{k-1} + \dots + C_{k+1}^{k+1}\cdot 1 = \frac{k + 1}{1}n^k + \frac{(k + 1)k}{2}n^{k-1} + \dots + 1.$$

Suy ra

$$(k + 1)(n + 1)^k - \left[(n + 1)^{k+1} - n^{k+1}\right] = \frac{(k + 1)k}{2}n^{k-1} + \dots \quad (8)$$

Mặt khác

$$(k + 1)\left[(n + 1)^k - n^k\right] = (k + 1)\left[k\cdot n^{k-1} + \frac{k(k - 1)}{2}n^{k-2} + \dots + 1\right]. \quad (9)$$

Từ $$(8)$$ và $$(9)$$ suy ra

$$\lim_{n\to+\infty} \frac{x_{n+1} - x_n}{y_{n+1} - y_n} = \lim_{n\to+\infty} \frac{\frac{(k + 1)k}{2}n^{k-1} + \dots}{(k + 1)\left[k\cdot n^{k-1} + \frac{k(k - 1)}{2}n^{k-2} + \dots + 1\right]} = \frac{1}{2}.$$

---

**Bài toán 25.** Tính các giới hạn sau:
- a) $$\lim_{n\to+\infty} \left(\frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n}\right)$$.
- b) $$\lim_{n\to+\infty} \left(\frac{2}{2n + 1} + \frac{2}{2n + 3} + \dots + \frac{2}{4n - 1}\right)$$.
- c) $$\lim_{n\to+\infty} n\left(\ln 2 - \frac{1}{n + 1} - \frac{1}{n + 2} - \dots - \frac{1}{2n}\right)$$.
- d) $$\lim_{n\to+\infty} n^2\left(\ln 2 - \frac{2}{2n + 1} - \frac{2}{2n + 3} - \dots - \frac{2}{4n - 1}\right)$$.

*Lời giải.*
- a) Ta có $$\sum_{k=1}^{n} \frac{1}{n + k} = \frac{1}{n}\sum_{k=1}^{n} \frac{1}{1 + \frac{k}{n}} = \frac{1}{n}\sum_{k=1}^{n} f\left(\frac{k}{n}\right)$$, với $$f$$ là hàm số $$f(x) = \frac{1}{1 + x}$$. Chia đoạn $$[0, 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}, i = 0, 1, \dots, n$$, tức là chia đoạn $$[0, 1]$$ thành $$n$$ đoạn đều nhau, và chọn $$\alpha_i = \frac{i}{n} \in [x_{i-1}, x_i], \forall i = 1, 2, \dots, n$$. Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0, 1]$$ ứng với phép phân hoạch nói trên là $$\frac{1}{n}\sum_{k=1}^{n} f\left(\frac{k}{n}\right)$$. Như vậy

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k} = \int_{0}^{1} \frac{dx}{1 + x} = \left.(\ln(1 + x))\right|_{0}^{1} = \ln 2.$$

- b) Với $$n = 1, 2, \dots$$, ta có

$$\sum_{i=1}^{n} \frac{2}{2n + 2i - 1} = \frac{1}{n}\sum_{i=1}^{n} \frac{1}{1 + \frac{2i - 1}{2n}} = \frac{1}{n}\sum_{i=1}^{n} f\left(\frac{2i - 1}{2n}\right).$$

Do $$\frac{2i - 1}{2n} = \frac{1}{2}\left(\frac{i - 1}{n} + \frac{i}{n}\right)$$ là trung điểm của đoạn $$\left[\frac{i - 1}{n}, \frac{i}{n}\right]$$ với $$i = 1, 2, \dots, n$$ cho nên $$\frac{1}{n}\sum_{i=1}^{n} f\left(\frac{2i - 1}{2n}\right)$$ là tổng tích phân của hàm số $$f(x)$$ trên đoạn $$[0, 1]$$ ứng với phép phân hoạch đều đoạn $$[0, 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}$$ ($$i = 0, 1, \dots, n$$) và chọn $$\alpha_i = \frac{2i - 1}{2n}$$ là trung điểm của đoạn $$[x_{i-1}, x_i], \forall i = 1, 2, \dots, n$$. Như vậy

$$\lim_{n\to+\infty} \sum_{i=1}^{n} \frac{2}{2n + 2i - 1} = \lim_{n\to+\infty}\left(\frac{1}{n}\sum_{i=1}^{n} f\left(\frac{2i - 1}{2n}\right)\right) = \int_{0}^{1} f(x)\,dx = \ln 2.$$

- c) Ta có

$$\lim_{n\to+\infty} n\left(\ln 2 - \sum_{i=1}^{n} \frac{1}{n + i}\right) = \lim_{n\to+\infty} n\left(\int_{0}^{1} f(x)\,dx - \frac{1}{n}\sum_{i=1}^{n} \frac{1}{1 + \frac{i}{n}}\right) = -\frac{f(1) - f(0)}{2} = \frac{1}{2}\left(1 - \frac{1}{2}\right) = \frac{1}{4}.$$

- d) Ta có

$$\lim_{n\to+\infty} n^2\left(\ln 2 - \sum_{i=1}^{n} \frac{2}{2n + 2i - 1}\right) = \lim_{n\to+\infty} n^2\left(\int_{0}^{1} f(x)\,dx - \frac{1}{n}\sum_{i=1}^{n} f\left(\frac{2i - 1}{2n}\right)\right) = \frac{f'(1) - f'(0)}{24} = \frac{1}{24}\left(-\frac{1}{4} + 1\right) = \frac{3}{24\cdot 4} = \frac{1}{32}.$$

**Nhận xét.** Một lời giải khác cho ý a) của bài toán: Ta có

$$\frac{1}{n + 1} < \ln\frac{n + 1}{n} < \frac{1}{n}, \quad \forall n = 1, 2, \dots$$

Do đó

$$\frac{1}{n} + \frac{1}{n + 1} + \dots + \frac{1}{2n} < \ln\frac{n}{n - 1} + \ln\frac{n + 1}{n} + \dots + \ln\frac{2n}{2n - 1} = \ln\frac{2n}{n - 1},$$

$$\frac{1}{n} + \frac{1}{n + 1} + \dots + \frac{1}{2n} > \ln\frac{n + 1}{n} + \ln\frac{n + 2}{n + 1} + \dots + \ln\frac{2n + 1}{2n} = \ln\frac{2n + 1}{n}.$$

Vậy

$$\ln\frac{2n + 1}{n} < x_n < \ln\frac{2n}{n - 1}, \quad \forall n = 2, 3, \dots \quad (10)$$

(với $$x_n = \frac{1}{n} + \frac{1}{n + 1} + \dots + \frac{1}{2n}$$). Vì hàm số $$f(x) = \ln x$$ liên tục trên khoảng $$(0, +\infty)$$ nên

$$\lim_{n\to+\infty} \left(\ln\frac{2n + 1}{n}\right) = \ln\left(\lim_{n\to+\infty} \frac{2n + 1}{n}\right) = \ln 2, \quad \lim_{n\to+\infty} \left(\ln\frac{2n}{n - 1}\right) = \ln 2.$$

Vậy từ $$(10)$$ sử dụng nguyên lí kẹp suy ra $$\lim_{n\to+\infty} x_n = \ln 2$$ (và bớt đi $$\frac{1}{n} \to 0$$ ta được giới hạn ở câu a)).

---

**Bài toán 26.** Cho hai số nguyên dương $$\alpha, \beta$$. Tính $$\lim_{n\to+\infty} \prod_{k=1}^{n} \left(1 + \frac{k^\alpha}{n^\beta}\right)$$.

*Lời giải.* (Xét trường hợp $$\alpha < \beta$$ trước; khi $$\alpha \geqslant \beta$$ ta xét chi tiết bên dưới.) Với $$\alpha < \beta$$, ta có $$\lim_{n\to+\infty} \frac{k^\alpha}{n^\beta} = 0$$ (đồng đều theo $$k \in \{1, \dots, n\}$$), mà $$\lim_{x\to 0} \frac{\ln(1 + x)}{x} = 1$$ nên

$$\lim_{n\to+\infty} \left(\min_{k=1,2,\dots,n} \frac{\ln\left(1 + \frac{k^\alpha}{n^\beta}\right)}{\frac{k^\alpha}{n^\beta}}\right) = 1, \quad \lim_{n\to+\infty} \left(\max_{k=1,2,\dots,n} \frac{\ln\left(1 + \frac{k^\alpha}{n^\beta}\right)}{\frac{k^\alpha}{n^\beta}}\right) = 1. \quad (11)$$

Với $$n = 1, 2, \dots$$, đặt $$x_n = \prod_{k=1}^{n} \left(1 + \frac{k^\alpha}{n^\beta}\right)$$. Khi đó

$$\ln x_n = \sum_{k=1}^{n} \ln\left(1 + \frac{k^\alpha}{n^\beta}\right) = \sum_{k=1}^{n} \frac{\ln\left(1 + \frac{k^\alpha}{n^\beta}\right)}{\frac{k^\alpha}{n^\beta}}\cdot\frac{k^\alpha}{n^\beta}.$$

Suy ra

$$\min_{k=1,2,\dots,n} \frac{\ln\left(1 + \frac{k^\alpha}{n^\beta}\right)}{\frac{k^\alpha}{n^\beta}} \sum_{k=1}^{n} \frac{k^\alpha}{n^\beta} \leqslant \ln x_n \leqslant \max_{k=1,2,\dots,n} \frac{\ln\left(1 + \frac{k^\alpha}{n^\beta}\right)}{\frac{k^\alpha}{n^\beta}} \sum_{k=1}^{n} \frac{k^\alpha}{n^\beta}. \quad (12)$$

- Nếu $$\alpha + 1 = \beta$$. Khi đó

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k^\alpha}{n^\beta} = \lim_{n\to+\infty} \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^\alpha = \int_{0}^{1} x^\alpha\,dx = \left.\frac{x^{\alpha+1}}{\alpha + 1}\right|_{0}^{1} = \frac{1}{\alpha + 1} > 0. \quad (13)$$

Từ $$(11)$$, $$(12)$$, $$(13)$$ sử dụng nguyên lí kẹp ta được

$$\lim_{n\to+\infty} (\ln x_n) = \frac{1}{\alpha + 1} \Rightarrow \lim_{n\to+\infty} x_n = \lim_{n\to+\infty} e^{\ln x_n} = e^{\lim_{n\to+\infty} (\ln x_n)} = e^{\frac{1}{\alpha + 1}}.$$

- Nếu $$\alpha + 1 < \beta$$. Khi đó

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k^\alpha}{n^\beta} = \lim_{n\to+\infty} \frac{1}{n^{\beta - (\alpha + 1)}}\cdot\frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^\alpha = 0\cdot \int_{0}^{1} x^\alpha\,dx = 0. \quad (14)$$

Từ $$(11)$$, $$(12)$$, $$(14)$$, sử dụng nguyên lí kẹp ta được

$$\lim_{n\to+\infty} (\ln x_n) = 0 \Rightarrow \lim_{n\to+\infty} x_n = e^0 = 1.$$

- Nếu $$\alpha + 1 > \beta$$. Khi đó

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k^\alpha}{n^\beta} = \lim_{n\to+\infty} n^{\alpha + 1 - \beta}\left(\frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^\alpha\right) = +\infty. \quad (15)$$

Từ $$(11)$$, $$(12)$$, $$(15)$$ (và khi $$\alpha \geqslant \beta$$ dễ thấy trực tiếp $$x_n > 1 + \frac{n^\alpha}{n^\beta} \dots$$ hoặc xét phần tử cuối cùng), ta được

$$\lim_{n\to+\infty} (\ln x_n) = +\infty \Rightarrow \lim_{n\to+\infty} x_n = +\infty.$$

Kết luận:

$$\lim_{n\to+\infty} \prod_{k=1}^{n} \left(1 + \frac{k^\alpha}{n^\beta}\right) = \begin{cases} e^{\frac{1}{\alpha+1}} & \text{khi } \alpha + 1 = \beta, \\ 1 & \text{khi } \alpha + 1 < \beta, \\ +\infty & \text{khi } \alpha + 1 > \beta. \end{cases}$$

**Nhận xét.** Một trường hợp đặc biệt của bài toán này là đề đề nghị thi Olympic 30/04/2006: Cho dãy số $$(x_n)$$ xác định bởi

$$x_n = \left(1 + \frac{1}{n^2}\right)\left(1 + \frac{2}{n^2}\right)\cdots\left(1 + \frac{n}{n^2}\right), \quad \forall n = 1, 2, \dots$$

Hãy tìm $$\lim_{n\to+\infty} (\ln x_n)$$.

Đối với trường hợp riêng này có thể giải quyết nhẹ nhàng hơn như sau. Trước hết ta chứng minh bất đẳng thức

$$x - \frac{x^2}{2} \leqslant \ln(1 + x) \leqslant x, \quad \forall x \geqslant 0. \quad (16)$$

Xét $$f(x) = \ln(1 + x) - x + \frac{x^2}{2}, \forall x \geqslant 0$$ và $$g(x) = x - \ln(1 + x), \forall x \geqslant 0$$. Ta có với mọi $$x \geqslant 0$$ thì

$$f'(x) = \frac{1}{1 + x} - 1 + x = \frac{x^2}{1 + x} \geqslant 0, \quad g'(x) = 1 - \frac{1}{1 + x} = \frac{x}{1 + x} \geqslant 0$$

(dấu bằng chỉ xảy ra tại $$x = 0$$). Do đó $$f(x)$$ và $$g(x)$$ là những hàm số tăng trên nửa khoảng $$[0, +\infty)$$. Do đó

$$f(x) \geqslant f(0) = 0, \forall x \in [0, +\infty), \quad g(x) \geqslant g(0) = 0, \forall x \in [0, +\infty).$$

Bởi vậy $$(16)$$ được chứng minh. Bây giờ ta tìm $$\lim_{n\to+\infty} (\ln x_n)$$. Với mọi $$n \in \mathbb{N}^*$$,

$$\ln x_n = \ln\left(1 + \frac{1}{n^2}\right) + \ln\left(1 + \frac{2}{n^2}\right) + \dots + \ln\left(1 + \frac{n}{n^2}\right).$$

Theo $$(16)$$ ta có

$$\frac{i}{n^2} - \frac{i^2}{2n^4} \leqslant \ln\left(1 + \frac{i}{n^2}\right) \leqslant \frac{i}{n^2}, \quad \forall n = 1, 2, \dots, \; \forall i = 1, 2, \dots, n.$$

Suy ra với mọi $$n = 1, 2, \dots$$, ta có

$$\frac{1}{n^2}(1 + 2 + \dots + n) - \frac{1}{2n^4}(1^2 + 2^2 + \dots + n^2) \leqslant \ln x_n \leqslant \frac{1}{n^2}(1 + 2 + \dots + n). \quad (17)$$

Mà $$1 + 2 + \dots + n = \frac{n(n + 1)}{2}$$, $$1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$$ nên từ $$(17)$$ ta có

$$\frac{n(n + 1)}{2n^2} - \frac{n(n + 1)(2n + 1)}{12n^4} \leqslant \ln x_n \leqslant \frac{n(n + 1)}{2n^2}, \quad \forall n = 1, 2, \dots \quad (18)$$

Vì

$$\lim_{n\to+\infty}\left[\frac{n(n + 1)}{2n^2} - \frac{n(n + 1)(2n + 1)}{12n^4}\right] = \lim_{n\to+\infty}\left[\frac{n(n + 1)}{2n^2}\right] = \frac{1}{2},$$

nên từ $$(18)$$ sử dụng nguyên lí kẹp ta suy ra $$\lim_{n\to+\infty} (\ln x_n) = \frac{1}{2}$$.

---

**Bài toán 27.** Cho số thực $$\alpha$$ và số nguyên $$p > 1$$. Tính giới hạn sau:

$$\lim_{n\to+\infty} \prod_{k=1}^{n} \frac{n^p + (\alpha - 1)k^{p-1}}{n^p - k^{p-1}}.$$

*Lời giải.* Với $$n = 1, 2, \dots$$ (đủ lớn sao cho biểu thức dương), đặt $$x_n = \prod_{k=1}^{n} \frac{n^p + (\alpha - 1)k^{p-1}}{n^p - k^{p-1}}$$. Khi đó

$$\ln x_n = \sum_{k=1}^{n} \ln\left(\frac{n^p + (\alpha - 1)k^{p-1}}{n^p - k^{p-1}}\right) = \sum_{k=1}^{n} \ln\left(1 + \frac{\alpha k^{p-1}}{n^p - k^{p-1}}\right).$$

Do đó

$$\min_{k=1,2,\dots,n} \left(\frac{\ln\left(1 + \frac{\alpha k^{p-1}}{n^p - k^{p-1}}\right)}{\frac{\alpha k^{p-1}}{n^p - k^{p-1}}}\right) \sum_{k=1}^{n} \frac{\alpha k^{p-1}}{n^p - k^{p-1}} \leqslant \ln x_n \leqslant \max_{k=1,2,\dots,n} \left(\frac{\ln\left(1 + \frac{\alpha k^{p-1}}{n^p - k^{p-1}}\right)}{\frac{\alpha k^{p-1}}{n^p - k^{p-1}}}\right) \sum_{k=1}^{n} \frac{\alpha k^{p-1}}{n^p - k^{p-1}}, \quad \forall n = 2, 3, \dots \quad (19)$$

Ta có $$\lim_{n\to+\infty} \frac{\alpha k^{p-1}}{n^p - k^{p-1}} = 0$$ (đồng đều theo $$k$$), mà $$\lim_{x\to 0} \frac{\ln(1 + x)}{x} = 1$$ nên

$$\lim_{n\to+\infty} \frac{\ln\left(1 + \frac{\alpha k^{p-1}}{n^p - k^{p-1}}\right)}{\frac{\alpha k^{p-1}}{n^p - k^{p-1}}} = 1.$$

Tiếp theo ta tính giới hạn $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{\alpha k^{p-1}}{n^p - k^{p-1}}$$. Do $$k \in \{1, 2, \dots, n\}$$ nên

$$n^p - n^{p-1} \leqslant n^p - k^{p-1} \leqslant n^p.$$

Vì thế

$$\sum_{k=1}^{n} \frac{k^{p-1}}{n^p} \leqslant \sum_{k=1}^{n} \frac{k^{p-1}}{n^p - k^{p-1}} \leqslant \sum_{k=1}^{n} \frac{k^{p-1}}{n^p - n^{p-1}} = \sum_{k=1}^{n} \frac{k^{p-1}}{n^{p-1}(n - 1)}$$

$$\Rightarrow \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^{p-1} \leqslant \sum_{k=1}^{n} \frac{k^{p-1}}{n^p - k^{p-1}} \leqslant \left(\frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^{p-1}\right)\cdot\frac{n}{n - 1}.$$

Mà

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^{p-1} = \int_{0}^{1} x^{p-1}\,dx = \left.\frac{x^p}{p}\right|_{0}^{1} = \frac{1}{p}, \quad (20)$$

$$\lim_{n\to+\infty}\left[\left(\frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^{p-1}\right)\cdot\frac{n}{n - 1}\right] = \frac{1}{p},$$

nên từ $$(20)$$ cho $$n \to +\infty$$, ta được

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k^{p-1}}{n^p - k^{p-1}} = \frac{1}{p} \Rightarrow \lim_{n\to+\infty} \sum_{k=1}^{n} \frac{\alpha k^{p-1}}{n^p - k^{p-1}} = \frac{\alpha}{p}.$$

Như vậy, từ $$(19)$$ sử dụng nguyên lí kẹp ta được

$$\lim_{n\to+\infty} (\ln x_n) = \frac{\alpha}{p} \Rightarrow \lim_{n\to+\infty} x_n = \lim_{n\to+\infty} e^{\ln x_n} = e^{\lim_{n\to+\infty}(\ln x_n)} = e^{\frac{\alpha}{p}}.$$

Từ đó thu được kết quả của bài toán.

---

**Bài toán 28.** Cho các số nguyên dương $$k, m$$ và cho đa thức

$$P(x) = a_0 x^{m+1} + a_1 x^m + a_2 x^{m-1} + \dots + a_m x, \quad a_0 \neq 0.$$

Lập dãy số $$\left\{v_n = \sum_{j=0}^{kn} P\left(\frac{1}{n + j}\right), \; n = 1, 2, \dots\right\}$$. Hãy tìm $$\lim_{n\to+\infty} v_n$$.

*Lời giải.* Ta có

$$v_n = P\left(\frac{1}{n}\right) + P\left(\frac{1}{n + 1}\right) + P\left(\frac{1}{n + 2}\right) + \dots + P\left(\frac{1}{n + kn}\right), \quad \forall n \in \mathbb{N}^*.$$

Mà $$P(x) = a_0 x^{m+1} + a_1 x^m + a_2 x^{m-1} + \dots + a_m x, \; a_0 \neq 0$$ nên

$$P\left(\frac{1}{n + j}\right) = a_0\left(\frac{1}{n + j}\right)^{m+1} + a_1\left(\frac{1}{n + j}\right)^m + \dots + a_m\left(\frac{1}{n + j}\right).$$

Do đó

$$v_n = P\left(\frac{1}{n}\right) + P\left(\frac{1}{n + 1}\right) + P\left(\frac{1}{n + 2}\right) + \dots + P\left(\frac{1}{n + kn}\right)$$

$$= a_0\sum_{j=0}^{kn} \left(\frac{1}{n + j}\right)^{m+1} + a_1\sum_{j=0}^{kn} \left(\frac{1}{n + j}\right)^m + \dots + a_m\sum_{j=0}^{kn} \left(\frac{1}{n + j}\right). \quad (21)$$

- Với $$i \geqslant 2$$ ta có

$$0 \leqslant \sum_{j=0}^{kn} \left(\frac{1}{n + j}\right)^i = \frac{1}{n^i} + \frac{1}{(n + 1)^i} + \dots + \frac{1}{(n + kn)^i} \leqslant \frac{kn + 1}{n^i}.$$

Mà $$\lim_{n\to+\infty} \frac{kn + 1}{n^i} = 0$$ nên theo nguyên lý kẹp suy ra

$$\lim_{n\to+\infty} \sum_{j=0}^{kn} \left(\frac{1}{n + j}\right)^i = 0. \quad (22)$$

- Với $$i = 1$$ ta có

$$\sum_{j=0}^{kn} \left(\frac{1}{n + j}\right) = \frac{1}{n} + \sum_{j=1}^{kn} \left(\frac{1}{n + j}\right) = \frac{1}{n} + \sum_{j=1}^{kn} \frac{1}{n}\cdot\frac{1}{1 + \frac{j}{n}} = \frac{1}{n} + \sum_{j=1}^{kn} \frac{1}{n} f\left(\frac{j}{n}\right) \quad \left(\text{với } f(x) = \frac{1}{1 + x}\right).$$

Dễ thấy $$\sum_{j=1}^{kn} \frac{1}{n} f\left(\frac{j}{n}\right) = \frac{1}{n}\sum_{j=1}^{kn} f\left(\frac{j}{n}\right)$$ là tổng tích phân của hàm số $$f(x)$$ trên đoạn $$[0, k]$$ với các điểm chia $$x_i = \frac{i}{n}$$ ($$i = 0, 1, 2, \dots, kn$$) và cách chọn điểm $$\alpha_g = \frac{g}{n}$$ ($$g = 1, 2, \dots, kn$$). Thành thử

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{j=1}^{kn} f\left(\frac{j}{n}\right) = \int_{0}^{k} f(x)\,dx = \int_{0}^{k} \frac{1}{1 + x}\,dx = \left.\ln(1 + x)\right|_{0}^{k} = \ln(1 + k).$$

Do đó

$$\lim_{n\to+\infty} \sum_{j=0}^{kn} \left(\frac{1}{n + j}\right) = \lim_{n\to+\infty}\left[\frac{1}{n} + \sum_{j=1}^{kn} \left(\frac{1}{n + j}\right)\right] = \lim_{n\to+\infty} \frac{1}{n} + \lim_{n\to+\infty} \sum_{j=1}^{kn} \left(\frac{1}{n + j}\right) = \ln(1 + k). \quad (23)$$

Từ $$(21)$$, $$(22)$$, $$(23)$$ suy ra $$\lim_{n\to+\infty} v_n = a_m\cdot\ln(1 + k)$$.

---

**Bài toán 29.** Cho $$\alpha, \beta$$ là các số dương. Hãy tính giới hạn sau:

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k + \alpha}{n^2 + kn + \beta}.$$

*Lời giải.* Đặt $$x_n = \sum_{k=1}^{n} \frac{k + \alpha}{n^2 + kn + \beta} = \frac{1}{n}\sum_{k=1}^{n} \frac{k + \alpha}{n + k + \frac{\beta}{n}}$$. Khi đó

$$x_n = \frac{1}{n}\sum_{k=1}^{n} \frac{\frac{k}{n} + \frac{\alpha}{n}}{1 + \frac{k}{n} + \frac{\beta}{n^2}} = \frac{1}{n}\sum_{k=1}^{n} \frac{\left(\frac{k}{n} + \frac{\beta}{n^2}\right) + \frac{\alpha}{n} - \frac{\beta}{n^2}}{1 + \left(\frac{k}{n} + \frac{\beta}{n^2}\right)} = \frac{1}{n}\sum_{k=1}^{n} \frac{\frac{k}{n} + \frac{\beta}{n^2}}{1 + \frac{k}{n} + \frac{\beta}{n^2}} + \frac{\alpha n - \beta}{n}\sum_{k=1}^{n} \frac{1}{n^2 + kn + \beta}. \quad (24)$$

Với $$n > \left[\frac{\beta}{\alpha}\right] + 2$$, $$k \in \{1, 2, \dots, n\}$$, ta có

$$\frac{1}{2n^2 + \beta} \leqslant \frac{1}{n^2 + kn + \beta} \leqslant \frac{1}{n^2 + n + \beta}$$

$$\Rightarrow \frac{1}{2n^2 + \beta} \leqslant \frac{1}{n}\sum_{k=1}^{n} \frac{1}{n^2 + kn + \beta} \leqslant \frac{1}{n^2 + n + \beta}$$

$$\Rightarrow \frac{\alpha n - \beta}{2n^2 + \beta} \leqslant \frac{\alpha n - \beta}{n}\sum_{k=1}^{n} \frac{1}{n^2 + kn + \beta} \leqslant \frac{\alpha n - \beta}{n^2 + n + \beta}.$$

Từ đây sử dụng nguyên lí kẹp, ta được

$$\lim_{n\to+\infty} \frac{\alpha n - \beta}{n}\sum_{k=1}^{n} \frac{1}{n^2 + kn + \beta} = 0. \quad (25)$$

Với $$n > [\beta] + 1 > \beta$$, $$k \in \{0, 1, \dots, n - 1\}$$, ta có

$$\frac{k}{n} \leqslant \frac{k}{n} + \frac{\beta}{n^2} \leqslant \frac{k + 1}{n}.$$

Do đó $$\frac{1}{n}\sum_{k=1}^{n} \frac{\frac{k}{n} + \frac{\beta}{n^2}}{1 + \frac{k}{n} + \frac{\beta}{n^2}}$$ (sau khi tách số hạng $$k = n$$ có giới hạn $$0$$ và thêm $$k = 0$$) ứng với tổng tích phân của hàm số $$f(x) = \frac{x}{1 + x}$$ với phép phân hoạch đều đoạn $$[0, 1]$$ bởi các điểm chia $$0, \frac{1}{n}, \frac{2}{n}, \dots, \frac{n - 1}{n}, 1$$ và các điểm trung gian $$\alpha_k \in \left[\frac{k}{n}, \frac{k + 1}{n}\right]$$ là $$\alpha_k = \frac{k}{n} + \frac{\beta}{n^2}$$ ($$k \in \{0, 1, \dots, n - 1\}$$). Do đó

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{k=1}^{n} \frac{\frac{k}{n} + \frac{\beta}{n^2}}{1 + \frac{k}{n} + \frac{\beta}{n^2}} = \int_{0}^{1} \frac{x\,dx}{1 + x} = \int_{0}^{1} \left(1 - \frac{1}{1 + x}\right)dx = \left.(x - \ln(1 + x))\right|_{0}^{1} = 1 - \ln 2. \quad (26)$$

Từ $$(24)$$, $$(25)$$, $$(26)$$ suy ra $$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k + \alpha}{n^2 + kn + \beta} = 1 - \ln 2$$.

---

**Bài toán 30.** Cho $$a, b$$ là các số không âm. Hãy tính giới hạn sau:

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}}.$$

*Lời giải.* Do $$a \geqslant 0, b \geqslant 0$$ nên

$$n + k + b + \sqrt{n^2 + kn + a} \geqslant n + k + \sqrt{n^2 + kn}$$

$$\Rightarrow x_n = \sum_{k=1}^{n} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}} \leqslant \frac{1}{n}\sum_{k=1}^{n} \frac{1}{1 + \frac{k}{n} + \sqrt{1 + \frac{k}{n}}}$$

$$\Rightarrow \lim_{n\to+\infty} x_n \leqslant \lim_{n\to+\infty} \frac{1}{n}\sum_{k=1}^{n} \frac{1}{1 + \frac{k}{n} + \sqrt{1 + \frac{k}{n}}} = \int_{0}^{1} \frac{dx}{1 + x + \sqrt{1 + x}}.$$

Đặt $$p = [b]$$. Khi đó với $$n \geqslant \frac{a}{p + 1 - b}$$, $$k = 1, 2, \dots, n - p - 1$$, ta có

$$\frac{k + p}{n} \leqslant \frac{k}{n} + \frac{b}{n} + \frac{a}{n^2} \leqslant \frac{k + p + 1}{n}.$$

Ta biến đổi

$$x_n = \sum_{k=1}^{n-p-1} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}} + \sum_{k=n-p}^{n} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}}$$

$$= \left(\sum_{k=1}^{n-p-1} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}} + \sum_{k=1}^{p+1} \frac{1}{n + k + \sqrt{n^2 + kn}}\right) - \sum_{k=1}^{p+1} \frac{1}{n + k + \sqrt{n^2 + kn}} + \sum_{k=n-p}^{n} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}}$$

$$= S_1 - S_2 + S_3.$$

Chú ý rằng

$$S_2 = \sum_{k=1}^{p+1} \frac{1}{n + k + \sqrt{n^2 + kn}} \leqslant \frac{p + 1}{n}, \quad S_3 = \sum_{k=n-p}^{n} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}} \leqslant \frac{p + 1}{n}.$$

Suy ra $$\lim_{n\to+\infty} S_2 = \lim_{n\to+\infty} S_3 = 0$$. Do

$$n + k + b + \sqrt{n^2 + kn + a} \leqslant n + k + b + \frac{a}{n} + \sqrt{n^2 + kn + bn + a}$$

nên

$$S_1 = \sum_{k=1}^{n-p-1} \frac{1}{n + k + b + \sqrt{n^2 + kn + a}} + \sum_{k=1}^{p+1} \frac{1}{n + k + \sqrt{n^2 + kn}}$$

$$\geqslant \frac{1}{n}\left(\sum_{k=1}^{n-p-1} \frac{1}{1 + \frac{k}{n} + \frac{b}{n} + \frac{a}{n^2} + \sqrt{1 + \frac{k}{n} + \frac{b}{n} + \frac{a}{n^2}}} + \sum_{k=1}^{p+1} \frac{1}{1 + \frac{k}{n} + \sqrt{1 + \frac{k}{n}}}\right) = S_4.$$

Ta có $$S_4$$ là tổng tích phân của hàm số $$f(x) = \frac{1}{1 + x + \sqrt{1 + x}}$$ trên đoạn $$[0, 1]$$ ứng với phép phân hoạch đều đoạn $$[0, 1]$$ bởi các điểm chia $$0, \frac{1}{n}, \frac{2}{n}, \dots, \frac{n - 1}{n}, 1$$ và chọn các điểm trung gian là

$$\frac{1}{n}, \frac{2}{n}, \dots, \frac{p + 1}{n}, \frac{1 + b}{n} + \frac{a}{n^2}, \frac{2 + b}{n} + \frac{a}{n^2}, \dots, \frac{n - p - 1 + b}{n} + \frac{a}{n^2}.$$

Do đó $$\lim_{n\to+\infty} S_1 \geqslant \lim_{n\to+\infty} S_4 = \int_{0}^{1} \frac{dx}{1 + x + \sqrt{1 + x}}$$. Suy ra

$$\lim_{n\to+\infty} S_1 = \int_{0}^{1} \frac{dx}{1 + x + \sqrt{1 + x}} = 2\ln\frac{1 + \sqrt{2}}{2} \Rightarrow \lim_{n\to+\infty} x_n = 2\ln\frac{1 + \sqrt{2}}{2}.$$

Vậy $$2\ln\frac{1 + \sqrt{2}}{2}$$ là kết quả cần tìm.

**Nhận xét.** Để có bất đẳng thức

$$\frac{k + p}{n} \leqslant \frac{k}{n} + \frac{b}{n} + \frac{a}{n^2} \leqslant \frac{k + p + 1}{n},$$

ta cần có

$$\frac{p}{n} \leqslant \frac{b}{n} + \frac{a}{n^2} \leqslant \frac{p + 1}{n} \Leftrightarrow pn \leqslant a + bn \leqslant (p + 1)n \Leftrightarrow \begin{cases} (b - p)n \geqslant -a \\ (b - p - 1)n \leqslant -a \end{cases} \Leftrightarrow n \geqslant \frac{a}{p + 1 - b}.$$

---

**Bài toán 31.** Cho $$a, b, c$$ là các số dương. Hãy tính giới hạn sau:

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k + a}{\sqrt{n^2 + kn + b}\cdot\sqrt{n^2 + kn + c}}.$$

*Lời giải.* Theo bài toán 29, ta có

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k + \alpha}{n^2 + kn + \beta} = 1 - \ln 2 \quad (\alpha > 0, \beta > 0). \quad (27)$$

Giả sử $$0 < b \leqslant c$$ (trường hợp $$0 < c < b$$ lập luận tương tự), khi đó

$$\frac{k + a}{n^2 + kn + c} \leqslant \frac{k + a}{\sqrt{n^2 + kn + b}\cdot\sqrt{n^2 + kn + c}} \leqslant \frac{k + a}{n^2 + kn + b}.$$

Suy ra

$$\sum_{k=1}^{n} \frac{k + a}{n^2 + kn + c} \leqslant \sum_{k=1}^{n} \frac{k + a}{\sqrt{n^2 + kn + b}\cdot\sqrt{n^2 + kn + c}} \leqslant \sum_{k=1}^{n} \frac{k + a}{n^2 + kn + b}.$$

Từ đây và $$(27)$$, sử dụng nguyên lí kẹp, ta được

$$\lim_{n\to+\infty} \sum_{k=1}^{n} \frac{k + a}{\sqrt{n^2 + kn + b}\cdot\sqrt{n^2 + kn + c}} = 1 - \ln 2.$$

Từ đó thu được kết quả của bài toán.

---

**Bài toán 32.** Cho $$a, b$$ là các số dương, $$\alpha$$ là số nguyên dương. Hãy tính giới hạn sau:

$$\lim_{n\to+\infty} \left(\frac{1}{n^{2\alpha+1}}\sum_{k=1}^{n} \left(k^2 + ak + b\right)^\alpha\right).$$

*Lời giải.* Đặt $$u_n = \frac{1}{n^{2\alpha+1}}\sum_{k=1}^{n} \left(k^2 + ak + b\right)^\alpha$$, $$v_n = \frac{1}{n^{2\alpha+1}}\sum_{k=1}^{n} k^{2\alpha}$$. Khi đó

$$v_n = \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k}{n}\right)^{2\alpha} \Rightarrow \lim_{n\to+\infty} v_n = \int_{0}^{1} x^{2\alpha}\,dx = \left.\frac{x^{2\alpha+1}}{2\alpha + 1}\right|_{0}^{1} = \frac{1}{2\alpha + 1}.$$

Do hàm số $$t^{2\alpha}$$ đồng biến trên $$(0, +\infty)$$ nên $$v_n \leqslant u_n, \forall n = 1, 2, \dots$$ Cho $$c \in \mathbb{N}^*$$ cố định, với mọi $$k \in \mathbb{N}^*$$, ta có

$$k^2 + ak + b \leqslant (k + c)^2 \Leftrightarrow 2kc + c^2 \geqslant ak + b \Leftarrow \begin{cases} 2c \geqslant a \\ c^2 \geqslant b. \end{cases}$$

Như vậy, nếu đặt $$c = \left[\max\left\{\frac{a}{2}, \sqrt{b}\right\}\right] + 1$$ thì

$$k^2 + ak + b \leqslant (k + c)^2, \quad \forall k = 1, 2, \dots$$

Đặt

$$w_n = \frac{1}{n^{2\alpha+1}}\sum_{k=1}^{n} (k + c)^{2\alpha} = \frac{1}{n}\sum_{k=1}^{n} \left(\frac{k + c}{n}\right)^{2\alpha} = \frac{1}{n}\sum_{i=c+1}^{c+n} \left(\frac{i}{n}\right)^{2\alpha}.$$

Khi đó do hàm số $$t^{2\alpha}$$ đồng biến trên $$(0, +\infty)$$ nên $$u_n \leqslant w_n, \forall n \in \mathbb{N}^*$$. Ta có

$$w_n - v_n = \frac{1}{n}\sum_{k=1}^{n} \left(\left(\frac{k + c}{n}\right)^{2\alpha} - \left(\frac{k}{n}\right)^{2\alpha}\right).$$

Do hàm số $$g(x) = x^{2\alpha}$$ liên tục trên đoạn $$[0, 1]$$ nên hàm số $$g(x) = x^{2\alpha}$$ liên tục đều trên $$[0, 1]$$ (hoặc trên $$[0, 2]$$ để chứa $$\frac{k + c}{n}$$ khi $$n$$ đủ lớn). Cho $$\varepsilon > 0$$, tồn tại $$\delta > 0$$ sao cho

$$\forall x', x'' \in [0, 2], \quad \lvert x' - x'' \rvert < \delta \Rightarrow \lvert g(x') - g(x'') \rvert < \varepsilon.$$

Chọn số tự nhiên $$n_0 = \left[\frac{c}{\delta}\right] + c + 2$$. Khi đó $$n_0 > \frac{c}{\delta}$$. Với số tự nhiên $$n > n_0$$, với $$k \in \{1, 2, \dots, n\}$$, ta có

$$\left\lvert \frac{k + c}{n} - \frac{k}{n} \right\rvert = \frac{c}{n} < \frac{c}{n_0} < \delta.$$

Như vậy, với số tự nhiên $$n > n_0$$, với $$k \in \{1, 2, \dots, n\}$$, ta có

$$\left(\frac{k + c}{n}\right)^{2\alpha} - \left(\frac{k}{n}\right)^{2\alpha} = \left\lvert g\left(\frac{k + c}{n}\right) - g\left(\frac{k}{n}\right) \right\rvert < \varepsilon.$$

Suy ra

$$0 \leqslant w_n - v_n = \frac{1}{n}\sum_{k=1}^{n} \left(\left(\frac{k + c}{n}\right)^{2\alpha} - \left(\frac{k}{n}\right)^{2\alpha}\right) < \frac{1}{n}\cdot n\varepsilon = \varepsilon, \quad \forall n > n_0.$$

Do đó $$\lim_{n\to+\infty} (w_n - v_n) = 0$$. Tóm lại, ta đã chứng minh được

$$v_n \leqslant u_n \leqslant w_n, \; \forall n = 1, 2, \dots, \quad \lim_{n\to+\infty} (w_n - v_n) = 0, \quad \lim_{n\to+\infty} v_n = \frac{1}{2\alpha + 1}.$$

Ta có $$\left\lvert w_n - \frac{1}{2\alpha + 1} \right\rvert \leqslant \lvert w_n - v_n \rvert + \left\lvert v_n - \frac{1}{2\alpha + 1} \right\rvert, \forall n = 1, 2, \dots$$ Từ đây sử dụng nguyên lí kẹp suy ra $$\lim_{n\to+\infty} w_n = \frac{1}{2\alpha + 1} \Rightarrow \lim_{n\to+\infty} u_n = \frac{1}{2\alpha + 1}$$.

---

**Bài toán 33.** Tính giới hạn $$\lim_{n\to+\infty} \left(n^2 \left(1\cdot 2^2\cdot 3^3\cdots n^n\right)^{-\frac{4}{n^2}}\right)$$.

*Lời giải.* Với $$n = 1, 2, \dots$$, đặt $$u_n = n^2 \left(\prod_{k=1}^{n} k^k\right)^{-\frac{4}{n^2}}$$. Khi đó

$$\ln u_n = 2\ln n - \frac{4}{n^2}\sum_{k=1}^{n} k\ln k.$$

Do hàm số $$f(x) = x\ln x$$ đồng biến trên $$[1, +\infty)$$ nên với $$k = 2, 3, \dots$$, ta có

$$\frac{1}{n}\sum_{i=1}^{n} f\left(k - 1 + \frac{i}{n}\right) \leqslant f(k) \leqslant \frac{1}{n}\sum_{i=1}^{n} f\left(k + \frac{i}{n}\right)$$

$$\Rightarrow \int_{k-1}^{k} f(x)\,dx \leqslant f(k) \leqslant \int_{k}^{k+1} f(x)\,dx$$

$$\Rightarrow \int_{1}^{n} f(x)\,dx \leqslant \sum_{k=2}^{n} f(k) \leqslant \int_{2}^{n+1} f(x)\,dx$$

$$\Rightarrow \int_{1}^{n} x\ln x\,dx \leqslant \sum_{k=2}^{n} k\ln k \leqslant \int_{2}^{n+1} x\ln x\,dx, \quad \forall n = 2, 3, \dots \quad (28)$$

Do $$\int x\ln x\,dx = \frac{x^2}{2}\ln x - \frac{x^2}{4} + C$$ ($$C$$ là hằng số) nên từ $$(28)$$ suy ra

$$\frac{n^2}{2}\ln n - \frac{n^2}{4} + \frac{1}{4} \leqslant \sum_{k=2}^{n} k\ln k \leqslant \frac{(n + 1)^2}{2}\ln(n + 1) - \frac{(n + 1)^2}{4} - 2\ln 2 + 1.$$

Do đó

$$-\frac{2(n + 1)^2}{n^2}\ln(n + 1) + \frac{(n + 1)^2}{n^2} + \frac{8\ln 2 - 4}{n^2} \leqslant -\frac{4}{n^2}\sum_{k=2}^{n} k\ln k \leqslant -2\ln n + 1 - \frac{1}{n^2}.$$

Suy ra

$$2\ln n - \frac{2(n + 1)^2}{n^2}\ln(n + 1) + \frac{(n + 1)^2}{n^2} + \frac{4(2\ln 2 - 1)}{n^2} \leqslant \ln u_n \leqslant 1 - \frac{1}{n^2}.$$

Ta có $$\lim_{n\to+\infty}\left(1 - \frac{1}{n^2}\right) = 1$$, $$\lim_{n\to+\infty}\left[\frac{(n + 1)^2}{n^2} + \frac{4(2\ln 2 - 1)}{n^2}\right] = 1$$. Theo quy tắc Lôpitan, ta có

$$\lim_{n\to+\infty}\left(\ln n - \frac{(n + 1)^2}{n^2}\ln(n + 1)\right) = \lim_{n\to+\infty} \frac{n^2\ln n - (n + 1)^2\ln(n + 1)}{n^2}$$

$$= \lim_{n\to+\infty} \frac{2n\ln n - \left[2(n + 1)\ln(n + 1) + 1\right]}{2n} = \lim_{n\to+\infty} \frac{2\ln n + 2 - \left[2\ln(n + 1) + 2\right]}{2} = \lim_{n\to+\infty} \ln\frac{n}{n + 1} = \ln 1 = 0.$$

Như vậy $$\lim_{n\to+\infty} \ln u_n = 1 \Rightarrow \lim_{n\to+\infty} u_n = \lim_{n\to+\infty} e^{\ln u_n} = e^{\lim_{n\to+\infty}(\ln u_n)} = e^1 = e$$.

---

**Bài toán 34.** Cho các hàm số liên tục $$f, g : [0, 1] \to [0, +\infty)$$. Chứng minh rằng

$$\lim_{n\to+\infty} \left[\frac{1}{n}\sum_{k=0}^{n-1} \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k + 1}{n}\right)}\right] = \int_{0}^{1} \sqrt{f(x) + g(x)}\,dx.$$

*Lời giải.* Đặt

$$u_n = \frac{1}{n}\sum_{k=0}^{n-1} \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k + 1}{n}\right)}, \quad v_n = \frac{1}{n}\sum_{k=0}^{n-1} \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k}{n}\right)}.$$

Với $$n = 1, 2, \dots$$, ta có

$$\lvert u_n - v_n \rvert = \frac{1}{n}\left\lvert \sum_{k=0}^{n-1} \left(\sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k + 1}{n}\right)} - \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k}{n}\right)}\right) \right\rvert$$

$$\leqslant \frac{1}{n}\sum_{k=0}^{n-1} \left\lvert \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k + 1}{n}\right)} - \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k}{n}\right)} \right\rvert$$

$$\leqslant \frac{1}{n}\sum_{k=0}^{n-1} \sqrt{\left\lvert f\left(\frac{k}{n}\right) + g\left(\frac{k + 1}{n}\right) - \left[f\left(\frac{k}{n}\right) + g\left(\frac{k}{n}\right)\right] \right\rvert} = \frac{1}{n}\sum_{k=0}^{n-1} \sqrt{\left\lvert g\left(\frac{k + 1}{n}\right) - g\left(\frac{k}{n}\right) \right\rvert}.$$

Theo giả thiết hàm số $$g$$ liên tục trên đoạn $$[0, 1]$$, suy ra hàm số $$g$$ liên tục đều trên $$[0, 1]$$. Cho $$\varepsilon > 0$$, tồn tại $$\delta > 0$$ sao cho

$$\forall x', x'' \in [0, 1], \quad \lvert x' - x'' \rvert < \delta \Rightarrow \lvert g(x') - g(x'') \rvert < \varepsilon^2.$$

Chọn số tự nhiên $$n_0 = \left[\frac{1}{\delta}\right] + 2$$. Khi đó $$n_0 > \frac{1}{\delta}$$. Với số tự nhiên $$n > n_0$$, với $$k \in \{0, 1, \dots, n - 1\}$$, ta có

$$\left\lvert \frac{k + 1}{n} - \frac{k}{n} \right\rvert = \frac{1}{n} < \frac{1}{n_0} < \delta.$$

Như vậy, với số tự nhiên $$n > n_0$$, với $$k \in \{0, 1, \dots, n - 1\}$$, ta có $$\left\lvert g\left(\frac{k + 1}{n}\right) - g\left(\frac{k}{n}\right) \right\rvert < \varepsilon^2$$.

Suy ra $$0 \leqslant \frac{1}{n}\sum_{k=0}^{n-1} \sqrt{\left\lvert g\left(\frac{k + 1}{n}\right) - g\left(\frac{k}{n}\right) \right\rvert} < \frac{1}{n}\cdot n\varepsilon = \varepsilon, \forall n > n_0$$. Do đó

$$\lim_{n\to+\infty}\left(\frac{1}{n}\sum_{k=0}^{n-1} \sqrt{\left\lvert g\left(\frac{k + 1}{n}\right) - g\left(\frac{k}{n}\right) \right\rvert}\right) = 0 \Rightarrow \lim_{n\to+\infty} \lvert u_n - v_n \rvert = 0.$$

Mà

$$\lim_{n\to+\infty} v_n = \lim_{n\to+\infty}\left(\frac{1}{n}\sum_{k=0}^{n-1} \sqrt{f\left(\frac{k}{n}\right) + g\left(\frac{k}{n}\right)}\right) = \int_{0}^{1} \sqrt{f(x) + g(x)}\,dx,$$

cho nên $$\lim_{n\to+\infty} u_n = \int_{0}^{1} \sqrt{f(x) + g(x)}\,dx$$.

---

**Bài toán 35.** Tính $$\lim_{n\to+\infty} \frac{1}{n}\sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2}$$.

*Lời giải.* Theo định lí Stolz, ta có

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} = \lim_{n\to+\infty} \left(\sum_{i=1}^{n+1}\sum_{j=1}^{n+1} \frac{i + j}{i^2 + j^2} - \sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2}\right).$$

Mặt khác

$$\sum_{i=1}^{n+1}\sum_{j=1}^{n+1} \frac{i + j}{i^2 + j^2} = \sum_{i=1}^{n+1}\left(\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} + \frac{i + (n + 1)}{i^2 + (n + 1)^2}\right)$$

$$= \sum_{i=1}^{n}\left(\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} + \frac{i + (n + 1)}{i^2 + (n + 1)^2}\right) + \sum_{j=1}^{n} \frac{(n + 1) + j}{(n + 1)^2 + j^2} + \frac{(n + 1) + (n + 1)}{(n + 1)^2 + (n + 1)^2}$$

$$= \sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} + 2\sum_{i=1}^{n} \frac{i + (n + 1)}{i^2 + (n + 1)^2} + \frac{1}{n + 1}.$$

Như vậy

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} = \lim_{n\to+\infty}\left[2\sum_{i=1}^{n} \frac{i + (n + 1)}{i^2 + (n + 1)^2} + \frac{1}{n + 1}\right]$$

$$= \lim_{n\to+\infty}\left[\frac{2}{n + 1}\sum_{i=1}^{n} \frac{\frac{i}{n + 1} + 1}{\frac{i^2}{(n + 1)^2} + 1} + \frac{1}{n + 1}\right] = \lim_{n\to+\infty}\left[\frac{2}{n + 1}\sum_{i=1}^{n} f\left(\frac{i}{n + 1}\right) + \frac{1}{n + 1}\right],$$

với $$f$$ là hàm số $$f(x) = \frac{x + 1}{x^2 + 1}$$. Chia đều đoạn $$[0, 1]$$ bởi các điểm chia $$x_i = \frac{i}{n + 1}$$ ($$i = 0, 1, \dots, n + 1$$) và chọn $$\alpha_i = \frac{i}{n + 1} \in [x_{i-1}, x_i], \forall i = 1, 2, \dots, n$$ (và số hạng cuối tại $$x = 1$$ tiến về $$0$$ khi chia cho $$n + 1$$). Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0, 1]$$ là $$\frac{1}{n + 1}\sum_{i=1}^{n+1} f\left(\frac{i}{n + 1}\right)$$. Do hàm số $$f$$ khả tích nên

$$\lim_{n\to+\infty} \frac{1}{n + 1}\sum_{i=1}^{n} f\left(\frac{i}{n + 1}\right) = \int_{0}^{1} \frac{x + 1}{x^2 + 1}\,dx = \frac{\pi}{4} + \frac{1}{2}\ln 2.$$

Vậy

$$\lim_{n\to+\infty} \frac{1}{n}\sum_{i=1}^{n}\sum_{j=1}^{n} \frac{i + j}{i^2 + j^2} = 2\int_{0}^{1} \frac{x + 1}{x^2 + 1}\,dx + \lim_{n\to+\infty} \frac{1}{n + 1} = \frac{\pi}{2} + \ln 2.$$

## Tài liệu

[1] Nguyễn Tài Chung, 2013, *Chuyên khảo Dãy số*, NXB Đại Học Quốc gia Hà Nội.

[2] G. Pôlya, G. Xegơ, 1983, *Bài tập và các định lí giải tích*, NXB Đại Học và trung học chuyên nghiệp.

[3] W.J. Kaczor, M.T. Nowak, 2003, *Bài tập giải tích 1*, NXB Đại Học Sư Phạm.

[4] W.J. Kaczor, M.T. Nowak, 2003, *Problems in Mathematical Analysis III Integration*, American Mathematical Society.

[5] Jean-Marie Monier, 2000, *Giáo trình toán - Tập 1 - Giải tích 1*, NXB Giáo dục.

[6] Ovidiu Furdui, 2012, *Limits, Series, and Fractional Part Integrals*, Springer.

[7] Các tài liệu trên Internet.
