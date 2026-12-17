---
layout: epsilon_article
issue_slug: "so-09"
slug: "15-sang-tao-voi-mot-bai-toan-hinh-hoc-trung-hoc-co-so"
section: "Hình học"
title: "Sáng tạo với một bài toán hình học Trung học cơ sở"
author: "Nguyễn Ngọc Giang"
pages: "135–149"
year: 2016
lang: vi
permalink: /epsilon/so-09/sang-tao-voi-mot-bai-toan-hinh-hoc-trung-hoc-co-so/
---

**Tác giả:** Nguyễn Ngọc Giang *(TP Hồ Chí Minh)*

Ở Trung học cơ sở, các bài toán về đường phân giác và bài toán về đường trung tuyến chiếm vai trò quan trọng. Sở dĩ chúng quan trọng vì chúng có một số tính chất đẹp và được áp dụng nhiều trong giải toán. Sáng tạo toán ở bậc học này khó hơn ở các bậc học cấp trên vì công cụ giải toán còn tương đối ít. Đối với hình học, thì việc sáng tạo toán ngoài việc tìm các cách giải áp dụng các định lí quen thuộc như Thales, Menelaus, ... thì phương pháp vẽ đường phụ là phương pháp được yêu thích. Thêm vào đó, các phương pháp tương tự hóa, khái quát hóa cũng là các phương pháp được ưa dùng. Xin giới thiệu với các bạn những điều vừa nói qua bài toán hay sau đây.

**Bài toán 1.** Cho $$\triangle ABC$$ đường trung tuyến $$BM$$ cắt đường phân giác $$CD$$ tại $$P$$. Chứng minh rằng

$$\frac{PC}{PD} - \frac{AC}{BC} = 1$$

Sau đây là các cách giải bài toán 1:

**Cách 1.** Vẽ $$DK \parallel BM$$. Ta có

![Hình 15.1: Cách 1](/public/epsilon/so-09/figures/fig15-01.svg)

$$\frac{PC}{PD} = \frac{MC}{MK} = \frac{MA}{MK} = \frac{AB}{BD} = \frac{AB}{BC} + 1$$

*(Lưu ý: theo tính chất đường phân giác, $$\frac{AD}{BD} = \frac{AC}{BC}$$, nên $$\frac{AB}{BD} = \frac{AD + BD}{BD} = \frac{AC}{BC} + 1$$).*

**Cách 2.** Vẽ $$DI \parallel AC$$. Ta có

![Hình 15.2: Cách 2](/public/epsilon/so-09/figures/fig15-02.svg)

$$\frac{PC}{PD} = \frac{MC}{DI} = \frac{MA}{DI} = \frac{AB}{BD} = \frac{AC}{BC} + 1$$

**Cách 3.** Kẻ $$AN \parallel BM$$. Suy ra $$PM$$ là đường trung bình của $$\triangle ANC$$, tức là $$PN = PC$$. Ta có $$\frac{PC}{PD} = \frac{PN}{PD}$$.

![Hình 15.3: Cách 3](/public/epsilon/so-09/figures/fig15-03.svg)

Mà $$\frac{ND}{DP} = \frac{AD}{BD} = \frac{AC}{BC}$$ (do $$AN \parallel BP$$)

$$\implies \frac{ND}{DP} + 1 = \frac{AC}{BC} + 1 \implies \frac{PC}{PD} = \frac{PN}{PD} = \frac{AC}{BC} + 1.$$

**Cách 4.** Kẻ $$AH \parallel PC$$. Suy ra $$\frac{PC}{PD} = \frac{AH}{DP}$$ (do $$\triangle AMH = \triangle CMP$$ nên $$PC = AH$$).

![Hình 15.4: Cách 4](/public/epsilon/so-09/figures/fig15-04.svg)

Hay $$\frac{PC}{PD} = \frac{AC}{BC} + 1$$ (do $$DP \parallel AH$$).

**Cách 5.** Trên tia đối của tia $$MB$$ lấy điểm $$E$$ sao cho $$MB = ME$$. Do $$MA = MC \implies AB \parallel CE$$ và $$AB = CE$$.

![Hình 15.5: Cách 5](/public/epsilon/so-09/figures/fig15-05.svg)

Hay $$\frac{PC}{PD} = \frac{CE}{BD} = \frac{AB}{BD} = \frac{AC}{BC} + 1.$$

**Cách 6.** Vẽ $$CS \parallel BM$$. Suy ra $$BM$$ là đường trung bình của $$\triangle ACS$$ nên $$BS = AB$$. Ta có

![Hình 15.6: Cách 6](/public/epsilon/so-09/figures/fig15-06.svg)

Do $$BM \parallel CS \implies \frac{PC}{PD} = \frac{BS}{BD} = \frac{AB}{BD}$$. Hay $$\frac{PC}{PD} = \frac{AB}{BD} = \frac{AC}{BC} + 1$$.

**Cách 7.** $$\frac{PC}{PD} = \frac{S_{BPC}}{S_{DBP}}$$ và $$\frac{AB}{BD} = \frac{S_{ABP}}{S_{DBP}}$$.

![Hình 15.7: Cách 7](/public/epsilon/so-09/figures/fig15-07.svg)

Mà $$S_{ABM} = S_{BMC}, S_{APM} = S_{CPM} \implies S_{ABP} = S_{BPC}$$.

Suy ra $$\frac{PC}{PD} = \frac{AB}{BD} = \frac{AC}{BC} + 1$$.

**Cách 8.** Kéo dài $$AP$$ cắt $$BC$$ tại $$N$$.

![Hình 15.8: Cách 8](/public/epsilon/so-09/figures/fig15-08.svg)

Áp dụng định lí Ceva ta có $$\frac{MA}{MC} \cdot \frac{NC}{NB} \cdot \frac{DB}{DA} = 1$$ (1)

Vì $$M$$ là trung điểm $$AC$$ nên $$MA = MC$$ (2)

Vậy $$\frac{NC}{NB} = \frac{DA}{DB}$$ (3)

Áp dụng định lí van Aubel ta có $$\frac{PC}{PD} = \frac{MC}{MA} + \frac{NC}{NB}$$ (4)

Từ (1), (2), (3), (4) $$\implies \frac{PC}{PD} = 1 + \frac{AC}{BC}$$. Suy ra điều phải chứng minh.

Bài toán tương tự bài toán 1 là bài toán sau:

**Bài toán 2.** Cho $$\triangle ABC$$, $$M$$ là điểm nằm trên $$AC$$ sao cho $$\frac{AM}{MC} = \frac{1}{3}$$. Đường thẳng $$BM$$ cắt đường phân giác $$CD$$ của $$\triangle ABC$$ tại $$P$$. Chứng minh rằng

$$\frac{PC}{PD} - \frac{3AC}{BC} = 3$$

**Cách 1.** Vẽ $$DK \parallel BM$$. Ta có

$$\frac{PC}{PD} = \frac{MC}{MK} = \frac{3MA}{MK} = \frac{3AB}{BD} = \frac{3AC}{BC} + 3$$

**Cách 2.** Vẽ $$DI \parallel AC$$. Ta có

$$\frac{PC}{PD} = \frac{MC}{DI} = \frac{3MA}{DI} = \frac{3AB}{BD} = \frac{3AC}{BC} + 3$$

**Cách 3.** Kẻ $$AN \parallel BM$$. Suy ra $$PM$$ là đường thẳng song song với cạnh $$AN$$ của $$\triangle ANC$$. Theo định lí Thales ta có $$3PN = PC$$.

$$\frac{PC}{PD} = \frac{3PN}{PD}.$$

Mà $$\frac{ND}{DP} = \frac{AD}{BD} = \frac{AC}{BC}$$ (do $$AN \parallel BP$$). Suy ra $$\frac{3ND}{DP} + 3 = \frac{3AC}{BC} + 3$$. Suy ra $$\frac{PC}{PD} = \frac{3PN}{PD} = \frac{3AC}{BC} + 3$$.

**Cách 4.** Kẻ $$AH \parallel PC$$. Theo định lí Thales, $$\frac{PC}{AH} = \frac{MC}{MA} = 3$$. Suy ra $$\frac{PC}{PD} = \frac{3AH}{DP}$$. Hay $$\frac{PC}{PD} = \frac{3AC}{BC} + 3$$ (do $$DP \parallel AH$$).

**Cách 5.** Trên tia đối của tia $$MB$$ lấy điểm $$E$$ sao cho $$\frac{MA}{MC} = \frac{MB}{ME} = \frac{AB}{CE} = \frac{1}{3}$$. Vậy theo định lí Thales đảo, ta có $$AB \parallel CE$$.

$$\implies \frac{PC}{PD} = \frac{CE}{BD} = \frac{3AB}{BD} = \frac{3AC}{BC} + 3$$

**Cách 6.** Vẽ $$CS \parallel BM$$. Theo định lí Thales, ta có $$BM$$ là đường thẳng song song với $$CS$$ nên $$\frac{BS}{AB} = \frac{MC}{MA} = 3$$. Mà $$BM \parallel CS \implies \frac{PC}{PD} = \frac{BS}{BD} = \frac{3AB}{BD}$$ (1). Ta có $$\frac{3AB}{BD} = \frac{3AC}{BC} + 3$$ (2). Từ (1), (2), ta có $$\frac{PC}{PD} = \frac{3AC}{BC} + 3$$.

**Cách 7.** $$\frac{PC}{PD} = \frac{S_{BPC}}{S_{DBP}}, \frac{AB}{BD} = \frac{S_{ABP}}{S_{DBP}}$$, mà $$S_{ABM} = \frac{1}{3}S_{BMC}, S_{APM} = \frac{1}{3}S_{CPM} \implies S_{ABP} = \frac{1}{3}S_{BPC}$$. Suy ra $$\frac{PC}{PD} = \frac{3AB}{BD} = \frac{3AC}{BC} + 3$$.

**Cách 8.** Kéo dài $$AP$$ cắt $$BC$$ tại $$N$$. Áp dụng định lí Ceva ta có $$\frac{MA}{MC} \cdot \frac{NC}{NB} \cdot \frac{DB}{DA} = 1$$ (1). Theo giả thiết $$MA = \frac{1}{3}MC$$. Vậy $$\frac{NC}{NB} = \frac{3DA}{DB}$$ (2). Áp dụng định lí van Aubel, suy ra $$\frac{PC}{PD} = \frac{MC}{MA} + \frac{NC}{NB}$$ (3). Từ (1), (2), (3) $$\implies \frac{PC}{PD} = 3 + \frac{3AC}{BC}$$.

Bài toán tổng quát của bài toán 1 và bài toán 2 là bài toán:

**Bài toán 3.** Cho $$\triangle ABC$$, $$M$$ là điểm nằm trên $$AC$$ sao cho $$\frac{MC}{MA} = n$$ ($$n > 0$$). Đường thẳng $$BM$$ cắt đường phân giác $$CD$$ của $$\triangle ABC$$ tại $$P$$. Chứng minh rằng

$$\frac{PC}{PD} = \frac{nAC}{BC} + n$$

**Cách 1.** Vẽ $$DK \parallel BM$$. Ta có

$$\frac{PC}{PD} = \frac{MC}{MK} = \frac{nMA}{MK} = \frac{nAB}{BD} = \frac{nAC}{BC} + n$$

**Cách 2.** Vẽ $$DI \parallel AC$$. Ta có

$$\frac{PC}{PD} = \frac{MC}{DI} = \frac{nMA}{DI} = \frac{nAB}{BD} = \frac{nAC}{BC} + n$$

**Cách 3.** Kẻ $$AN \parallel BM$$. Suy ra $$PM$$ là đường thẳng song song với cạnh $$AN$$ của $$\triangle ANC$$. Theo định lí Thales ta có $$PC = nPN$$. Vậy $$\frac{PC}{PD} = \frac{nPN}{PD}$$. Mà $$\frac{ND}{DP} = \frac{AD}{BD} = \frac{AC}{BC}$$ (do $$AN \parallel BP$$). Suy ra $$\frac{nND}{DP} + n = \frac{nAC}{BC} + n \implies \frac{PC}{PD} = \frac{nPN}{PD} = \frac{nAC}{BC} + n$$.

**Cách 4.** Kẻ $$AH \parallel PC$$. Theo định lí Thales ta có $$\frac{PC}{AH} = \frac{MC}{MA} = n$$. Suy ra $$PC = nAH \implies \frac{PC}{PD} = \frac{nAH}{DP}$$. Hay $$\frac{PC}{PD} = \frac{nAB}{BD} = \frac{nAC}{BC} + n$$.

**Cách 5.** Trên tia đối của $$MB$$ lấy điểm $$E$$ sao cho $$\frac{ME}{MB} = \frac{CE}{AB} = \frac{MC}{MA} = n$$. Theo định lí Thales đảo, ta có $$AB \parallel CE$$.

$$\implies \frac{PC}{PD} = \frac{CE}{BD} = \frac{nAB}{BD} = \frac{nAC}{BC} + n$$

**Cách 6.** Vẽ $$CS \parallel BM$$. Theo định lí Thales, ta có $$BM$$ là đường thẳng song song với $$CS$$ nên $$\frac{BS}{AB} = \frac{MC}{MA} = n$$ mà $$BM \parallel CS$$.

$$\implies \frac{PC}{PD} = \frac{BS}{BD} = \frac{nAB}{BD} \quad (1)$$

Ta có $$\frac{nAB}{BD} = \frac{nAC}{BC} + n$$ (2). Từ (1), (2), ta có $$\frac{PC}{PD} = \frac{nAC}{BC} + n$$.

**Cách 7.** $$\frac{PC}{PD} = \frac{S_{BPC}}{S_{DBP}}, \frac{AB}{BD} = \frac{S_{ABP}}{S_{DBP}}$$. Mà $$S_{ABM} = \frac{1}{n}S_{BMC}, S_{APM} = \frac{1}{n}S_{CPM} \implies S_{ABP} = \frac{1}{n}S_{BPC}$$.

$$\implies \frac{PC}{PD} = \frac{nAB}{BD} = \frac{nAC}{BC} + n$$

**Cách 8.** Kéo dài $$AP$$ cắt $$BC$$ tại $$N$$. Áp dụng định lí Ceva ta có $$\frac{MA}{MC} \cdot \frac{NC}{NB} \cdot \frac{DB}{DA} = 1$$ (1). Theo giả thiết $$MC = nMA$$. Vậy $$\frac{NC}{NB} = \frac{nDA}{DB}$$ (2). Áp dụng định lí van Aubel ta có $$\frac{PC}{PD} = \frac{MC}{MA} + \frac{NC}{NB}$$ (3). Từ (1), (2), (3), $$\frac{PC}{PD} = n + \frac{nAC}{BC}$$.

Chúng ta vừa có một số khám phá thú vị xoay quanh bài toán về giao điểm của đường trung tuyến và đường phân giác. Các cách giải khác nhau, các bài toán tương tự và mở rộng đã đem đến cho chúng ta nhiều điều thú vị. Bài viết này cần trao đổi gì thêm? Mong được sự chia sẻ của các bạn.

Sau đây là một số bài toán luyện tập:

**Bài toán 4.** Cho $$\triangle ABC$$ có trung tuyến $$BM$$. $$D$$ là điểm trên $$AB$$ sao cho $$\frac{DB}{DA} = \frac{2CB}{CA}$$. Gọi $$P$$ là giao điểm của $$CD$$ và $$BM$$. Tính tỉ số $$\frac{PC}{PD}$$ theo $$\frac{CA}{CB}$$.

**Bài toán 5.** Cho $$\triangle ABC$$ có trung tuyến $$BM$$. $$D$$ là điểm trên $$AB$$ sao cho $$\frac{DB}{DA} = \frac{nCB}{CA}$$. Gọi $$P$$ là giao điểm của $$CD$$ và $$BM$$. Tính tỉ số $$\frac{PC}{PD}$$ theo $$\frac{CA}{CB}$$.

## Tài liệu tham khảo

1. Phan Đức Chính, Tôn Thân, Vũ Hữu Bình, Trần Đình Châu, Ngô Hữu Dũng, Phạm Gia Đức, Nguyễn Duy Thuận (2011), *Toán 8 tập 1*, Nhà xuất bản Giáo dục Việt Nam.
2. Phan Đức Chính, Tôn Thân, Nguyễn Huy Đoan, Lê Văn Hồng, Trương Công Thành, Nguyễn Hữu Thảo (2011), *Toán 8 tập 2*, Nhà xuất bản Giáo dục Việt Nam.
3. Nguyễn Đức Tấn (2005), *Giải bằng nhiều cách các bài toán lớp 9*, Nhà xuất bản Tổng hợp Thành phố Hồ Chí Minh.
