---
layout: epsilon_article
issue_slug: "so-21"
slug: "06-toan-go-dong-dan-toi-bai-toan-tinh-tong-huu-han-trong-cac-sach-toan-han-nom"
section: "Lịch sử toán học"
title: "Toán Gò Đống - Dẫn tới bài toán tính tổng hữu hạn trong các sách toán Hán Nôm"
author: "Phạm Văn Hoằng, Phạm Vũ Lộc, Trần Đại An, Đoàn Thị Lệ, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Thị Ánh Tuyết"
pages: "54–73"
year: 2022
lang: vi
permalink: /epsilon/so-21/toan-go-dong-dan-toi-bai-toan-tinh-tong-huu-han-trong-cac-sach-toan-han-nom/
---

*Phạm Văn Hoằng (Trường Đại học Giáo dục, Đại học Quốc gia Hà Nội), Phạm Vũ Lộc (Trung tâm Vũ trụ Việt Nam, Viện Hàn lâm Khoa học và Công nghệ Việt Nam), Trần Đại An (Nghiên cứu sinh, Đại học Sư phạm Hà Nội), Đoàn Thị Lệ (Nghiên cứu sinh, National Tsing-Hua University, Taiwan), Tạ Duy Phượng (Cộng tác viên Viện Toán học, Viện Hàn lâm Khoa học và Công nghệ Việt Nam), Cung Thị Kim Thành, Phan Thị Ánh Tuyết (Thạc sĩ Hán Nôm)*

Bài toán gò đống là dạng toán tính tổng hữu hạn xuất hiện phổ biến trong các thư tịch toán học cổ Trung Hoa từ thế kỉ XI–XVII (xem [4], [6]) và trong các sách toán Hán Nôm của Việt Nam [1]–[3]. Tên gọi "toán gò đống" bắt nguồn từ bài toán thực tế xếp hộp, gạch, quả hoặc đạn thành các khối chồng lớp:

- **Gò** (đống cụt): xếp từ đáy hình vuông, tam giác đều hoặc chữ nhật lên trên $$k$$ lớp, mỗi cạnh của lớp trên giảm đi 1 đơn vị so với lớp dưới, dừng lại trước khi lên đến đỉnh nhọn (mỗi mặt bên có dạng hình thang cân).
- **Đống** (đống nhọn): xếp tương tự từ dưới lên trên cho đến tận đỉnh chỉ còn 1 vật hoặc 1 hàng. Đáy có thể là 1 hàng (đống dựa tường), hình vuông, tam giác đều hoặc hình chữ nhật.

Trong bài viết này, chúng tôi trình bày các dạng toán gò đống trích từ ba tác phẩm Hán Nôm [1]–[3] kết hợp đối chiếu với cách giải trong sách cổ và chứng minh bằng ngôn ngữ toán học hiện đại.

## 1. Dạng toán 1: Xếp vật thành đống dựa tường

### 1.1. Đống nhọn dựa tường

Nguyễn Hữu Thận ([2], Quyển 6, tờ 49a–49b) và Trình Đại Vị ([5], trang 13a) mô tả khối vật xếp một chiều dựa tường: từ đáy lên đỉnh, mỗi tầng giảm 1 vật cho đến tầng ngọn còn 1 vật, nên số tầng bằng đúng số vật ở tầng đáy. Quy tắc cổ mô phỏng diện tích tam giác: lấy số vật ở đáy cộng thêm 1, rồi nhân với số vật ở đáy và chia đôi.

![Mô hình Đống nhọn dựa tường](/public/epsilon/so-21/figures/fig06-1.svg)

**Bài toán tổng quát.** Tính tổng $$S_n = a_1 + a_2 + \dots + a_n$$ của cấp số cộng gồm $$n$$ số hạng với công sai $$d = 1$$ ($$a_{i+1} = a_i + 1$$). Ta có công thức:

$$S_n = \frac{(a_1 + a_n) \times n}{2}. \tag{1}$$

*Chứng minh.* Vì $$a_i + a_{n-i+1} = (a_1 + i - 1) + (a_n - i + 1) = a_1 + a_n$$ nên

$$2S_n = (a_1 + \dots + a_n) + (a_n + \dots + a_1) = n(a_1 + a_n) \implies S_n = \frac{(a_1 + a_n)n}{2}.$$

Trường hợp đặc biệt ($$a_1 = 1, a_n = n$$):

$$S_n = 1 + 2 + \dots + n = \frac{n(n + 1)}{2}. \tag{2}$$

- **Bài toán 1 ([5], tờ 13b).** Đống nhọn dựa tường có chân đáy rộng 18 cái. Tổng số cái là:
  $$S_{18} = 1 + 2 + \dots + 18 = \frac{18 \times 19}{2} = 171.$$
- **Bài toán 2 ([1], tờ 17a).** Các bao gạo xếp dựa tường, chân đáy 25 bao. Tổng số bao gạo là:
  $$S_{25} = 1 + 2 + \dots + 25 = \frac{25 \times 26}{2} = 325.$$
- **Bài toán 3 ([1], tờ 17a; [3], tờ 95b).** Đống gạch dưới chân có 38 viên (Hình 2 minh họa với $$n = 8$$). Tổng số gạch là:
  $$S_{38} = 1 + 2 + \dots + 38 = \frac{38 \times 39}{2} = 741.$$

![Xếp gạch thành bức tường](/public/epsilon/so-21/figures/fig06-2.svg)

- **Bài toán 4 ([3], tờ 96a–96b; [2], Quyển 6, tờ 57).** Đống quả một mặt có chân đáy 12 quả. Tổng số quả là:
  $$S_{12} = 1 + 2 + \dots + 12 = \frac{12 \times 13}{2} = 78.$$

### 1.2. Đống cụt dựa tường

Khi đống xếp không lên đến đỉnh nhọn (tầng trên cùng còn $$a_1$$ vật, tầng dưới cùng có $$a_n$$ vật), số tầng là $$n = a_n - a_1 + 1$$. Áp dụng (1) (mô phỏng diện tích hình thang), tổng số vật là:

$$S_n = \frac{a_1 + a_n}{2} \times (a_n - a_1 + 1). \tag{3}$$

![Xếp vật thành đống cụt](/public/epsilon/so-21/figures/fig06-3.svg)

- **Bài toán 5 ([5], tờ 13b–14a).** Đống cụt có đáy dưới 7 cái, tầng trên 3 cái (thiếu 2 tầng trên). Tổng số cái là:
  $$S = 7 + 6 + 5 + 4 + 3 = \frac{(7 + 3) \times (7 - 3 + 1)}{2} = 25.$$
- **Bài toán 6 ([1], tờ 17b).** Đống đấu đất đầu bằng có chân rộng 9 đấu, đỉnh rộng 4 đấu. Số tầng là $$9 - 4 + 1 = 6$$, tổng số đấu là:
  $$S = \frac{(9 + 4) \times (9 - 4 + 1)}{2} = 39.$$
- **Bài toán 7 ([9], Ví dụ 14, trang 20).** Các ống sắt xếp theo quy luật hàng trên cùng 5 ống, hàng dưới cùng 20 ống, mỗi hàng dưới nhiều hơn hàng liền trên 1 ống. Tổng số ống là:
  $$S = 5 + 6 + \dots + 20 = \frac{(5 + 20) \times (20 - 5 + 1)}{2} = 200.$$

![Minh họa 4 hàng trên cùng](/public/epsilon/so-21/figures/fig06-4.svg)

## 2. Dạng toán 2: Gò đống có đáy là hình vuông

### 2.1. Đống có đáy là hình vuông

Các vật hình cầu xếp thành chóp đáy vuông cạnh $$n$$, mỗi tầng trên giảm 1 vật mỗi cạnh cho đến đỉnh còn 1 viên. Tổng số vật là tổng các bình phương:

$$S_n = 1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)\left(n + \frac{1}{2}\right)}{3} = \frac{n(n + 1)(2n + 1)}{6}. \tag{4}, \tag{5}$$

Trong lịch sử, Dương Huy (năm 1274, [6], trang 303) đã đưa ra công thức (4), và cuối thế kỉ XVII Du Zhigeng đã chứng minh hình học bằng cách ghép 3 khối chóp vuông cạnh $$n$$ cùng một phần phụ thành hình hộp chữ nhật kích thước $$n \times (n + 1) \times \left(n + \frac{1}{2}\right)$$.

- **Bài toán 8 ([5], tờ 14b; [2], Quyển 6, tờ 49b).** Đống hình vuông bốn mặt đáy đều 12 viên. Tổng số viên là:
  $$S_{12} = \frac{12 \times 13 \times \left(12 + \frac{1}{2}\right)}{3} = 650.$$
- **Bài toán 9 ([1], tờ 18a).** Đống đá nhọn bốn mặt có đáy rộng 13 viên. Tổng số viên đá là:
  $$S_{13} = \frac{13 \times 14 \times \left(13 + \frac{1}{2}\right)}{3} = 819.$$

### 2.2. Gò có đáy là hình vuông

Xét khối chóp cụt đáy vuông có cạnh đáy dưới là $$n$$ và cạnh đáy trên là $$m$$ ($$1 \le m \le n$$). Tổng số vật là:

$$S = m^2 + (m + 1)^2 + \dots + n^2 = \frac{\left(m^2 + n^2 + mn + \frac{n - m}{2}\right)(n - m + 1)}{3}. \tag{6}$$

*Chứng minh.* Đặt $$S = \sum_{i=0}^{n-m} (m + i)^2$$. Ta có:

$$\begin{aligned}
S &= \sum_{i=0}^{n-m} m^2 + 2m \sum_{i=0}^{n-m} i + \sum_{i=0}^{n-m} i^2 \\
&= m^2(n - m + 1) + 2m \frac{(n - m)(n - m + 1)}{2} + \frac{(n - m)(n - m + 1)\left(n - m + \frac{1}{2}\right)}{3} \\
&= \left(3m^2 + 3m(n - m) + (n - m)\left(n - m + \frac{1}{2}\right)\right) \frac{n - m + 1}{3} \\
&= \frac{\left(m^2 + n^2 + mn + \frac{n - m}{2}\right)(n - m + 1)}{3}.
\end{aligned}$$

Ngoài ra, có thể tính bằng hiệu hai đống nhọn ("toàn tích" trừ "hư tích"): $$S = S_n - S_{m-1}$$. Khi $$m = 1$$, công thức (6) trở về (4).

- **Bài toán 10 ([2], Quyển 6, tờ 49b).** Gò đáy vuông có chiều rộng trên 7 viên gạch, chiều rộng dưới 12 viên. Áp dụng (6) với $$m = 7, n = 12$$:
  $$S = \frac{\left(7^2 + 12^2 + 7 \times 12 + \frac{12 - 7}{2}\right)(12 - 7 + 1)}{3} = 559.$$
  (Kiểm tra trực tiếp: $$7^2 + 8^2 + 9^2 + 10^2 + 11^2 + 12^2 = 559$$.)

## 3. Dạng toán 3: Gò đống có đáy tam giác

### 3.1. Đống có đáy tam giác

Xếp vật thành hình chóp đáy tam giác đều cạnh $$n$$, mỗi tầng thứ $$k$$ ($$1 \le k \le n$$) có $$S_k = \frac{k(k + 1)}{2}$$ vật. Tổng số vật của đống $$n$$ tầng là:

$$S_{\Sigma n} = \sum_{k=1}^n \frac{k(k + 1)}{2} = \frac{n(n + 1)(n + 2)}{6}. \tag{7}$$

*Chứng minh.* Bằng quy nạp, giả sử (7) đúng với $$n$$, khi đó

$$S_{\Sigma(n+1)} = \frac{n(n + 1)(n + 2)}{6} + \frac{(n + 1)(n + 2)}{2} = \frac{(n + 1)(n + 2)(n + 3)}{6}.$$

Hoặc biến đổi trực tiếp từ tổng $$\sum i$$ và $$\sum i^2$$:

$$S_{\Sigma n} = \frac{1}{2}\sum_{i=1}^n (i^2 + i) = \frac{1}{2}\left(\frac{n(n + 1)(2n + 1)}{6} + \frac{n(n + 1)}{2}\right) = \frac{n(n + 1)(n + 2)}{6}.$$

- **Bài toán 11 ([5], trang 14a).** Đống quả đáy tam giác cạnh đáy 7 quả. Áp dụng (7) với $$n = 7$$:
  $$S_{\Sigma 7} = \frac{7 \times 8 \times 9}{6} = 84.$$
- **Bài toán 12 ([2], Quyển 6, tờ 49b).** Tam giác xếp tầng nhọn mỗi cạnh đáy 5 viên. Tổng số viên là:
  $$S_{\Sigma 5} = \frac{5 \times 6 \times 7}{6} = 35.$$
- **Bài toán 13 ([1], trang 18b).** Đống quả đáy tam giác rộng mỗi mặt 18 quả. Tổng số quả là:
  $$S_{\Sigma 18} = \frac{18 \times 19 \times 20}{6} = 1140.$$

### 3.2. Gò có đáy tam giác

Khi xếp chóp cụt đáy tam giác với cạnh đáy trên là $$m$$ và cạnh đáy dưới là $$n$$ ($$1 \le m \le n$$), tổng số quả là:

$$S = (m^2 + n^2 + mn + 2n + m) \times \frac{n - m + 1}{6}. \tag{8}$$

*Chứng minh.* Ta có:

$$\begin{aligned}
S &= \frac{1}{2}\sum_{i=0}^{n-m} (m + i)(m + i + 1) = \frac{1}{2}\sum_{i=0}^{n-m} \bigl((m^2 + m) + (2m + 1)i + i^2\bigr) \\
&= \frac{1}{2}\left((m^2 + m)(n - m + 1) + (2m + 1)\frac{(n - m)(n - m + 1)}{2} + \frac{(n - m)(n - m + 1)(2(n - m) + 1)}{6}\right) \\
&= \frac{n - m + 1}{12}\bigl(6(m^2 + m) + 3(2m + 1)(n - m) + (n - m)(2(n - m) + 1)\bigr) \\
&= (m^2 + n^2 + mn + 2n + m) \times \frac{n - m + 1}{6}.
\end{aligned}$$

Cũng có thể tính theo "toàn tích" trừ "hư tích": $$S = S_{\Sigma n} - S_{\Sigma(m-1)}$$. Khi $$m = 1$$, (8) trở về (7).

- **Bài toán 14 ([2], Quyển 6, tờ 49b).** Tam giác xếp nửa tầng có chiều rộng trên 4 viên, dưới 9 viên. Áp dụng (8) với $$m = 4, n = 9$$:
  $$S = (4^2 + 9^2 + 4 \times 9 + 2 \times 9 + 4) \times \frac{9 - 4 + 1}{6} = 155.$$
  (Hoặc $$S_{\Sigma 9} - S_{\Sigma 3} = 165 - 10 = 155$$.)
- **Bài toán 15 ([5], tờ 14b; [1], tờ 18b).** Gò quả tam giác cụt có mặt trên rộng 5 cái, đáy rộng 12 cái. Tổng số quả là:
  $$S = (5^2 + 12^2 + 5 \times 12 + 2 \times 12 + 5) \times \frac{12 - 5 + 1}{6} = 344.$$
  (Hoặc $$S_{\Sigma 12} - S_{\Sigma 4} = 364 - 20 = 344$$.)

## 4. Dạng toán 4: Gò đống có đáy là chữ nhật

### 4.1. Đống có đáy là chữ nhật

Xếp đống có đáy là hình chữ nhật kích thước $$m \times n$$ ($$m \le n$$), mỗi tầng lên trên giảm 1 đơn vị ở mỗi chiều cho tới tầng trên cùng chỉ còn 1 hàng gồm $$h = n - m + 1$$ vật. Tổng số vật là:

$$S = \sum_{i=1}^m i(n - m + i) = \frac{1}{3}m(m + 1)\left(\frac{n - m}{2} + \frac{1}{2} + n\right) = \frac{1}{6}m(m + 1)(3n - m + 1). \tag{9}$$

Nếu biểu diễn qua chiều dài trên $$h = n - m + 1$$, công thức (9) viết thành dạng (10) của Nguyễn Hữu Thận:

$$S = \frac{(2n + h)m^2 + (2n + h)m}{6}. \tag{10}$$

*Chứng minh (9).*

$$\begin{aligned}
S &= \sum_{i=1}^m \bigl((n - m)i + i^2\bigr) = (n - m)\frac{m(m + 1)}{2} + \frac{m(m + 1)\left(m + \frac{1}{2}\right)}{3} \\
&= \left(\frac{n - m}{2} + \frac{m + \frac{1}{2}}{3}\right)m(m + 1) = \frac{1}{3}m(m + 1)\left(\frac{n - m}{2} + \frac{1}{2} + n\right) = \frac{1}{6}m(m + 1)(3n - m + 1).
\end{aligned}$$

- **Bài toán 16 ([5], tờ 13a; [1], tờ 18a–18b).** Đống bình rượu đáy rộng 8 cái, dài 13 cái. Áp dụng (9) với $$m = 8, n = 13$$:
  $$S = \frac{1}{6} \times 8 \times 9 \times (3 \times 13 - 8 + 1) = 384.$$
- **Bài toán 17 ([2], Quyển 6, tờ 49a).** Hình trụ vuông xếp tầng nhọn có đáy dài 12 viên, rộng 8 viên. Áp dụng (9) hoặc (10) với $$m = 8, n = 12, h = 5$$:
  $$S = \frac{(2 \times 12 + 5) \times 8 \times 8 + (2 \times 12 + 5) \times 8}{6} = 348.$$
- **Bài toán 18 ([5], trang 15b).** Đống mặt ngang dưới rộng 10 cái, mặt trước dưới rộng 12 cái, trên rộng 3 cái (dữ kiện "trên rộng 1 cái" ở mặt ngang là thừa). Với $$m = 10, n = 12, h = 3$$:
  $$S = \frac{(2 \times 12 + 3) \times 10 \times 10 + (2 \times 12 + 3) \times 10}{6} = 495.$$

### 4.2. Gò có đáy là chữ nhật

Xếp đống cụt (hình trụ vuông xếp nửa tầng) có đáy dưới chữ nhật $$m \times n$$ và đáy trên chữ nhật $$k \times h$$ (với $$m - k = n - h$$). Tổng số vật là:

$$S = \bigl((2k + m)h + (2m + k)n + m - k\bigr) \times \frac{m - k + 1}{6} \tag{11}$$

hoặc viết đối xứng lại:

$$S = \bigl((2h + n)k + (2n + h)m + n - h\bigr) \times \frac{n - h + 1}{6}. \tag{12}$$

*Chứng minh.*

$$\begin{aligned}
S &= \sum_{i=0}^{m-k} (k + i)(h + i) = kh(m - k + 1) + (k + h)\frac{(m - k)(m - k + 1)}{2} + \frac{(m - k)(m - k + 1)(2(m - k) + 1)}{6} \\
&= \bigl(6kh + 3(k + h)(m - k) + (m - k)(2m - 2k + 1)\bigr)\frac{m - k + 1}{6} \\
&= \bigl(3kh - km + 3hm + 2m^2 - k^2 + m - k\bigr)\frac{m - k + 1}{6} \\
&= \bigl((2k + m)h + (2m + k)(m - k + h) + m - k\bigr)\frac{m - k + 1}{6} \\
&= \bigl((2k + m)h + (2m + k)n + m - k\bigr)\frac{m - k + 1}{6}.
\end{aligned}$$

Khi $$k = 1$$ thì $$h = n - m + 1$$ và (11) trở về (9).

- **Bài toán 19 ([2], Quyển 6, tờ 49b).** Hình trụ vuông xếp nửa tầng có chiều dài dưới 12 viên, chiều dài trên 7 viên, chiều rộng dưới 8 viên, chiều rộng trên 3 viên ($$m = 8, k = 3, n = 12, h = 7$$). Áp dụng (12):
  $$S = \bigl((2 \times 7 + 12) \times 3 + (2 \times 12 + 7) \times 8 + 12 - 7\bigr) \times \frac{12 - 7 + 1}{6} = 331.$$
- **Bài toán 20 ([5], tờ 15b–16a; [1], tờ 19a; [3], tờ 97a–97b).** Đống bình rượu trên dài 25 cái, rộng 12 cái, dưới dài 30 cái, rộng 17 cái, cao 6 cái ($$n = 30, m = 17, h = 25, k = 12$$). Áp dụng (12):
  $$S = \bigl((2 \times 25 + 30) \times 12 + (2 \times 30 + 25) \times 17 + (30 - 25)\bigr) \times \frac{30 - 25 + 1}{6} = 2410.$$
  (Hoặc lấy toàn tích $$m = 17, n = 30$$ cho $$3774$$ trừ hư tích $$m = 11, n = 24$$ cho $$1364$$ cũng được $$2410$$.)

**Phụ lục (Công thức tính thể tích hình lăng trụ lệch).** Xét lăng trụ lệch có hai đáy là hai hình chữ nhật song song kích thước $$a_1 \times b_1$$ (đáy dưới) và $$a_2 \times b_2$$ (đáy trên), khoảng cách giữa hai đáy là $$h$$. Thể tích khối này là:

$$V = \bigl((2a_1 + a_2)b_1 + (2a_2 + a_1)b_2\bigr) \times \frac{h}{6}. \tag{13}$$

![Chứng minh công thức tính thể tích lăng trụ lệch](/public/epsilon/so-21/figures/fig06-5.svg)

*Chứng minh.* Chiếu đáy trên xuống đáy dưới sao cho $$a_1 = b + a_2 + d$$? Theo ký hiệu trên Hình 6 (với $$a_2 = b + a_1 + d$$ và $$b_1 = a + b_2 + c$$ khi đáy nhỏ chiếu vào trong hoặc phân chia theo các đoạn $$a, b, c, d$$): lăng trụ cụt được chia thành 9 phần gồm 1 hình hộp chữ nhật thể tích $$a_2 b_2 h$$, 4 lăng trụ tam giác có tổng thể tích $$\frac{1}{2}aha_2 + \frac{1}{2}bhb_2 + \frac{1}{2}cha_2 + \frac{1}{2}dhb_2$$ và 4 hình chóp đáy chữ nhật có tổng thể tích $$\frac{1}{3}abh + \frac{1}{3}bch + \frac{1}{3}cdh + \frac{1}{3}adh$$. Cộng lại và rút gọn cho ta công thức (13).

## Kết luận

Bài báo trình bày hệ thống các bài toán tính tổng hữu hạn xuất phát từ mô hình xếp vật trong ba sách toán Hán Nôm [1]–[3]. Người xưa thường đi từ các công thức thể tích hình học để suy ra công thức tính tổng bằng phương pháp cắt ghép hình thay vì quy nạp đại số. Những bài toán này vẫn mang lại nhiều giá trị sư phạm trong giảng dạy toán phổ thông ngày nay.

## Tài liệu tham khảo

[1] Phạm Gia Kỷ, *Đại thành toán học chỉ minh*, khoảng 1840, Thư viện Viện nghiên cứu Hán Nôm, A.1555.

[2] Nguyễn Hữu Thận, *Ý Trai toán pháp nhất đắc lục*, 1829, Thư viện Viện nghiên cứu Hán Nôm, Vhv.1184.

[3] Tạ Hữu Thường, *Thống tông toán pháp*, khoảng cuối thế kỉ XIX, Thư viện Quốc gia, Mã hiệu số hóa nlvnpf-0493, Mã kho R.1194.

[4] Dương Huy, *Dương Huy toán pháp*, Quách Thư Xuân (chủ biên), Trung Quốc khoa học kỹ thuật điển tịch thông vựng (Toán học - quyển 1), Nhà xuất bản Giáo dục Hà Nam, Trung Quốc, 1993.

[5] Trình Đại Vị, *Toán pháp thống tông*, Quách Thư Xuân (chủ biên), Trung Quốc khoa học kỹ thuật điển tịch thông vựng (Toán học - quyển 2, trang 1217–1346), Nhà xuất bản Giáo dục Hà Nam, Trung Quốc, 1993.

[6] Jean-Claude Martzloff, *History of Chinese Mathematics*, Springer-Verlag, Berlin, 1997, 2006.

[7] Ngô Hân, *Công thức vạn năng*, Tạp chí Toán học và Tuổi trẻ, số 37 (tháng 10, 1967), trang 13–16.

[8] E. I. Berezina, *Bản dịch và Chú giải Cửu chương toán thuật của Liu Hui*, Nghiên cứu lịch sử toán học, Tập 10, Moscow, 1957, trang 425–586 (tiếng Nga).

[9] Vũ Hữu Bình, *Toán 6, Cơ bản và nâng cao*, Tập 1, NXB Giáo dục, 2020.

[10] Tạ Duy Phượng và cộng sự, *Bài toán xếp vật dựa tường trong ba cuốn sách Hán Nôm dẫn đến bài toán tính tổng của dãy số tự nhiên*, Tạp chí Toán Tuổi thơ, Số 212+213 (2020–2021), trang 54–57.

[11] Trần Đại An và cộng sự, *Bài toán bó vật trong hai cuốn sách Hán Nôm dẫn đến bài toán tính tổng của cấp số cộng*, Tạp chí Toán học và Tuổi trẻ, Số 522 (12/2020), trang 33–36.

[12] Tạ Duy Phượng & nhóm nghiên cứu, *Về các dạng toán tính số vật xếp đống trong ba cuốn sách Hán Nôm*, Nghiên cứu Hán Nôm năm 2020, NXB Thế giới, 2020, trang 651–664.
