---
layout: epsilon_article
issue_slug: "so-21"
slug: "08-mot-bai-toan-tong-quat-cho-hai-bai-toan-hinh-hoc-olympic"
section: "TOÁN OLYMPIC"
title: "Một bài toán tổng quát cho hai bài toán hình học Olympic"
author: "Trần Quang Hùng"
pages: "93–98"
year: 2022
lang: vi
permalink: /epsilon/so-21/08-mot-bai-toan-tong-quat-cho-hai-bai-toan-hinh-hoc-olympic/
---

*Ngày 13 tháng 2 năm 2022*

**Tóm tắt.** Bài viết trình bày một bài toán tổng quát cùng lời giải thuần túy hình học kết nối hai bài toán hình học nổi tiếng trong các kỳ thi Olympic Toán học Quốc tế (IMO 2012) và kỳ thi chọn đội tuyển Mĩ (USA TST 2013).

---

## 1. Mở đầu

Các kỳ thi Olympic Toán như IMO, USA MO và USA TST thường có những bài toán hình học sơ cấp liên hệ chặt chẽ với nhau. Tại IMO 2012, bài toán P5 do Josef Tkadlec (Cộng hòa Czech) đề nghị có phát biểu như sau:

**Bài toán 1 (IMO 2012 P5; xem [3]).** *Cho tam giác $$ABC$$ vuông tại $$A$$. Lấy điểm $$P$$ nằm trong tam giác sao cho $$AP$$ vuông góc với $$BC$$. Trên các đoạn thẳng $$PC, PB$$ lần lượt lấy các điểm $$Q, R$$ sao cho $$BQ = BA$$ và $$CQ = CA$$. Gọi giao điểm của $$BQ$$ và $$CR$$ là $$X$$. Chứng minh rằng $$XQ = XR$$.*

*(Chú ý: Trong phát biểu gốc, đoạn thẳng $$PC, PB$$ có các điểm $$Q, R$$ sao cho $$BQ = BA$$ và $$CR = CA$$, hay $$XQ = XR$$ như trong lời giải THCS ở [1]).*

Một năm sau, kỳ thi chọn đội tuyển Mĩ (USA TST 2013) xuất hiện một bài toán có thể xem là ứng dụng đặc sắc của Bài toán 1:

**Bài toán 2 (USA TST P3; xem [4]).** *Cho tam giác $$ABC$$ vuông tại $$A$$ với đường cao $$AD$$ ($$D$$ thuộc cạnh $$BC$$). Lấy điểm $$P$$ trên đoạn thẳng $$AD$$. Trên các đoạn thẳng $$PC, PB$$ lần lượt lấy các điểm $$Q, R$$ sao cho $$BQ = BA$$ và $$CQ = CA$$. Gọi giao điểm của $$BC$$ và đường tròn ngoại tiếp tam giác $$DQR$$ là $$T$$ (khác $$D$$). Chứng minh rằng $$AT$$ là phân giác $$\angle BAC$$.*

Trong bài viết này, tác giả giới thiệu một bài toán mở rộng gộp cả hai bài toán trên (từng được đăng trên chuyên mục *Mỗi tuần một bài toán hình học* [2]):

**Bài toán 3.** *Cho tam giác $$ABC$$ nhọn có đường cao $$AD$$. $$P$$ là một điểm bất kỳ di chuyển trên đoạn thẳng $$AD$$. Các điểm $$K$$ và $$L$$ thuộc đường thẳng $$BC$$ sao cho $$AK \perp AC$$ và $$AL \perp AB$$. Trên đoạn thẳng $$PC$$ và $$PB$$ lần lượt lấy các điểm $$M$$ và $$N$$ sao cho $$KM = KA$$ và $$LN = LA$$. Chứng minh rằng tâm đường tròn ngoại tiếp của tam giác $$DMN$$ luôn thuộc một đường thẳng cố định khi $$P$$ di chuyển. (Xem Hình 1).*

![Hình 1: Hình minh họa cho Bài toán 3](/public/epsilon/so-21/figures/fig08-1.svg)

*Hình 1: Hình minh họa cho Bài toán 3*

Khi tam giác $$ABC$$ trong Bài toán 3 vuông tại $$A$$, ta thu được Bài toán 2, và trong lời giải Bài toán 3 cũng chứa luôn tổng quát của Bài toán 1.

## 2. Lời giải cho Bài toán 3

Ta chú ý, độ dài các đoạn thẳng trong lời giải này đều là độ dài đại số, tuy nhiên để trình bày cho gọn, tác giả đã ký hiệu độ dài đại số như độ dài thông thường khác với SGK ở Việt Nam.

![Hình 2: Hình minh họa cho lời giải Bài toán 3](/public/epsilon/so-21/figures/fig08-2.svg)

*Hình 2: Hình minh họa cho lời giải Bài toán 3*

(Xem Hình 2). Gọi giao điểm thứ hai của đường tròn ngoại tiếp tam giác $$DMN$$ và $$BC$$ là $$Q$$ (khác $$D$$). Ta sẽ chứng minh $$Q$$ là điểm cố định. Khi đó tâm đường tròn ngoại tiếp của tam giác $$DMN$$ sẽ thuộc trung trực của đoạn thẳng $$DQ$$ cố định, đó chính là đường thẳng cố định cần tìm. Thật vậy, ta chú ý rằng các tam giác $$ABL$$ và $$ACK$$ vuông tại $$A$$ và có đường cao $$AD$$. Do đó ta có thể lấy điểm $$R$$ sao cho

$$
DP \cdot DR = DA^2 = DB \cdot DL = DC \cdot DK.
$$

Từ đẳng thức trên, ta dễ thấy $$P$$ chính là trực tâm của hai tam giác $$RBL$$ và $$RCK$$. Vậy $$PC, PB$$ lần lượt vuông góc với $$RK, RL$$ tại $$S, T$$. Chú ý tứ giác $$RSDC$$ nội tiếp đường tròn đường kính $$RC$$ nên

$$
KM^2 = KA^2 = KD \cdot KC = KS \cdot KR
$$

suy ra $$\angle KMR = 90^\circ$$. Chứng minh tương tự thì $$\angle LNR = 90^\circ$$. Kết hợp cả hai điều trên cho ta

$$
RM^2 = RS \cdot RK = RP \cdot RD = RT \cdot RL = RN^2.
$$

Nếu $$KM$$ cắt $$LN$$ tại $$I$$, từ đẳng thức trên ($$RM = RN$$), ta suy ra hai tam giác vuông $$RIM$$ và $$RIN$$ bằng nhau (ch-cgv), dẫn tới $$IM = IN$$.

Chú ý rằng, kết luận trên chính là tổng quát của Bài toán 1.

Gọi giao điểm thứ hai của $$IM, IN$$ với đường tròn ngoại tiếp tam giác $$DMN$$ lần lượt là $$E, F$$ ($$E$$ khác $$M$$ và $$F$$ khác $$N$$), khi đó dễ thấy $$EM = FN$$. Lại có các hệ thức lượng

$$
KM^2 = KA^2 = KD \cdot KC.
$$

suy ra

$$
\angle MCK = \angle KMD = \angle EQD
$$

hay $$EQ \parallel PC$$. Chứng minh tương tự thì $$FQ \parallel PB$$. Kết hợp định lý Thales, ta có biến đổi tỷ số độ dài như sau

$$
\begin{aligned}
\frac{QK}{QL} = \frac{QK}{QC} \cdot \frac{QC}{QB} \cdot \frac{QB}{QL} &= \frac{KE}{EM} \cdot \frac{QC}{QB} \cdot \frac{FN}{FL} = \frac{EK}{FL} \cdot \frac{QC}{QB} = \\
&= \frac{KE \cdot KM}{KA} \cdot \frac{LA}{LF \cdot LN} \cdot \frac{QC}{QB} = \frac{LA}{KA} \cdot \frac{KD \cdot KQ}{LD \cdot LQ} \cdot \frac{QC}{QB}.
\end{aligned}
$$

Từ trên ta thu được $$\frac{QB}{QC} = \frac{KD \cdot LA}{KA \cdot LD}$$ hay

$$
\frac{QB^2}{QC^2} = \frac{KD^2}{KA^2} \cdot \frac{LA^2}{LD^2} = \frac{KD}{KC} \cdot \frac{LB}{LD}. \tag{1}
$$

Lại để ý rằng hai đường thẳng $$AK$$ và $$AL$$ đẳng giác trong góc $$\angle BAC$$ nên theo định lý Steiner, ta có

$$
\frac{AB^2}{AC^2} = \frac{KB \cdot LB}{KC \cdot LC}. \tag{2}
$$

Mặt khác $$DB \cdot DL = DP \cdot DR = DC \cdot DK$$ hay

$$
\frac{DK}{DL} = \frac{DB}{DC} = \frac{DK - DB}{DC - DL} = \frac{BK}{LC}. \tag{3}
$$

Từ (1), (2), (3) ta suy ra

$$
\frac{QB^2}{QC^2} = \frac{AB^2}{AC^2}
$$

hay $$\frac{QB}{QC} = \frac{AB}{AC}$$. Vậy $$AQ$$ là phân giác góc $$\angle BAC$$.

Chú ý rằng, kết luận $$AQ$$ là phân giác $$\angle BAC$$ cũng chính là tổng quát của Bài toán 2.

Đến đây ta hoàn thành lời giải. $$\square$$

## 3. Kết luận

Bài toán USA TST 2013 là một phát triển đẹp từ bài toán IMO 2012 P5. Hai bài toán này gắn liền với quá trình tác giả tham gia huấn luyện đội tuyển IMO và nghiên cứu các bài toán hình học sơ cấp từ năm 2012 cùng các bài viết mở rộng tiếp theo (xem [3], [5]).

Để kết thúc bài viết, tác giả giới thiệu thêm một bài toán được phát triển từ Bài toán 2 (đã từng dùng trong đợt tập huấn đội tuyển Việt Nam dự IMO từ năm 2016 và giao lưu tại Trường Đông Đại học Vinh, xem [6]):

**Bài toán 4.** *Cho hình chữ nhật $$ABCD$$ và $$P$$ là một điểm nằm trên đường chéo $$AC$$. Lấy $$Q$$ thuộc cung nhỏ $$PB$$ của đường tròn ngoại tiếp tam giác $$PAB$$ sao cho $$QB = QC$$. Lấy $$R$$ thuộc cung nhỏ $$PD$$ của đường tròn ngoại tiếp tam giác $$PAD$$ sao cho $$RC = RD$$. Hai cạnh $$CB, CD$$ cắt lại đường tròn ngoại tiếp tam giác $$CQR$$ theo thứ tự tại hai điểm $$M, N$$. Chứng minh rằng $$BM = DN$$.*

![Hình 3: Hình minh họa cho Bài toán 4](/public/epsilon/so-21/figures/fig08-3.svg)

*Hình 3: Hình minh họa cho Bài toán 4*

## Tài liệu

[1] Trần Quang Hùng, Nguyễn Tiến Dũng, Đào Thị Hoa Mai, Nguyễn Đăng Quả, Đỗ Xuân Long, *Tuyển chọn các chuyên đề bồi dưỡng học sinh giỏi Toán 9 hình học*, NXBĐHQG năm 2021.

[2] Trần Quang Hùng, *Mỗi tuần một bài toán hình học*, NXBĐHQG năm 2017.

[3] mathmdmb (nickname), Topic: Problem 5 từ diễn đàn AoPS, https://artofproblemsolving.com/community/c6h488511p2737425.

[4] v_Enhance (nickname), Topic: USA December TST for IMO 2013, Problem 3 từ diễn đàn AoPS, https://artofproblemsolving.com/community/c6h546344p3161942.

[5] Trần Quang Hùng, Ong Thế Phương, *Mở rộng bài toán hình học IMO 2012*, blog Hình học sơ cấp, 2013.

[6] parmenides51 (nickname), Topic: BM = DN wanted , ABCD rectangle, QB = QC, RC = RD, 2 circles từ diễn đàn AoPS, https://artofproblemsolving.com/community/c6h546344p3161942.
