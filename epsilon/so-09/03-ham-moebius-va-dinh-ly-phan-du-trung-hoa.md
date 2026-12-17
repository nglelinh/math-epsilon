---
layout: epsilon_article
issue_slug: "so-09"
slug: "03-ham-moebius-va-dinh-ly-phan-du-trung-hoa"
section: "Số học"
title: "Hàm Moebius và định lý phần dư Trung Hoa"
author: "Phùng Hồ Hải"
pages: "15–16"
year: 2016
lang: vi
permalink: /epsilon/so-09/ham-moebius-va-dinh-ly-phan-du-trung-hoa/
---

*Phùng Hồ Hải (Viện Toán học Việt Nam)*

*Câu lạc bộ (CLB) Toán học Viện toán học được thành lập cách đây 5 năm. Đầu tiên CLB sinh hoạt sáng chủ nhật mỗi tuần với các bài giảng toán của các GS, TS, các thầy giáo chuyên toán dành cho học sinh THPT. Sau đó để tạo điều kiện cho các học sinh tỉnh xa, CLB đã tổ chức những đợt giảng dài ngày dưới hình thức trường đông, trường hè, trường xuân. Gần đây CLB toán học Viện toán học đã tổ chức thêm các lớp học dành cho học sinh THCS với mục tiêu định hướng và tạo nguồn. Epsilon xin giới thiệu với bạn đọc bài viết của GS Phùng Hồ Hải kể lại buổi dạy ngẫu hứng của mình vào chiều thứ ba 7/6/2016 vừa qua.*

*Bài viết được lấy từ trang facebook cá nhân của giáo sư Phùng Hồ Hải.*

Để hiểu nội dung bài viết, ta cần đến định nghĩa của hàm Moebius. Hàm Moebius $$\mu(n)$$ được xác định trên tập hợp các số nguyên dương và nhận giá trị trong tập hợp $$\{-1, 0, 1\}$$. Ta có $$\mu(1) = 1$$. Khi $$n > 1$$, $$\mu(n)$$ sẽ bằng $$0$$ nếu $$n$$ có ít nhất một ước chính phương lớn hơn $$1$$. Trong trường hợp $$n$$ không có ước chính phương (lớn hơn $$1$$) thì với $$n = p_1 p_2 \cdots p_r$$ là tích của các số nguyên tố phân biệt ta sẽ có $$\mu(n) = (-1)^r$$. Ví dụ ta có bảng giá trị của hàm Moebius với $$n \leqslant 15$$:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$\mu(n)$$ | $$1$$ | $$-1$$ | $$-1$$ | $$0$$ | $$-1$$ | $$1$$ | $$-1$$ | $$0$$ | $$0$$ | $$1$$ | $$-1$$ | $$0$$ | $$-1$$ | $$1$$ | $$1$$ |

Lâu rồi không report về Math Circle. Hôm nay tôi đã có một buổi dạy khá ngẫu hứng. Hàm Moebius đã được nhắc tới vài lần. Hôm nay tôi muốn thuyết phục các bạn trong lớp rằng hàm này bằng $$0$$ tại “phần lớn” các số tự nhiên. Nói phải có sách, mách phải có chứng. Ta sẽ thử liệt kê xem hàm sẽ triệt tiêu tại những giá trị nào.

Ta biết rằng hàm sẽ triệt tiêu tại $$n$$ nếu $$n$$ chia hết cho bình phương một số nguyên tố. Như vậy trong $$10$$ số tự nhiên đầu tiên, hàm sẽ triệt tiêu tại $$4, 8, 9$$ — ba số.

Trong $$10$$ số tự nhiên tiếp theo hàm sẽ triệt tiêu tại $$12, 16, 18, 20$$ — bốn số. Tình hình sau đó kém đi một chút: $$32, 36, 40$$. Rồi lại khá lên: $$44, 45, 48, 49, 50$$.

Dù sao thì các bạn trong lớp cũng thấy rằng tình hình có chiều hướng tốt lên, nghĩa là càng ngày thì tỷ lệ các số mà tại đó hàm triệt tiêu càng tăng. Đặc biệt ta thấy xuất hiện ba số liên tiếp mà tại đó hàm triệt tiêu: $$48, 49, 50$$.

— Nếu chúng ta đi tiếp thì chúng ta có thể tìm thấy $$10$$ số tự nhiên liên tiếp mà tại đó hàm Moebius triệt tiêu. Thầy tuyên bố.

Khẳng định có vẻ làm cho các bạn học sinh ngạc nhiên.

— Chúng ta đã thấy ở trên có ba số liên tiếp. Bạn nào có thể chứng minh rằng tồn tại bốn số liên tiếp mà tại đó hàm triệt tiêu?

Câu hỏi có vẻ hơi khó.

— Hay là thế này: Chứng minh rằng tồn tại vô hạn cặp hai số tự nhiên liên tiếp mà tại đó hàm Moebius triệt tiêu.

Ngay lập tức có lời giải: xét hai số $$a^2 - 1$$ và $$a^2$$, hàm hiển nhiên triệt tiêu tại $$a^2$$, chỉ cần chọn $$a$$ lẻ thì $$a^2 - 1$$ chia hết cho $$4$$.

— Thế ba số thì sao, liệu có tồn tại vô hạn bộ ba số tự nhiên liên tiếp mà hàm Moebius triệt tiêu tại đó?

Sau một lúc trao đổi thì các bạn đề xuất lời giải thế này: xét số $$a^3 - 1, a^3, a^3 + 1$$. Hàm Moebius tất nhiên triệt tiêu tại $$a^3$$. Ta sẽ tìm $$a$$ sao cho $$a^3 - 1$$ chia hết cho $$4$$ còn $$a^3 + 1$$ chia hết cho $$9$$. Tuy nhiên lời giải chưa chặt chẽ.

Thầy giải thích cho các bạn rằng $$a^3 - 1$$ chia hết cho $$4$$ khi và chỉ khi $$a - 1$$ chia hết cho $$4$$ còn $$a^3 + 1$$ chia hết cho $$9$$ khi và chỉ khi $$a + 1$$ chia hết cho $$3$$. Vậy bài toán là những số $$a$$ nào thỏa mãn các điều kiện này?

Đây là một bài toán dễ đối với các bạn, câu trả lời có ngay: $$a$$ chia $$12$$ dư $$5$$, hay $$a = 12k + 5$$.

— Bài toán tìm $$a$$ để $$a$$ đồng dư với $$3 \pmod 4$$ và đồng dư với $$2 \pmod 3$$ chính là bài toán “giải hệ phương trình đồng dư bậc nhất”, thầy giải thích cho các bạn. Mọi người rất phấn khích.

— Bây giờ ta hãy xem nguyên tắc giải hệ như thế nào: Trước hết ta tìm một “nghiệm riêng”, chính là số $$5$$, từ đó ta chỉ cần cộng thêm “nghiệm tổng quát”, là số $$12$$ — bội chung nhỏ nhất của $$3$$ và $$4$$. Quá dễ hiểu đối với các bạn học sinh.

— Bây giờ ta hãy xét một hệ $$3$$ phương trình xem sao. Chẳng hạn: $$a$$ đồng dư với $$1 \pmod 3$$, đồng dư với $$2 \pmod 4$$ và đồng dư với $$4 \pmod 5$$.

$$a = 34 + 60k$$, chỉ trong vài phút các bạn đã có câu trả lời.

— Chúng ta có thể giải hệ trên “dần dần”, xét hai phương trình đầu tiên ta sẽ có nghiệm: $$a$$ đồng dư với $$10 \pmod{12}$$, sau đó ta lại xét phương trình này cùng với phương trình thứ ba, $$a$$ đồng dư với $$4 \pmod 5$$, để suy ra nghiệm bằng phương pháp tương tự.

— Bằng cách này ta chứng minh được Định lý phần dư Trung Hoa: Mọi hệ phương trình đồng dư bậc nhất với các modun đôi một nguyên tố cùng nhau đều có nghiệm. Chỉ cần xét dần dần, mỗi lần hai phương trình.

— Bạn nào biết tại sao hệ hai phương trình đồng dư bậc nhất với modun nguyên tố cùng nhau luôn có nghiệm?

— Sử dụng hệ thức Bezout, một bạn trả lời ngay lập tức.

Thế là định lý phần dư Trung Hoa được chứng minh, ít nhất là “về nguyên tắc”. Trở lại bài toán ban đầu, phương pháp sử dụng $$a^3$$ rồi thêm bớt $$1$$ không thể cho ta lời giải cho câu hỏi: Tìm $$10$$ số tự nhiên liên tiếp mà tại đó hàm Moebius triệt tiêu. Đó là vì phương pháp xây dựng của ta không phù hợp. Chúng ta có thể sử dụng Định lý phần dư Trung Hoa để có một cách xây dựng đơn giản hơn nhiều. Chỉ cần có $$5$$ phút để một bạn có lời giải hoàn chỉnh cho bài toán này.
