---
layout: epsilon_article
issue_slug: "so-12"
slug: "06-gia-thuyet-kepler-va-bai-toan-xep-cam"
section: "Hình học & Tổ hợp"
title: "Giả thuyết Kepler và bài toán xếp cam"
author: "Dương Đức Lâm"
pages: "39–46"
year: 2016
lang: vi
permalink: /epsilon/so-12/gia-thuyet-kepler-va-bai-toan-xep-cam/
---

*Dương Đức Lâm (University of Sussex, United Kingdom)*

## Giới thiệu

Johannes Kepler (nhà toán học, thiên văn học Đức thế kỷ 17) không chỉ nổi tiếng với các định luật chuyển động hành tinh mà còn để lại **giả thuyết Kepler** (1611) — một trong những bài toán lâu đời nhất của Hình học tổ hợp. Bài viết lược thuật lịch sử giả thuyết này, hành trình chứng minh của Thomas Hales cùng dự án Flyspeck, và các đột phá gần đây trong bài toán xếp cầu nhiều chiều.

## 1. Giả thuyết Kepler và vài nét lịch sử

Cuối thập niên 1590, Sir Walter Raleigh hỏi trợ lý là nhà toán học Thomas Harriot cách đếm số đạn pháo hình cầu xếp trong khoang tàu, từ đó Harriot đặt ra bài toán tối ưu mật độ xếp cầu trong không gian và trao đổi thư từ với Kepler. Năm 1611, trong tiểu luận *Strena Seu de Nive Sexangula* (*Bông tuyết sáu cánh*), Kepler mô tả hai cách xếp cầu chặt nhất trong $$\mathbb{R}^3$$: xếp kiểu lập phương tâm diện (kim tự tháp) và xếp kiểu lục giác, đồng thời phỏng đoán không có cách xếp nào đạt mật độ cao hơn:

$$\rho_3 = \frac{\pi}{3\sqrt{2}} \simeq 74\%.$$

*(Lưu ý: trong bản in gốc của bài viết, công thức bị in thiếu $$\pi$$ ở tử số thành $$\frac{1}{3\sqrt{2}}$$, nhưng hình minh họa kèm theo ghi đúng $$\frac{\pi}{\sqrt{18}} \approx 74\%$$.)*

Trong thực tế, việc xếp trái cây ngoài chợ hay đóng gói vật thể hình cầu đều tuân theo quy luật tối ưu tự nhiên này, nên giả thuyết Kepler còn được gọi là **bài toán xếp cam** hay **bài toán đóng gói hình cầu** (sphere packing problem).

## 2. Thomas Hales và hành trình tìm kiếm lời giải

Bài toán được Newton, Gauss quan tâm và được Hilbert xếp ở vị trí thứ 18 trong danh sách 23 bài toán nổi tiếng năm 1900. Sau khi chứng minh năm 1990–1993 của Wu-Yi Hsiang bị phát hiện có lỗ hổng, **Thomas Hales** (Đại học Michigan) sử dụng máy tính hỗ trợ và công bố lời giải năm 1998 gồm 250 trang cùng 3 GB dữ liệu tính toán gửi tạp chí *Annals of Mathematics*. Một hội đồng bình duyệt đặc biệt gồm 12 chuyên gia làm việc trong 4 năm nhưng không thể kiểm chứng hoàn toàn bằng tay; đến năm 2005 bài báo mới được đăng với ghi chú độ tin cậy khoảng 99%.

Để loại bỏ mọi nghi ngờ, Hales khởi xướng dự án **Flyspeck** (*Formal Proof of Kepler*, có sự tham gia của nhóm nghiên cứu tại Viện Toán học Hà Nội) nhằm hình thức hóa toàn bộ chứng minh bằng máy tính. Tháng 8/2014, trước thềm ICM Seoul, Hales tuyên bố Flyspeck đã hoàn thành. Dù vậy, nhiều nhà toán học vẫn kỳ vọng một chứng minh thuần túy khái niệm không phụ thuộc tính toán máy tính.

## 3. Bài toán xếp cam $$n$$ chiều

Ký hiệu $$\rho_n$$ là mật độ đóng gói hình cầu lớn nhất trong không gian $$n$$ chiều.

### 3.1. Trường hợp $$n = 1$$ hoặc $$2$$

- Với $$n = 1$$: các "quả cam" là đoạn thẳng trên đường thẳng, hiển nhiên $$\rho_1 = 1$$.
- Với $$n = 2$$: các "quả cam" là hình tròn trên mặt phẳng. Xếp theo lưới vuông (Hình 1a) chỉ đạt mật độ $$\frac{\pi}{4} \simeq 79\%$$, trong khi xếp theo lưới lục giác đều (Hình 1b) đạt mật độ tối ưu

  $$\rho_2 = \frac{\pi}{2\sqrt{3}} \simeq 91\%.$$

![Hình 1 — Bài toán xếp cam hai chiều: (a) lưới vuông, (b) lưới lục giác](/public/epsilon/so-12/figures/fig06-1.svg)

Ý tưởng chứng minh cho $$n = 2$$ dựa trên phương pháp "chia để trị": chia mặt phẳng thành các miền tam giác địa phương nối tâm ba hình tròn tiếp xúc nhau. Giữa ba hình tròn luôn có phần trống; nếu mở rộng bán kính mỗi hình tròn thêm hệ số $$c = \frac{2}{\sqrt{3}}$$, các hình tròn mở rộng sẽ phủ kín phần trống ở giữa (Hình 2). Từ đánh giá địa phương này suy ra mật độ toàn cục không vượt quá $$\rho_2$$.

![Hình 2 — Mở rộng bán kính ba hình tròn tiếp xúc để phủ kín miền tam giác ở giữa](/public/epsilon/so-12/figures/fig06-2.svg)

### 3.2. Trường hợp $$n > 3$$

Ngày 14/3/2016, nhà toán học trẻ người Ukraina **Maryna Viazovska** đăng tải chứng minh dài chỉ 23 trang trên arXiv giải quyết trọn vẹn trường hợp $$n = 8$$ (với dàn $$E_8$$):

$$\rho_8 = \frac{\pi^4}{2^4 \cdot 4!} \simeq 25.37\%.$$

Terence Tao và Peter Sarnak đánh giá rất cao chứng minh này nhờ kết hợp giải tích Fourier với lý thuyết các dạng modular để dựng hàm phụ trợ tối ưu. Ngay sau đó, Viazovska cùng các đồng nghiệp (Cohn, Kumar, Miller, Radchenko) tiếp tục giải quyết trường hợp $$n = 24$$ (dàn Leech) trong một bài báo dài 12 trang.

## 4. Những chân trời rộng mở và lời kết

Hiện tại bài toán xếp cầu tối ưu mới chỉ được giải cho $$n = 1, 2, 3, 8$$ và $$24$$. Nhiều hướng nghiên cứu mở vẫn đang thu hút sự quan tâm: tìm lời giải "trong cuốn sách của Chúa Trời" (theo cách nói của Paul Erdős) không dùng máy tính cho $$n = 3$$; bài toán **đóng gói ngẫu nhiên** (khi đổ cam ngẫu nhiên vào hộp); hoặc đóng gói các vật thể không phải hình cầu như **ellipsoid**.

## Tài liệu tham khảo

1. A. Donev et al., *Improving the density of jammed disordered packings using ellipsoids*, Science 303 (2004), 990–993.
2. Frank Morgan, *Kepler's Conjecture and Hales's Proof*, Notices of AMS, Vol. 52, Issue 1, 2005.
3. Hoàng Lê Trường, *Giả thuyết Kepler đã được chứng minh một cách hình thức*, Thông tin Toán học, VMS, Tập 19, Số 1, 2015.
4. George G. Szpiro, *Kepler's Conjecture*, John Wiley & Sons, New York, 2003.
5. Doron Zeilberger, *To Prove the Optimal Packing*, Science, Vol. 301, Issue 5637, p. 1186.
6. Maryna Viazovska, *The sphere packing problem in dimension 8*, arXiv:1603.04246.
7. H. Cohn, A. Kumar, S. D. Miller, D. Radchenko, M. Viazovska, *The sphere packing problem in dimension 24*, arXiv:1603.06518.
8. Bài viết trên blog Vũ Hà Văn: `https://vuhavan.wordpress.com/2015/05/30/xep-cam/`
9. Klein Project Blog: `http://blog.kleinproject.org/?p=742`
10. Quanta Magazine (2016): `https://www.quantamagazine.org/20160330-sphere-packing-solved-in-higherdimensions/`
