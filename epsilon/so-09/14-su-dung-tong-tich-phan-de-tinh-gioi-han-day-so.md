---
layout: epsilon_article
issue_slug: "so-09"
slug: "14-su-dung-tong-tich-phan-de-tinh-gioi-han-day-so"
section: "Giải tích"
title: "Sử dụng tổng tích phân để tính giới hạn dãy số"
author: "Nguyễn Tài Chung"
pages: "123–133"
year: 2016
lang: vi
permalink: /epsilon/so-09/su-dung-tong-tich-phan-de-tinh-gioi-han-day-so/
---

**Tác giả:** Nguyễn Tài Chung *(Trường THPT Chuyên Hùng Vương, Gia Lai)*

## 1. Giới thiệu

Có nhiều phương pháp chính thống để tính giới hạn dãy số, chẳng hạn như sử dụng định nghĩa giới hạn dãy số, sử dụng định lí Weiertrass, sử dụng dãy con, sử dụng định lí Lagrange,... Chuyên đề này sẽ trình bày một phương pháp mà nếu biết vận dụng nó một cách linh hoạt chúng ta có thể giải được nhiều bài toán về giới hạn dãy số liên quan đến tổng. Đặc biệt khi kết hợp với nguyên lí kẹp thì phương pháp này có sức công phá rất lớn, giải quyết được nhiều bài toán hay, khó và tổng quát.

## 2. Nội dung

### 2.1. Một số kiến thức thường dùng

Cơ sở của phương pháp sử dụng tổng tích phân là định nghĩa tích phân xác định sau đây.

**Định nghĩa 2.1 (Định nghĩa tích phân xác định).** Cho hàm số $$y = f(x)$$ xác định trên đoạn $$[a; b]$$. Xét một phân hoạch (phép chia) $$T$$ bất kỳ của đoạn $$[a; b]$$, tức là chia đoạn $$[a; b]$$ thành $$n$$ đoạn bởi các điểm chia:

$$a = x_0 < x_1 < x_2 < \cdots < x_{n-1} < x_n = b.$$

Trên mỗi đoạn $$[x_{i-1}; x_i]$$ ($$i = 1, 2, \dots, n$$) ta lấy bất kỳ một điểm $$\alpha_i \in [x_{i-1}; x_i]$$ và gọi $$\Delta_i = x_i - x_{i-1}$$ là độ dài của đoạn $$[x_{i-1}; x_i]$$. Đặt $$d = \max\{\Delta_1, \Delta_2, \dots, \Delta_n\}$$. Khi đó

$$\sum_{i=1}^n f(\alpha_i)\Delta_i = f(\alpha_1)\Delta_1 + f(\alpha_2)\Delta_2 + \cdots + f(\alpha_n)\Delta_n$$

gọi là tổng tích phân của hàm số $$f(x)$$ trên đoạn $$[a; b]$$ ứng với phép phân hoạch $$T$$. Tổng này phụ thuộc vào phân hoạch $$T$$, số khoảng chia $$n$$ và phụ thuộc vào cách chọn điểm $$\alpha_i$$. Nếu tồn tại $$\lim_{d \to 0} \sum_{i=1}^n f(\alpha_i)\Delta_i$$ (là một số xác định), không phụ thuộc vào phép phân hoạch đoạn $$[a; b]$$ và cách chọn điểm $$\alpha_i$$ thì giới hạn này gọi là tích phân xác định của hàm số $$f(x)$$ trên đoạn $$[a; b]$$ và ký hiệu là $$\int_a^b f(x)dx$$. Khi đó hàm số $$f(x)$$ được gọi là khả tích trên đoạn $$[a; b]$$.

**Lưu ý.**
- Như vậy nếu hàm số $$f(x)$$ khả tích trên đoạn $$[a; b]$$ thì mọi phép phân hoạch $$T$$ của đoạn $$[a; b]$$ và mọi cách chọn các điểm $$\alpha_k \in [x_{k-1}; x_k]$$ ($$k$$ là số nguyên dương), ta luôn có:

$$\int_a^b f(x)dx = \lim_{d \to 0} \sum_{i=1}^n f(\alpha_i)\Delta_i.$$

- Trong thực hành, chúng ta đặc biệt chú ý đến một số lớp hàm khả tích đơn giản và dễ nhận biết sau đây:
  - Nếu hàm số $$y = f(x)$$ liên tục trên đoạn $$[a; b]$$ thì khả tích trên đoạn đó.
  - Nếu hàm số $$y = f(x)$$ bị chặn trên đoạn $$[a; b]$$ và chỉ có một số hữu hạn điểm gián đoạn thì khả tích trên đoạn đó.
  - Nếu hàm số $$y = f(x)$$ bị chặn và đơn điệu trên đoạn $$[a; b]$$ thì khả tích trên đoạn đó.

**Chú ý 2.1.** Cho đoạn $$[a; b] \subset \mathbb{R}$$. Khi đó với mọi $$\alpha \geqslant 0, \beta \geqslant 0$$ sao cho $$\alpha + \beta = 1$$, ta có $$\alpha a + \beta b \in [a; b]$$.

### 2.2. Tính giới hạn của dãy số $$S_n = \sum_{i=1}^n x_i$$

Có rất nhiều bài toán giới hạn dãy số mà việc tính tổng trực tiếp $$S_n$$ rất khó khăn hoặc không thể thực hiện được. Tuy nhiên có thể biến đổi tổng này về dạng tổng tích phân (của hàm $$f(x)$$ trên đoạn $$[a; b]$$ ứng với một phép phân hoạch $$T$$ nào đó). Vậy để tính giới hạn của một tổng nhờ tích phân xác định ta thường tiến hành theo các bước như sau:

- **Bước 1:** Biến đổi tổng $$S_n$$ thành biểu thức

$$S_n = \frac{b-a}{n} \sum_{i=1}^n f\left(a + i\frac{b-a}{n}\right).$$

- **Bước 2:** Chọn được hàm $$f(x)$$ khả tích trên đoạn $$[a; b]$$.
  - Lập phép phân hoạch đều trên $$[a; b]$$ bởi các điểm chia

$$a = x_0 < x_1 < x_2 < \cdots < x_{n-1} < x_n = b.$$

  - Lập tổng tích phân của hàm $$f(x)$$ trên $$[a; b]$$:

$$S_n = \frac{b-a}{n} \sum_{i=1}^n f\left(a + i\frac{b-a}{n}\right).$$

- **Bước 3:** Khi đó $$\lim_{n \to +\infty} S_n = \int_a^b f(x)dx$$.

**Đặc biệt:** Nếu $$a = 0$$ và $$b = 1$$ thì các bước trên trở thành:
- **Bước 1:** Biến đổi tổng $$S_n$$ thành:

$$S_n = \frac{1}{n}\left[f\left(\frac{1}{n}\right) + f\left(\frac{2}{n}\right) + \cdots + f\left(\frac{n}{n}\right)\right] = \frac{1}{n}\sum_{i=1}^n f\left(\frac{i}{n}\right).$$

- **Bước 2:** Chỉ ra hàm $$f(x)$$ khả tích trên đoạn $$[0; 1]$$.
  - Lập phép phân hoạch đều trên $$[0; 1]$$ bởi các điểm chia $$0 = x_0 < x_1 < x_2 < \cdots < x_{n-1} < x_n = 1$$.
  - Lập tổng tích phân của hàm $$f(x)$$ trên $$[0; 1]$$: $$S_n = \frac{1}{n}\sum_{i=1}^n f\left(\frac{i}{n}\right)$$.
- **Bước 3:** Khi đó $$\lim_{n \to +\infty} S_n = \int_0^1 f(x)dx$$.

**Bài toán 2.1.** Cho $$S_n = \frac{1}{n^2} + \frac{2}{n^2} + \cdots + \frac{n}{n^2}$$. Tìm $$\lim_{n \to +\infty} S_n$$.

**Lời giải.** Ta có:

$$S_n = \frac{1}{n}\left(\frac{1}{n} + \frac{2}{n} + \cdots + \frac{n}{n}\right) = \frac{1}{n}\sum_{i=1}^n \frac{i}{n}.$$

Xét hàm số $$f(x) = x$$ khả tích trên $$[0; 1]$$. Chia đoạn $$[0; 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}, i = 0, 1, \dots, n$$, tức là chia đoạn $$[0; 1]$$ thành $$n$$ đoạn đều nhau:

$$x_0 = \frac{0}{n} = 0 < x_1 = \frac{1}{n} < x_2 = \frac{2}{n} < \cdots < x_{n-1} = \frac{n-1}{n} < x_n = \frac{n}{n} = 1.$$

Chọn $$\alpha_i = \frac{i}{n} \in [x_{i-1}; x_i], \forall i = 1, 2, \dots, n$$. Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0; 1]$$ ứng với phép phân hoạch nói trên là

$$S_n = \frac{1}{n}\left(\frac{1}{n} + \frac{2}{n} + \cdots + \frac{n}{n}\right) = \frac{1}{n}\sum_{i=1}^n \frac{i}{n}.$$

Ta có

$$\lim_{n \to +\infty} S_n = \lim_{n \to +\infty} \left(\frac{1}{n}\sum_{i=1}^n \frac{i}{n}\right) = \int_0^1 xdx = \left.\frac{x^2}{2}\right|_0^1 = \frac{1}{2}.$$

**Lưu ý.** Trong bài toán 2.1 này, ta phải chọn $$\alpha_i = \frac{i}{n}$$ trùng với đầu mút phải của đoạn $$[x_{i-1}; x_i]$$, để cho với $$f(x) = x$$ thì $$f(\alpha_i) = \frac{i}{n}$$.

**Bài toán 2.2 (Olympic toán Sinh viên toàn quốc năm học 2007-2008).** Tìm $$\lim_{n \to +\infty} S_n$$ biết

$$S_n = \frac{1^{2008} + 2^{2008} + \cdots + n^{2008}}{n^{2009}}.$$

**Lời giải.** Ta có:

$$S_n = \frac{1}{n}\left[\left(\frac{1}{n}\right)^{2008} + \left(\frac{2}{n}\right)^{2008} + \cdots + \left(\frac{n}{n}\right)^{2008}\right] = \frac{1}{n}\sum_{i=1}^n \left(\frac{i}{n}\right)^{2008}.$$

Xét hàm số $$f(x) = x^{2008}$$. Khi đó $$f(x)$$ khả tích trên đoạn $$[0; 1]$$. Chia đều đoạn $$[0; 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}$$ ($$i = 0, 1, \dots, n$$) và chọn

$$\alpha_i = \frac{i}{n} \in [x_{i-1}; x_i], \quad \forall i = 1, 2, \dots, n.$$

Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0; 1]$$ là $$\frac{1}{n}\sum_{i=1}^n f\left(\frac{i}{n}\right) = S_n$$. Vậy

$$\lim_{n \to +\infty} S_n = \int_0^1 f(x)dx = \int_0^1 x^{2008}dx = \left.\frac{x^{2009}}{2009}\right|_0^1 = \frac{1}{2009}.$$

**Bài toán 2.3.** Chứng minh rằng giới hạn

$$\lim_{n \to +\infty} \left(\frac{\sin\frac{\pi}{n+1}}{1} + \frac{\sin\frac{2\pi}{n+1}}{2} + \cdots + \frac{\sin\frac{n\pi}{n+1}}{n}\right)$$

là một số dương.

**Lời giải.** Xét hàm số

$$f(x) = \begin{cases} \frac{\sin x}{x} & \text{nếu } x \in (0; \pi] \\ 1 & \text{nếu } x = 0. \end{cases}$$

Vì $$\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} \frac{\sin x}{x} = 1 = f(0)$$ nên hàm số $$f$$ liên tục trên đoạn $$[0; \pi]$$, do đó hàm số $$f$$ khả tích trên đoạn $$[0; \pi]$$. Hơn nữa:

$$\int_0^\pi f(x)dx > 0 \quad (\text{do } f(x) > 0, \forall x \in [0; \pi]).$$

Như vậy:

$$
\begin{aligned}
\lim_{n \to +\infty} \sum_{i=1}^n \frac{\sin\frac{i\pi}{n+1}}{i} &= \lim_{n \to +\infty} \left(\frac{\pi}{n+1} \sum_{i=1}^n \frac{\sin\frac{i\pi}{n+1}}{\frac{i\pi}{n+1}}\right) \\
&= \lim_{n \to +\infty} \left(\frac{\pi}{n+1} \sum_{i=1}^n f\left(\frac{i\pi}{n+1}\right)\right) \\
&= \int_0^\pi f(x)dx > 0.
\end{aligned}
$$

Ta có điều phải chứng minh.

**Bài toán 2.4.** Tính $$\lim_{n \to +\infty} S_n$$, với:

$$S_n = \frac{1}{n + \frac{2}{3}} + \frac{1}{n + \frac{8}{3}} + \frac{1}{n + \frac{14}{3}} + \cdots + \frac{1}{n + \frac{6n - 4}{3}}, \quad \forall n = 1, 2, \dots$$

**Phân tích.** Ta biến đổi:

$$S_n = \frac{1}{c} \cdot c \sum_{i=1}^n \frac{1}{n + \frac{6i - 4}{3}} = \frac{1}{c} \cdot \frac{c}{n} \sum_{i=1}^n \frac{1}{1 + \frac{6i - 4}{3n}},$$

với $$c$$ sẽ là độ dài của đoạn lấy tích phân. Ta dự đoán hàm số dưới dấu tích phân sẽ là $$f(x) = \frac{1}{1 + x}$$ và đoạn lấy tích phân sẽ là $$[d; d + c]$$. Xét phép phân hoạch đều đoạn $$[d; d + c]$$ bởi các điểm chia

$$x_0 = d, \quad x_1 = d + \frac{c \cdot 1}{n}, \quad x_2 = d + \frac{c \cdot 2}{n}, \dots, \quad x_n = d + \frac{c \cdot n}{n} = d + c.$$

Khi đó $$\Delta_i = x_i - x_{i-1} = \frac{c}{n}, \forall i = 1, 2, \dots, n$$. Giả sử $$\alpha_i \in [x_{i-1}; x_i]$$, suy ra $$\alpha_i$$ có dạng:

$$\alpha_i = ax_{i-1} + bx_i, \quad \text{với } a \geqslant 0, b \geqslant 0, a + b = 1.$$

Ta cần tìm $$a$$ và $$b$$ sao cho $$\frac{6i - 4}{3n} = ax_{i-1} + bx_i$$. Tức là tìm $$a$$ và $$b$$ sao cho

$$\frac{2i}{n} - \frac{4}{3n} = a\left[d + \frac{c(i-1)}{n}\right] + b\left[d + \frac{ci}{n}\right] = \frac{(a+b)ci}{n} - \frac{ac}{n} + d(a+b).$$

Suy ra:

$$\begin{cases} (a+b)c = 2 \\ ac = \frac{4}{3} \\ d(a+b) = 0 \end{cases} \xrightarrow{\text{do } a+b=1} \begin{cases} c = 2 \\ a = \frac{2}{3}, \, b = \frac{1}{3} \\ d = 0. \end{cases}$$

Bởi vậy ta có lời giải như sau.

**Lời giải.** Ta có:

$$S_n = \sum_{i=1}^n \frac{1}{n + \frac{6i - 4}{3}} = \frac{1}{2}\left[\frac{2}{n}\sum_{i=1}^n \frac{1}{1 + \frac{6i - 4}{3n}}\right].$$

Xét hàm số $$f(x) = \frac{1}{1+x}$$ trên đoạn $$[0; 2]$$. Rõ ràng $$f(x)$$ liên tục trên $$[0; 2]$$ nên nó khả tích trên đoạn đó. Xét phép phân hoạch đều đoạn $$[0; 2]$$ bởi các điểm chia

$$x_0 = 0, \quad x_1 = \frac{2 \cdot 1}{n}, \quad x_2 = \frac{2 \cdot 2}{n}, \dots, \quad x_{n-1} = \frac{2 \cdot (n-1)}{n}, \quad x_n = \frac{2 \cdot n}{n} = 2.$$

Khi đó $$\Delta_i = x_i - x_{i-1} = \frac{2}{n}, \forall i = 1, 2, \dots$$ Xét:

$$\alpha_i = \frac{2}{3}x_{i-1} + \frac{1}{3}x_i \in [x_{i-1}; x_i].$$

Khi đó:

$$\alpha_i = \frac{2}{3}\cdot\frac{2(i-1)}{n} + \frac{1}{3}\cdot\frac{2i}{n} = \frac{6i - 4}{3n}, \quad f(\alpha_i) = \frac{1}{1 + \frac{6i - 4}{3n}}.$$

Suy ra:

$$S_n = \frac{1}{2}\left[\frac{2}{n}\sum_{i=1}^n \frac{1}{1 + \frac{6i - 4}{3n}}\right] = \frac{1}{2}\sum_{i=1}^n f(\alpha_i)\Delta_i.$$

Đây chính là tổng tích phân của hàm số $$f(x)$$ trên đoạn $$[0; 2]$$ (ứng với phép phân hoạch đoạn $$[0; 2]$$ và phép chọn điểm $$\alpha_i$$ như đã nói ở trên). Do đó theo định nghĩa tích phân ta có

$$\lim_{n \to +\infty} S_n = \frac{1}{2}\int_0^2 f(x)dx = \frac{1}{2}\ln 3 = \ln\sqrt{3}.$$

**Bài toán 2.5.** Tính $$\lim_{n \to +\infty} \frac{1^k + 3^k + \cdots + (2n-1)^k}{n^{k+1}}$$.

**Lời giải.** Ta có:

$$\frac{1^k + 3^k + \cdots + (2n-1)^k}{n^{k+1}} = \frac{1}{n}\left(\frac{1^k + 3^k + \cdots + (2n-1)^k}{n^k}\right) = \frac{2^k}{n}\left[\left(\frac{1}{2n}\right)^k + \left(\frac{3}{2n}\right)^k + \cdots + \left(\frac{2n-1}{2n}\right)^k\right].$$

Do $$\frac{2i - 1}{2n} = \frac{1}{2}\left(\frac{i-1}{n} + \frac{i}{n}\right)$$ là trung điểm của đoạn $$\left[\frac{i-1}{n}; \frac{i}{n}\right], i = 1, 2, \dots, n$$ nên

$$\frac{2^k}{n}\left[\left(\frac{1}{2n}\right)^k + \left(\frac{3}{2n}\right)^k + \cdots + \left(\frac{2n-3}{2n}\right)^k + \left(\frac{2n-1}{2n}\right)^k\right]$$

là tổng tích phân của hàm số $$f(x) = 2^k \cdot x^k$$ trên đoạn $$[0; 1]$$ ứng với phép phân hoạch đều đoạn $$[0; 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}$$ ($$i = 0, 1, \dots, n$$) và chọn $$\alpha_i = \frac{2i-1}{2n}$$ là trung điểm của đoạn $$[x_{i-1}; x_i], \forall i = 1, 2, \dots, n$$.

Như vậy:

$$\lim_{n \to +\infty} \frac{1^k + 3^k + \cdots + (2n-1)^k}{n^{k+1}} = \int_0^1 2^k \cdot x^k dx = \left.2^k \frac{x^{k+1}}{k+1}\right|_0^1 = \frac{2^k}{k+1}.$$

**Bài toán 2.6.** Tính $$\lim_{n \to +\infty} S_n$$, với:

$$S_n = 2n \sum_{i=0}^{n-1} \frac{1}{(2i+1)^2 + 4n^2}, \quad \forall n = 1, 2, \dots$$

**Lời giải.** Xét hàm số $$f(x) = \frac{1}{1+x^2}$$, ta có $$\int_0^1 f(x)dx = \int_0^1 \frac{dx}{1+x^2} = \frac{\pi}{4}$$. Ta chia đoạn $$[0; 1]$$ thành $$2n$$ phần bằng nhau bởi các điểm chia

$$x_0 = 0, \quad x_1 = \frac{1}{2n}, \quad x_2 = \frac{2}{2n}, \dots, \quad x_{2n-1} = \frac{2n-1}{2n}, \quad x_{2n} = \frac{2n}{2n} = 1.$$

Khi đó $$\Delta_i = x_i - x_{i-1} = \frac{1}{2n}, \forall i = 1, 2, \dots, 2n$$. Trên các đoạn $$[x_{2i}; x_{2i+1}]$$ hay $$[x_{2i+1}; x_{2i+2}]$$ ($$i = 0, 1, \dots, n-1$$) ta đều chọn điểm $$\alpha_i = \frac{2i+1}{2n}$$. Thế thì tổng tích phân của hàm $$f(x)$$ trên $$[0; 1]$$ là

$$
\begin{aligned}
f(\alpha_0)\Delta_1 + f(\alpha_1)\Delta_2 + \cdots + f(\alpha_{2n-2})\Delta_{2n-1} + f(\alpha_{2n-1})\Delta_{2n} &= \frac{1}{2n}\left(\frac{2}{1 + \frac{1^2}{4n^2}} + \frac{2}{1 + \frac{3^2}{4n^2}} + \cdots + \frac{2}{1 + \frac{(2n-1)^2}{4n^2}}\right) \\
&= \frac{1}{2n}\left(\frac{8n^2}{1 + 4n^2} + \frac{8n^2}{3^2 + 4n^2} + \cdots + \frac{8n^2}{(2n-1)^2 + 4n^2}\right) \\
&= 2n \sum_{i=0}^{n-1} \frac{1}{(2i+1)^2 + 4n^2} = S_n.
\end{aligned}
$$

Vậy $$\lim_{n \to +\infty} S_n = \int_0^1 f(x)dx = \int_0^1 \frac{dx}{1+x^2} = \frac{\pi}{4}$$.

**Lưu ý.**
- Trong cách chọn ở trên thì $$\alpha_i$$ được chọn chính là đầu mút chung của hai đoạn liền kề nhau.
- Để áp dụng thành công phương pháp tổng tích phân, chúng ta phải biến đổi $$S_n = x_1 + x_2 + \cdots + x_n$$ thành tổng tích phân của một hàm nào đó:
  - Trên đoạn $$[0; 1]$$, $$[0; a]$$ hay $$[a; b]$$ phù hợp;
  - Thường với phép chia đều miền lấy tích phân (rất cần thừa số $$\frac{1}{n}$$);
  - Chọn điểm trung gian $$\alpha_i$$ ở mút trái, mút phải, đầu mút của hai đoạn liền kề nhau, hay trung điểm đoạn thứ $$i$$, thậm chí phải chứng minh $$\alpha_i$$ chính là một điểm nào đó của đoạn thứ $$i$$.
- Nhiều khi tổng $$S_n = x_1 + x_2 + \cdots + x_n$$ không phải là tổng tích phân, mà chỉ "gần như" vậy, trong trường hợp này phương án đưa ra thường là đổi tổng; thay thế các số hạng trong tổng; thêm bớt lượng thích hợp để đưa về tổng tích phân của một hàm số nào đó.

### 2.3. Phương pháp đổi tổng

- Trong tổng tích phân của hàm số $$f$$ có biểu thức $$\sum_{i=1}^n f(\alpha_i)$$, tuy nhiên trong một số bài tập $$i$$ không phải là chạy từ $$1$$ đến $$n$$, mà là một quá trình khác. Lúc đó ta phải đổi tổng, tức là thay $$i$$ bởi một biểu thức nào đó.
- Cũng có khi giới hạn cần tính không phải là tổng tích phân của bất kì một hàm nào, lúc đó ta hãy cố gắng thay thế số hạng tổng quát của tổng bởi một số hạng khác. Phương pháp ở đây thường là sử dụng tính liên tục của hàm số (xem bài toán 2.9) hoặc sử dụng định lí Lagrange (xem bài toán 2.10, bài toán 2.11).

**Bài toán 2.7.** Tính $$\lim_{n \to +\infty} \left(n \sum_{k=n}^{2n-1} \frac{1}{k^2}\right)$$.

**Lời giải.** Ta sẽ đổi tổng $$k$$ chạy từ $$n$$ đến $$2n-1$$ bằng tổng $$i$$ chạy từ $$0$$ như sau:

$$n \sum_{k=n}^{2n-1} \frac{1}{k^2} = n \sum_{i=0}^{n-1} \frac{1}{(i+n)^2} \quad (\text{do thay } k \text{ bởi } i+n) = \frac{1}{n} \sum_{i=0}^{n-1} \frac{1}{\left(1 + \frac{i}{n}\right)^2} = \frac{1}{n}\sum_{i=0}^{n-1} f\left(\frac{i}{n}\right),$$

với $$f$$ là hàm số $$f(x) = \frac{1}{(1+x)^2}$$. Chia đoạn $$[0; 1]$$ bởi các điểm chia $$x_i = \frac{i}{n}, i = 0, 1, \dots, n$$, tức là chia đoạn $$[0; 1]$$ thành $$n$$ đoạn đều nhau:

$$x_0 = \frac{0}{n} = 0 < x_1 = \frac{1}{n} < x_2 = \frac{2}{n} < \cdots < x_{n-1} = \frac{n-1}{n} < x_n = \frac{n}{n} = 1.$$

Chọn $$\alpha_i = \frac{i}{n} \in [x_i; x_{i+1}], \forall i = 0, 1, 2, \dots, n-1$$. Khi đó tổng tích phân của hàm số $$f(x)$$ trên $$[0; 1]$$ ứng với phép phân hoạch nói trên là $$\frac{1}{n}\sum_{i=0}^{n-1} f\left(\frac{i}{n}\right)$$. Như vậy:

$$\lim_{n \to +\infty} \left(n \sum_{k=n}^{2n-1} \frac{1}{k^2}\right) = \lim_{n \to +\infty} \frac{1}{n}\sum_{i=0}^{n-1} f\left(\frac{i}{n}\right) = \int_0^1 f(x)dx = \int_0^1 \frac{dx}{(1+x)^2} = \left.-\frac{1}{x+1}\right|_0^1 = -\frac{1}{2} + 1 = \frac{1}{2}.$$

**Bài toán 2.8.** Tính $$\lim_{n \to +\infty} \sum_{k=n}^{2n-1} \frac{1}{2k+1}$$.

**Lời giải.** Trong $$u_n = \sum_{k=n}^{2n-1} \frac{1}{2k+1}$$, thay $$k$$ bởi $$i + n$$, ta được:

$$u_n = \sum_{k=n}^{2n-1} \frac{1}{2k+1} = \sum_{i=0}^{n-1} \frac{1}{2i + 2n + 1}.$$

Đặt $$v_n = \sum_{i=0}^{n-1} \frac{1}{2i + 2n}$$, khi đó:

$$v_n = \frac{1}{2} \cdot \frac{1}{n} \sum_{i=0}^{n-1} \frac{1}{1 + \frac{i}{n}} = \frac{1}{2} \cdot \frac{1}{n} \sum_{i=0}^{n-1} f\left(\frac{i}{n}\right),$$

với $$f$$ là hàm số $$f(x) = \frac{1}{1+x}$$. Như vậy:

$$\lim_{n \to +\infty} v_n = \frac{1}{2}\int_0^1 f(x)dx = \frac{1}{2}\int_0^1 \frac{dx}{1+x} = \left.\frac{1}{2}\ln(1+x)\right|_0^1 = \frac{1}{2}\ln 2.$$

Lại có:

$$\lvert u_n - v_n \rvert = \sum_{i=0}^{n-1} \left(\frac{1}{2i+2n} - \frac{1}{2i+2n+1}\right) = \sum_{i=0}^{n-1} \frac{1}{(2i+2n)(2i+2n+1)} \leqslant \frac{n}{2n(2n+1)}, \quad \forall n = 1, 2, \dots$$

Mà $$\lim_{n \to +\infty} \frac{n}{2n(2n+1)} = 0$$ nên sử dụng nguyên lí kẹp suy ra $$\lim_{n \to +\infty} \lvert u_n - v_n \rvert = 0$$.

Như vậy:

$$\left|u_n - \frac{1}{2}\ln 2\right| = \left|(u_n - v_n) + \left(v_n - \frac{1}{2}\ln 2\right)\right| \leqslant \lvert u_n - v_n \rvert + \left|v_n - \frac{1}{2}\ln 2\right|.$$

Từ đây lại sử dụng nguyên lí kẹp ta được $$\lim_{n \to +\infty} u_n = \frac{1}{2}\ln 2$$.

**Bài toán 2.9.** Tìm giới hạn:

$$\lim_{n \to +\infty} \left(\frac{2^{\frac{1}{n}}}{n+1} + \frac{2^{\frac{2}{n}}}{n+\frac{1}{2}} + \cdots + \frac{2^{\frac{n}{n}}}{n+\frac{1}{n}}\right).$$

**Lời giải.** Biến đổi tổng dưới dấu giới hạn về dạng

$$S_n = \frac{2^{\frac{1}{n}}}{n+1} + \frac{2^{\frac{2}{n}}}{n+\frac{1}{2}} + \cdots + \frac{2^{\frac{n}{n}}}{n+\frac{1}{n}} = \sum_{i=1}^n \frac{2^{\frac{i}{n}}}{n+\frac{1}{i}} = \sum_{i=1}^n \frac{1}{n} \cdot \frac{2^{\frac{i}{n}}}{1+\frac{1}{ni}}.$$

Dường như vế phải không phải là tổng tích phân của bất kỳ hàm nào trên đoạn $$[0; 1]$$ với phép chia đều thành $$n$$ đoạn và chọn điểm $$\alpha_i$$ ở mút trái, mút phải cũng như trung điểm thông thường. Tuy nhiên dễ chứng minh rằng

$$2^{\frac{i-1}{n}} = \frac{2^{\frac{i}{n}}}{2^{\frac{1}{n}}} \leqslant \frac{2^{\frac{i}{n}}}{1+\frac{1}{ni}} \leqslant 2^{\frac{i}{n}}, \quad \forall i = 1, 2, \dots, n \text{ do } 1 < 1 + \frac{1}{ni} \leqslant 2^{\frac{1}{n}}.$$

Vì hàm số $$g(x) = 2^x$$ liên tục trên $$\mathbb{R}$$ nên tồn tại $$\alpha_i \in \left[\frac{i-1}{n}; \frac{i}{n}\right]$$ để

$$2^{\alpha_i} = \frac{2^{\frac{i}{n}}}{1+\frac{1}{ni}}.$$

Từ đó $$S_n = \sum_{i=1}^n \frac{1}{n} \cdot 2^{\alpha_i}$$. Mà $$\sum_{i=1}^n \frac{1}{n} \cdot 2^{\alpha_i}$$ là tổng tích phân của hàm số $$g(x) = 2^x$$ trên đoạn $$[0; 1]$$ với phép chia đều đoạn $$[0; 1]$$ thành $$n$$ đoạn và cách chọn điểm $$\alpha_i$$ như đã chỉ. Do đó

$$\lim_{n \to +\infty} S_n = \int_0^1 2^x dx = \left.\frac{2^x}{\ln 2}\right|_0^1 = \frac{1}{\ln 2}.$$

**Bài toán 2.10.** Giả sử hàm số $$f(x)$$ có đạo hàm khả tích và bị chặn trên đoạn $$[a; b]$$. Đặt $$S_n = \frac{b-a}{n}\sum_{i=1}^n f\left(a + i\frac{b-a}{n}\right)$$. Chứng minh rằng:

$$\lim_{n \to +\infty} n\left(S_n - \int_a^b f(x)dx\right) = \frac{b-a}{2}[f(b) - f(a)].$$

**Bài toán 2.11.** Giả sử hàm số $$f(x)$$ có đạo hàm cấp hai khả tích và bị chặn trên đoạn $$[a; b]$$. Đặt $$S_n = \frac{b-a}{n}\sum_{i=1}^n f\left(a + (2i-1)\frac{b-a}{2n}\right)$$. Chứng minh rằng:

$$\lim_{n \to +\infty} n^2\left(\int_a^b f(x)dx - S_n\right) = \frac{(b-a)^2}{24}[f'(b) - f'(a)].$$

**Lưu ý.** Bài toán 2.10, bài toán 2.11 là những kết quả quan trọng, định hướng cho việc tính giới hạn của một số dãy số liên quan đến tổng và xây dựng hệ thống bài tập. Còn việc giải bài toán 2.10 và bài toán 2.11 bạn đọc có thể tham khảo trong tài liệu tham khảo sách *Chuyên khảo Dãy số* (NXB ĐHQG Hà Nội) xuất bản năm 2013 của cùng tác giả.

*(Kỳ sau đăng tiếp)*
