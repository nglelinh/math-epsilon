---
layout: epsilon_article
issue_slug: "so-19"
slug: "11-mot-vai-danh-gia-tren-day-so"
section: "Toán học & Olympic"
title: "Một vài đánh giá trên dãy số"
author: "Nguyễn Hoàng Vinh"
pages: "79–90"
year: 2021
lang: vi
permalink: /epsilon/so-19/mot-vai-danh-gia-tren-day-so/
---

*Nguyễn Hoàng Vinh*  
*Trường THPT Chuyên Lương Thế Vinh, Đồng Nai*

Ở chuyên đề này, tôi trình bày một số cách để đánh giá các số hạng của một dãy số thông qua việc so sánh với các đại lượng khác. Đây là cơ sở để sử dụng định lý kẹp hoặc mở rộng các kết quả về giới hạn.

**Bài toán 1.** Xét dãy số $$(x_n)$$ cho bởi công thức

$$x_1 = 1, \quad x_{n+1} = 1 + \frac{n}{x_n}, \quad \forall n = 1, 2, 3, \dots$$

Trước tiên, ta thử tính toán một vài số hạng từ dãy số này:

| $$n$$ | $$x_n$$ | $$\sqrt{n}$$ |
| ---: | ---: | ---: |
| 1 | 1 | 1 |
| 2 | 2 | 1.414214 |
| 3 | 2 | 1.732051 |
| 4 | 2.5 | 2 |
| 5 | 2.6 | 2.236068 |
| 6 | 2.923077 | 2.44949 |
| 7 | 3.052632 | 2.645751 |
| 8 | 3.293103 | 2.828427 |
| 9 | 3.429319 | 3 |
| 10 | 3.624427 | 3.162278 |
| 11 | 3.759056 | 3.316625 |
| 12 | 3.926266 | 3.464102 |
| 13 | 4.056339 | 3.605551 |
| 14 | 4.20486 | 3.741657 |
| 15 | 4.32948 | 3.872983 |
| 16 | 4.464619 | 4 |
| 17 | 4.583732 | 4.123106 |
| 18 | 4.708768 | 4.242641 |
| 19 | 4.822656 | 4.358899 |
| 20 | 4.939738 | 4.472136 |
| 21 | 5.048798 | 4.582576 |
| 22 | 5.159406 | 4.690416 |
| 23 | 5.264057 | 4.795832 |
| 24 | 5.369254 | 4.898979 |

Ở cột A là giá trị của $$n$$, cột B là giá trị của $$x_n$$ và cột C là giá trị của $$\sqrt{n}$$. Điều này cho phép quy nạp để dự đoán

$$\sqrt{n} \le x_n \le \sqrt{n} + 1.$$

Ta có thể chứng minh quy nạp kết quả trên. Chú ý đánh giá

$$x_{n+1} = 1 + \frac{n}{x_n} < \sqrt{n} + 1, \qquad x_{n+1} = 1 + \frac{n}{x_n} > 1 + \frac{n}{\sqrt{n} + 1}.$$

Xét bất đẳng thức

$$\begin{aligned}
1 + \frac{n}{\sqrt{n} + 1} > \sqrt{n + 1}
&\iff n + \sqrt{n} + 1 > \sqrt{n^2 + n} + \sqrt{n + 1} \\
&\iff n^2 + 3n + 1 + 2\sqrt{n} + 2n\sqrt{n} > n^2 + 2n + 1 + 2\sqrt{n(n+1)}.
\end{aligned}$$

Hiển nhiên đúng, vậy ta chứng minh được $$\sqrt{n} < x_n < \sqrt{n} + 1$$. Từ đây thu được kết quả:

**Kết quả 1.1.** Chứng minh $$\lim \frac{x_n}{\sqrt{n}} = 1$$.

Mấu chốt là dự đoán sự so sánh với đại lượng $$\sqrt{n}$$. Tất nhiên sự ước lượng này ngoài các kinh nghiệm từ việc tính toán, ta còn có thể đặt lượng so sánh này là

$$y_n \le x_n \le z_n, \quad \forall n = 1, 2, 3, \dots$$

Khi đó, trong quá trình quy nạp, ta đưa về kết quả

$$1 + \frac{n}{z_n} > y_{n+1}, \qquad 1 + \frac{n}{y_n} < z_{n+1},$$

và ta cố gắng thử từ các dãy đơn giản nhất là $$y_n = n^\alpha$$ và dãy $$(z_n)$$ dựa trên dãy $$(y_n)$$.

Tiếp tục tính toán, cột thứ tư là giá trị $$\frac{x_n}{\sqrt{n}}$$ và cột thứ năm là $$x_n - \sqrt{n}$$:

| $$n$$ | $$x_n$$ | $$\sqrt{n}$$ | $$\frac{x_n}{\sqrt{n}}$$ | $$x_n - \sqrt{n}$$ |
| ---: | ---: | ---: | ---: | ---: |
| 50 | 7.551043 | 7.071068 | 1.067878688 | 0.479974805 |
| 51 | 7.621602 | 7.141428 | 1.067237769 | 0.480173718 |
| 100 | 10.4863 | 10 | 1.04863015 | 0.486301497 |
| 101 | 10.53625 | 10.04988 | 1.048396129 | 0.48637508 |
| 102 | 10.58595 | 10.0995 | 1.048165498 | 0.48644768 |
| 200 | 14.63269 | 14.14214 | 1.034687455 | 0.490554697 |
| 201 | 14.66803 | 14.17745 | 1.034602823 | 0.490579685 |
| 202 | 14.70327 | 14.21267 | 1.034518811 | 0.49060448 |
| 358 | 19.41394 | 18.92089 | 1.026058619 | 0.493052207 |
| 359 | 19.44036 | 18.9473 | 1.026022836 | 0.493062355 |
| 360 | 19.46674 | 18.97367 | 1.0259872 | 0.493072459 |
| 713 | 27.19721 | 26.70206 | 1.018543371 | 0.495146208 |
| 714 | 27.21593 | 26.72078 | 1.018530513 | 0.495149727 |

Từ các kết quả này và các số liệu với $$n$$ lớn hơn cho phép ta dự đoán

$$\lim \left(x_n - \sqrt{n}\right) = \frac{1}{2}.$$

Việc chứng minh này không hề đơn giản như kết quả 1.1. Yêu cầu ở đây là cần đánh giá chặt chẽ hơn và những tính toán khó giúp ích được.

Ta thử xét biến đổi

$$x_{n+1} \cdot x_n = x_n + n.$$

Chú ý rằng, bảng đánh giá trên cho ta nhận xét là dãy tăng, việc chứng minh dãy tăng ta chưa xét đến. Nhưng có thể dùng đánh giá

$$x_n^2 < x_{n+1} \cdot x_n = x_n + n < n + \sqrt{n} + 1 \implies x_n < \sqrt{n + \sqrt{n} + 1}, \quad \forall n = 1, 2, 3, \dots$$

và

$$x_n^2 > x_{n-1} \cdot x_n = x_{n-1} + n - 1 > \sqrt{n - 1} + n - 1 \implies x_n > \sqrt{n + \sqrt{n - 1} - 1}, \quad \forall n = 1, 2, 3, \dots$$

Đây là gợi ý trong việc chặn dãy đã cho. Ta sẽ chứng minh quy nạp các kết quả này dưới đây:

1. Chứng minh $$1 + \frac{n}{\sqrt{n + \sqrt{n} + 1}} > \sqrt{n + \sqrt{n}}$$.
2. Chứng minh $$1 + \frac{n}{\sqrt{n + \sqrt{n - 1} - 1}} < \sqrt{n + 2 + \sqrt{n + 1}}, \quad \forall n = 1, 2, 3, \dots$$

Từ đó đưa đến kết quả sau:

**Kết quả 1.2.** Chứng minh rằng $$\lim \left(x_n - \sqrt{n}\right) = \frac{1}{2}$$.

Tất nhiên, bài toán sẽ chưa hoàn chỉnh nếu không chứng minh được đây là dãy tăng dù kết quả của đánh giá

$$\sqrt{n + \sqrt{n - 1} - 1} < x_n < \sqrt{n + \sqrt{n} + 1}$$

có thể chứng minh quy nạp.

Xét phương trình

$$x^2 = x + n \implies x = \frac{1}{2}\left(\sqrt{4n + 1} + 1\right),$$

nên nếu chứng minh được đánh giá

$$x_n < \frac{1}{2}\left(\sqrt{4n + 1} + 1\right), \quad \forall n = 1, 2, 3, \dots$$

thì có nghĩa là suy ra kết quả

$$x_{n+1} > \frac{1}{2}\left(\sqrt{4n + 1} + 1\right) \quad \text{hay} \quad x_n \ge \frac{1}{2}\left(\sqrt{4n - 3} + 1\right), \quad \forall n = 1, 2, 3, \dots$$

hay suy ra cần chứng minh kết quả

$$\frac{1}{2}\left(\sqrt{4n - 3} + 1\right) \le x_n < \frac{1}{2}\left(\sqrt{4n + 1} + 1\right), \quad \forall n = 1, 2, 3, \dots$$

Kết quả này chứng minh bằng quy nạp. Chú ý, từ $$x_n < \frac{1}{2}\left(\sqrt{4n + 1} + 1\right)$$, ta đã có $$x_{n+1} > \frac{1}{2}\left(\sqrt{4n + 1} + 1\right)$$.

Bây giờ

$$x_{n+1} = 1 + \frac{n}{x_n} \le 1 + \frac{2n}{\sqrt{4n - 3} + 1},$$

và cần chứng minh

$$1 + \frac{2n}{\sqrt{4n - 3} + 1} \le \frac{1}{2}\left(\sqrt{4n + 5} + 1\right),$$

và đánh giá này được chứng minh là đúng.

Mặt khác

$$x^2 < x + n \iff \frac{1}{2}\left(-\sqrt{4n + 1} + 1\right) < x < \frac{1}{2}\left(\sqrt{4n + 1} + 1\right),$$

và có thể suy ra đây là dãy tăng do $$x_n \cdot x_{n+1} = x_n + n > x_n^2$$.

**Kết quả 1.3.** Dãy số đã cho là một dãy tăng.

**Bài toán 2.** Cho dãy số $$(u_n)$$ xác định bởi

$$u_1 = 1, \quad u_{n+1} = \frac{n}{u_n} + \frac{u_n}{n}.$$

Tương tự ý trên, ta tính một vài giá trị trước. Việc quan sát các kết quả về $$x_n$$ (ký hiệu $$x_n = u_n$$ trong bảng) gợi ý đến đối chiếu giá trị $$\sqrt{n}$$ đồng thời tính $$\frac{x_n}{\sqrt{n}}$$. Ta có thể dự đoán

$$x_n \ge \sqrt{n}, \quad \lim \frac{x_n}{\sqrt{n}} = 1.$$

| $$n$$ | $$x_n$$ | $$\sqrt{n}$$ | $$\frac{x_n}{\sqrt{n}}$$ |
| ---: | ---: | ---: | ---: |
| 1 | 1 | 1 | 1 |
| 2 | 2 | 1.41421 | 1.414213562 |
| 3 | 2 | 1.73205 | 1.154700538 |
| 4 | 2.166666667 | 2 | 1.083333333 |
| 5 | 2.387820513 | 2.23607 | 1.067865797 |
| 6 | 2.571523834 | 2.44949 | 1.049820209 |
| 7 | 2.7618342 | 2.64575 | 1.043875208 |
| 8 | 2.929095255 | 2.82843 | 1.035591559 |
| 9 | 3.097355698 | 3 | 1.032451899 |
| 10 | 3.249855007 | 3.16228 | 1.027694389 |
| 11 | 3.402045855 | 3.31662 | 1.02575542 |
| 12 | 3.542625437 | 3.4641 | 1.022667875 |
| 13 | 3.682537094 | 3.60555 | 1.021352024 |
| 14 | 3.813446979 | 3.74166 | 1.019186576 |
| 15 | 3.943608331 | 3.87298 | 1.018235293 |
| 16 | 4.066530387 | 4 | 1.016632597 |
| 17 | 4.188716231 | 4.12311 | 1.015912909 |
| 18 | 4.304917794 | 4.24264 | 1.014678855 |
| 19 | 4.420426612 | 4.3589 | 1.014115415 |
| 20 | 4.530881708 | 4.47214 | 1.01313595 |

Ở đây, tôi không trình bày chi tiết các bước đầu của quy nạp vì có thể kiểm tra qua bảng số liệu gửi kèm.

Việc chứng minh quy nạp $$x_n \ge \sqrt{n}$$ kéo theo việc phải tìm cách chặn trên cho giá trị $$x_n$$ bởi một hàm số theo $$n$$. Không khó để nghĩ việc chứng minh $$n + 1 > x_n^2 > n$$, đến đây, tiến hành quy nạp ta sẽ gặp bước cuối ở trường hợp:

1. Chứng minh $$x_{n+1}^2 = \frac{n^2}{x_n^2} + \frac{x_n^2}{n^2} + 2 \ge \frac{n^2}{n+1} + \frac{n+1}{n^2} + 2$$ và cần chứng minh $$\frac{n^2}{n+1} + \frac{n+1}{n^2} + 2 \ge n + 1$$.
2. Chứng minh $$x_{n+1}^2 = \frac{n^2}{x_n^2} + \frac{x_n^2}{n^2} + 2 \le \frac{n^2}{n} + \frac{n+1}{n^2} + 2 \le n + 2$$.

Ta cần điều chỉnh các bước quy nạp lại. Đánh giá ở 2) chưa chặt do ta ghép cả hai đầu đánh giá của $$x_n$$ vào. Việc này có thể điều chỉnh bằng cách xét hàm số

$$f(x) = \frac{n}{x} + \frac{x}{n}, \quad x \in \left[\sqrt{n}, \sqrt{n + 1}\right],$$

thì hàm số này nghịch biến với $$n \ge 4$$. Điều này cho phép đánh giá

$$x_{n+1}^2 = (f(x_n))^2 \le \left(f\left(\sqrt{n}\right)\right)^2 = n + \frac{1}{n} + 2, \tag{1}$$

và tất nhiên vẫn chưa đủ để suy ra $$x_{n+1}^2 \le n + 2$$.

Nếu quan sát 2) và đánh giá (1), ta có thể điều chỉnh để (1) đúng thông qua đánh giá $$n + 2 \ge x_n^2 \ge n$$. Nhưng khi ấy, đánh giá này lại làm cho 1) sai. Nghĩa là phải thêm vào $$x_n \le \sqrt{n + 1 + \text{?}}$$ một lượng phù hợp để vừa không ảnh hưởng đến 1) và vừa cho 2) đúng hoặc ngược lại.

Ta xét thử

$$x_{n+1}^2 = (f(x_n))^2 \le \left(f\left(\sqrt{n}\right)\right)^2 = n + \frac{1}{n} + 2,$$

thì chỉ cần sửa lại đánh giá trở thành

$$x_{n+1}^2 \le n + 2 + \frac{1}{n}$$

là được. Hay khác đi, ta cần chứng minh

$$n \le x_n^2 \le n + 1 + \frac{1}{n - 1}, \quad \forall n \ge 2.$$

Khi đó, ở bước cuối của quy nạp, ta cần chứng minh hai kết quả (với phương pháp dùng hàm số như đã kể trên để làm chặt đánh giá):

1. Chứng minh $$x_{n+1}^2 = (f(x_n))^2 \le \left(f\left(\sqrt{n}\right)\right)^2 = n + 2 + \frac{1}{n}, \quad \forall n \ge 4$$.
2. Chứng minh $$x_{n+1}^2 = (f(x_n))^2 \ge \left(f\left(\sqrt{n + 1 + \frac{1}{n - 1}}\right)\right)^2 = \frac{n^2}{n + 1 + \frac{1}{n - 1}} + \frac{n + 1 + \frac{1}{n - 1}}{n^2} + 2 \ge n + 1$$.

Vậy, bổ sung các bước còn lại của phương pháp quy nạp toán học, ta đưa đến kết quả

$$n \le x_n^2 \le n + 1 + \frac{1}{n - 1}, \quad \forall n \ge 2.$$

**Kết quả 1.4.** Chứng minh $$\lim \frac{x_n}{\sqrt{n}} = 1$$.

Kết quả này hướng ta đến vấn đề đánh giá chặt hơn

$$n + \frac{1}{n - 2} \le x_n^2 \le n + 1 + \frac{1}{n - 1}, \quad \forall n \ge 3.$$

Vậy quay lại 1), ta có đánh giá

$$x_{n+1}^2 = (f(x_n))^2 \le \left(f\left(\sqrt{n + \frac{1}{n - 2}}\right)\right)^2 = \frac{n^2}{n + \frac{1}{n - 2}} + \frac{n + \frac{1}{n - 2}}{n^2} + 2.$$

Và cần chứng minh

$$\frac{n^2}{n + \frac{1}{n - 2}} + \frac{n + \frac{1}{n - 2}}{n^2} + 2 < n + 2 + \frac{1}{n}, \quad \forall n \ge 4,$$

và đánh giá này có thể chứng minh là đúng. Kết quả này dẫn đến:

**Kết quả 1.5.** Chứng minh rằng

$$\lim \left(\sum_{i=3}^{n} x_i^2 - \frac{1}{2} n(n + 1)\right) = +\infty.$$

Ở đây, tôi tính thêm giá trị $$\sqrt{n}\left(x_n - \sqrt{n}\right)$$ ở cột cuối:

| $$n$$ | $$x_n$$ | $$\sqrt{n}$$ | $$\frac{x_n}{\sqrt{n}}$$ | Cận trên | Cận dưới | $$\sqrt{n}(x_n - \sqrt{n})$$ |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 398 | 19.96249917 | 19.9499 | 1.000629668 | 19.97504741 | 19.95 | 0.250608 |
| 399 | 19.98754045 | 19.975 | 1.000628591 | 20.00006281 | 19.97505 | 0.250808 |
| 400 | 20.01253023 | 20 | 1.000626512 | 20.02504697 | 20.00006 | 0.250605 |
| 401 | 20.03750894 | 20.025 | 1.000625446 | 20.05 | 20.02505 | 0.250804 |
| 402 | 20.06243653 | 20.0499 | 1.000623387 | 20.07492201 | 20.05 | 0.250602 |
| 1023 | 31.99219733 | 31.9844 | 1.000244687 | 32.00001529 | 31.98439 | 0.250314 |
| 1024 | 32.00781987 | 32 | 1.000244371 | 32.01563645 | 32.00002 | 0.250236 |
| 1025 | 32.02343968 | 32.0156 | 1.000244209 | 32.03125 | 32.01564 | 0.250314 |

Điều này cho phép dự đoán

$$\lim \sqrt{n}\left(x_n - \sqrt{n}\right) = \frac{1}{4},$$

và so với đánh giá tìm được ở phần trên thì

$$\sqrt{n}\left(\sqrt{n + \frac{1}{n - 2}} - \sqrt{n}\right) < \sqrt{n}\left(x_n - \sqrt{n}\right) < \sqrt{n}\left(\sqrt{n + 1 + \frac{1}{n - 2}} - \sqrt{n}\right) < \frac{1}{2}.$$

Hay cho phép dự đoán một kết quả chặt hơn là

$$\sqrt{n + \frac{1}{2} + \text{?}} \le x_n \le \sqrt{n + \frac{1}{2} + \text{??}}$$

với $$n$$ đủ lớn. Phần đánh giá này xin dành cho bạn đọc.

**Bài toán 3.** Ta xét một dãy rất quen thuộc đã xuất hiện trong khá nhiều kì thi:

$$(x_n): \quad \begin{cases} x_1 = 2 \\ x_{n+1} = x_n + \dfrac{n}{x_n} \end{cases}$$

Một kết quả thường thấy nhất là:

**Kết quả 1.6.** Chứng minh rằng

$$n \le x_n \le n + \frac{1}{n}, \quad \forall n = 1, 2, 3, \dots$$

Đánh giá trên có thể chứng minh dễ dàng qua quy nạp, lưu ý mấu chốt là kĩ thuật xét hàm như đã nói ở bài toán 2 mới có thể chứng minh được vấn đề. Đánh giá

$$x_{n+1} \ge n + \frac{n}{n + \frac{1}{n}},$$

là chưa đủ chặt và thay vào đó là

$$x_{n+1} \ge f(n) = n + \frac{n}{n} \quad \text{với} \quad f(x) = x + \frac{n}{x},$$

đồng biến trên $$[n, +\infty)$$ sẽ giúp giải quyết bài toán.

Mặt khác, thử xét một đại lượng $$y_n$$ để xây dựng một kết quả chặt hơn là

$$x_n \ge n + y_n, \quad \forall n = 1, 2, 3, \dots$$

điều này kéo theo cần đánh giá

$$f(n + y_n) = n + y_n + \frac{n}{n + y_n} \ge n + y_{n+1} \iff y_n + \frac{n}{n + y_n} \ge 1 + y_{n+1} \iff y_n - y_{n+1} \ge \frac{y_n}{n + y_n}. \tag{2}$$

Ở đây, ta thử chọn $$y_n = f(n)$$ với $$f(n)$$ là hàm nghịch biến, có thể xét kết quả đơn giản nhất là

$$y_n = \frac{1}{n^2}, \quad \forall n = 1, 2, 3, \dots$$

và (2) cho ta

$$\frac{1}{n^2} - \frac{1}{(n + 1)^2} \ge \frac{1}{n^3 + 1}, \quad \forall n \ge 1.$$

Đánh giá này được chứng minh là đúng.

**Kết quả 1.7.** Tính $$\lim \sqrt{n}(x_n - n)$$.

Ở đây, ta tính 20 giá trị đầu:

| $$n$$ | $$x_n$$ | $$n + \frac{1}{n}$$ | $$1 + \frac{1}{2n}$$ |
| ---: | ---: | ---: | ---: |
| 1 | 2 | 2 | 1.5 |
| 2 | 2.5 | 2.5 | 2.25 |
| 3 | 3.3 | 3.33333 | 3.16667 |
| 4 | 4.20909 | 4.25 | 4.125 |
| 5 | 5.15941 | 5.2 | 5.1 |
| 6 | 6.12852 | 6.16667 | 6.08333 |
| 7 | 7.10755 | 7.14286 | 7.07143 |
| 8 | 8.09242 | 8.125 | 8.0625 |
| 9 | 9.081 | 9.11111 | 9.05556 |
| 10 | 10.0721 | 10.1 | 10.05 |
| 11 | 11.0649 | 11.0909 | 11.0455 |
| 12 | 12.0591 | 12.0833 | 12.0417 |
| 13 | 13.0542 | 13.0769 | 13.0385 |
| 14 | 14.05 | 14.0714 | 14.0357 |
| 15 | 15.0464 | 15.0667 | 15.0333 |
| 16 | 16.0434 | 16.0625 | 16.0313 |
| 17 | 17.0407 | 17.0588 | 17.0294 |
| 18 | 18.0383 | 18.0556 | 18.0278 |
| 19 | 19.0362 | 19.0526 | 19.0263 |
| 20 | 20.0343 | 20.05 | 20.025 |

Một kết quả đáng quan tâm là

$$x_n > n + \frac{1}{2n}, \quad n = 1, 2, \dots, 20,$$

nhưng kết quả tổng quát khó có thể chứng minh quy nạp vì nó sẽ làm cho đánh giá ở (2) là sai khi cho $$y_n = \frac{1}{2n}$$. Và đặc biệt, thay đổi giá trị $$x_1 = 1{,}5$$ thì đánh giá này không còn đúng. Nghĩa là một đánh giá phụ thuộc vào giá trị đầu của $$x_1$$.

Đặt

$$x_n = n + y_n \implies y_{n+1} = y_n - 1 + \frac{n}{n + y_n}.$$

Xét hàm số

$$f(x) = x - 1 + \frac{n}{x + n}, \quad \text{với } n \in \mathbb{Z}^+.$$

Vì $$f'(0) = 1 - \frac{1}{n}$$, nên dùng kết quả về bất đẳng thức tiếp tuyến, ta chứng minh

$$\begin{aligned}
f(x) \ge \left(1 - \frac{1}{n}\right)x
&\iff x - 1 + \frac{n}{x + n} \ge \left(1 - \frac{1}{n}\right)x \\
&\iff \frac{x}{n} - \frac{x}{x + n} \ge 0.
\end{aligned}$$

Và bất đẳng thức này đúng với mọi $$x > 0$$. Điều này suy ra

$$y_{n+1} \ge \left(1 - \frac{1}{n}\right)y_n, \quad \forall n = 1, 2, 3, \dots$$

hay suy ra

$$y_{n+1} \ge \frac{1}{n} y_2 = \frac{1}{2n}, \quad \forall n > 1 \implies x_n \ge n + \frac{1}{2(n - 1)}, \quad \forall n > 1.$$

Từ đây suy ra điều cần chứng minh.

**Kết quả 1.8.** Chứng minh rằng

$$\lim \left(\sum_{i=1}^{n} x_i - \frac{1}{2}n(n + 1)\right) = +\infty.$$

**Kết quả 1.9.** Chứng minh rằng dãy số $$u_n = n(x_n - n)$$ có giới hạn hữu hạn là $$L$$ và $$L > \frac{1}{2}$$.

Ta thấy rằng, các đánh giá trên sinh ra đa phần từ tính toán các số hạng đầu và dự đoán mang tính ước lượng thông qua sự xuất hiện của $$n$$ trong dãy số. Phần tiếp theo, tôi thử liên kết dãy số với hàm số và các công cụ đánh giá trên đó.

**Bài toán 4.** Dãy số $$(u_n)$$ xác định bởi

$$u_1 = 1, \quad u_{n+1} = \sqrt{u_n + n}, \quad \forall n = 1, 2, 3, \dots$$

**Kết quả 1.10.** Tính $$\lim \frac{u_n}{\sqrt{n}}$$ và $$\lim \left(u_n - \sqrt{n}\right)$$.

Để chứng minh ý đầu, ta cần quy nạp

$$\sqrt{n - 1} \le u_n \le \sqrt{n + \sqrt{n}}, \quad \forall n = 1, 2, 3, \dots$$

Chỉ cần chứng minh quy nạp vế phải, hay chứng minh

$$\sqrt{\sqrt{n + \sqrt{n}} + n} \le \sqrt{n + 1 + \sqrt{n + 1}} \iff \sqrt{n + \sqrt{n}} \le 1 + \sqrt{n + 1} \iff \sqrt{n} \le 2\sqrt{n + 1} + 2.$$

Điều này đúng với mọi giá trị $$n$$ nguyên dương. Từ đây cho ta $$\lim \frac{u_n}{\sqrt{n}} = 1$$.

Ý sau, thử xem xét phương pháp này. Xét hàm số

$$f(x) = \sqrt{x + n} \implies f(0) = \sqrt{n}, \quad f'(0) = \frac{1}{2\sqrt{n}}, \quad f''(0) = -\frac{1}{4n\sqrt{n}}.$$

Sử dụng khai triển Maclaurin, ta có

$$\sqrt{n} + \frac{1}{2\sqrt{n}} \cdot x - \frac{1}{4n\sqrt{n}} \cdot x^2 \le f(x) \le \sqrt{n} + \frac{1}{2\sqrt{n}} \cdot x, \quad \forall x > 0.$$

Từ đây cho phép đánh giá

$$\frac{1}{2}\frac{u_n}{\sqrt{n}} - \frac{1}{4n\sqrt{n}} u_n^2 \le u_{n+1} - \sqrt{n} \le \frac{1}{2}\frac{u_n}{\sqrt{n}}, \quad \forall n > 1,$$

đồng thời chú ý $$\lim \frac{u_n}{\sqrt{n}} = 1$$, điều này suy ra

$$\lim \left(u_n - \sqrt{n}\right) = \frac{1}{2}.$$

Rõ ràng, đánh giá này khá hữu hiệu trong việc tính giới hạn của một dãy sinh ra từ dãy ban đầu và cách sử dụng định lý kẹp không phức tạp như ở trên.

**Bài toán 5.** Cho dãy số $$(x_n)$$ xác định bởi

$$x_1 = 1, \quad x_{n+1} = \sin x_n.$$

Không khó để chỉ ra $$\lim x_n = 0$$ và đồng thời dùng khai triển Maclaurin cho phép đánh giá

$$x - \frac{x^3}{6} \le \sin x \le x - \frac{x^3}{6} + \frac{x^5}{24}, \quad \forall x > 0.$$

Điều này suy ra

$$\lim \frac{x_n - x_{n+1}}{x_n^3} = \frac{1}{6},$$

và kết quả này khó có thể suy ra từ định lý kẹp.

Hơn nữa, ta có thể tìm một lượng $$(y_n)$$ phù hợp để $$\lim x_n y_n = L \neq 0$$. Từ đánh giá

$$\lim \frac{x_n - x_{n+1}}{x_n^3} = \frac{1}{6} \quad \text{và kết quả} \quad \lim \frac{x_{n+1}}{x_n} = 1,$$

cho ta ý tưởng xét

$$\frac{1}{x_{n+1}^2} - \frac{1}{x_n^2} = \frac{(x_n - x_{n+1})(x_{n+1} + x_n)}{x_n^2 x_{n+1}^2},$$

suy ra

$$\lim \left(\frac{1}{x_{n+1}^2} - \frac{1}{x_n^2}\right) = \lim \left(\frac{x_n - x_{n+1}}{x_n^3} \cdot \frac{x_n + x_{n+1}}{x_{n+1}} \cdot \frac{x_n}{x_{n+1}}\right) = \frac{1}{3}.$$

Áp dụng định lý Stolz ta có

$$\lim \frac{1}{n x_n^2} = \frac{1}{3} \implies \lim \sqrt{n} \cdot x_n = \sqrt{3}.$$

Qua các bài toán trên, phân tích cách tìm những đánh giá hợp lý trên một dãy số, ta rút ra một số kinh nghiệm qua việc chặn hoặc ước lượng một cách hợp lý những đại lượng phù hợp.
