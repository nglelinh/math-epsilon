---
layout: epsilon_article
issue_slug: "so-09"
slug: "13-ve-bai-toan-tam-giac-80-80-20"
section: "Hình học"
title: "Về bài toán tam giác 80-80-20"
author: "Lê Phúc Lữ"
pages: "117–121"
year: 2016
lang: vi
permalink: /epsilon/so-09/ve-bai-toan-tam-giac-80-80-20/
---

**Tác giả:** Lê Phúc Lữ *(Thành phố Hồ Chí Minh)*

Ở cấp THCS, các bạn học sinh yêu Toán đều đã quen thuộc và cũng khá sợ khi gặp bài toán tính góc. Hầu hết các bài như thế đều đòi hỏi phải kẻ thêm đường phụ, điểm phụ mới xử lý được.

Trong các bài như thế, có lẽ bài toán sau là nổi tiếng và cũng phổ biến nhất:

**Bài toán.** Cho tam giác $$ABC$$ có góc $$A, B, C$$ lần lượt là $$20^\circ, 80^\circ, 80^\circ$$. Trên cạnh $$AC, AB$$ lần lượt lấy các điểm $$D, E$$ sao cho

$$\angle BCE = 60^\circ, \quad \angle CBD = 50^\circ.$$

Tính số đo góc $$\angle CED$$.

Bài toán này được biết đến lần đầu tiên vào năm 1909 do nhà Toán học Langland của Mỹ giới thiệu. Dưới đây chúng tôi sẽ giới thiệu một số cách chứng minh cho bài toán cùng một số vấn đề liên quan.

Các lời giải chúng tôi có tham khảo tại trang web: <https://www.cut-the-knot.org/triangle/80-80-20/Classical1.shtml>

### Cách 1 *(đây là cách phổ biến nhất)*

![Hình 13.1: Cách 1](/public/epsilon/so-09/figures/fig13-01.svg)

Qua $$E$$, dựng đường thẳng song song với $$BC$$ cắt $$AC$$ tại $$F$$. Gọi $$N$$ là giao điểm của $$BF, CE$$.

Ta có tam giác $$BCN$$ cân tại $$N$$ có $$\angle BCN = 60^\circ$$ nên là tam giác đều. Từ đó suy ra $$\angle ENF = \angle BNC = 60^\circ$$ nên tam giác $$ENF$$ cũng đều. Do đó, ta có $$EF = EN$$.

Tam giác $$BCD$$ có $$\angle BCD = 80^\circ, \angle CBD = 50^\circ$$ nên ta tính được $$\angle BDC = 50^\circ$$ hay tam giác $$BCD$$ cân tại $$C$$. Do đó, $$CD = CB = CN$$ hay tam giác $$CND$$ cân tại $$C$$. Từ đó, ta cũng có $$\angle CND = \angle CDN = 80^\circ$$, suy ra

$$\angle DNF = 180^\circ - (\angle ENF + \angle CND) = 40^\circ.$$

Suy ra $$\angle DFN = \angle CDN - \angle DNF = 40^\circ$$ hay tam giác $$DNF$$ cân tại $$F$$. Do đó, ta có $$DF = DN$$. Suy ra $$DE$$ là trung trực của $$NF$$ hay $$ED$$ là phân giác của $$\angle NFE$$.

Vậy ta được $$\angle CED = \frac{1}{2}\angle CEF = 30^\circ$$.

### Cách 2

![Hình 13.2: Cách 2](/public/epsilon/so-09/figures/fig13-02.svg)

Dựng hình bình hành $$BCHE$$, khi đó, ta có $$BE = CH$$. Trên đoạn $$CE$$, lấy điểm $$N$$ sao cho tam giác $$BCN$$ đều thì $$BC = CN = BN$$.

Chú ý rằng tam giác $$BCD$$ cân tại $$C$$ nên $$BC = CD$$. Do đó, $$BN = CD$$. Ta có

$$\angle NBE = \angle CBE - \angle CBN = 80^\circ - 60^\circ = 20^\circ.$$

Do $$CH \parallel AB$$ nên ta cũng có $$\angle HCF = 20^\circ$$.

Suy ra $$\triangle BNE = \triangle CDH$$ (c.g.c) và $$\angle CHD = \angle BEN = 40^\circ$$.

Mặt khác $$\angle CHF = 80^\circ$$ nên $$HD$$ chính là phân giác của $$\angle CHF$$.

Rõ ràng $$\angle ECF = \angle HCF = 20^\circ$$ nên $$CF$$ là phân giác của góc $$\angle HCE$$. Do đó, $$D$$ chính là tâm đường tròn nội tiếp tam giác $$CHE$$. Từ đây suy ra

$$\angle CED = \frac{1}{2}\angle CEF = 30^\circ.$$

### Cách 3 *(Đây có lẽ là cách đơn giản nhất cho bài toán này)*

![Hình 13.3: Cách 3](/public/epsilon/so-09/figures/fig13-03.svg)

Trên $$AB$$, lấy điểm $$F$$ sao cho $$CB = CF$$. Khi đó, ta cũng có $$\angle BCF = 20^\circ$$ và $$\angle FCD = 60^\circ$$.

Chú ý rằng $$CB = CD$$ nên $$CD = CF$$, tức là tam giác $$CDF$$ cân ở $$C$$ nên nó cũng đều. Do đó $$DF = CF$$.

Bằng biến đổi góc, ta cũng có $$\angle FCE = \angle FEC = 40^\circ$$ nên tam giác $$FEC$$ cân tại $$F$$. Từ đây suy ra $$FC = FD = FE$$ nên $$F$$ chính là tâm đường tròn ngoại tiếp tam giác $$CDE$$.

Vậy $$\angle DEC = \frac{1}{2}\angle DFC = 30^\circ$$.

### Cách 4

![Hình 13.4: Cách 4](/public/epsilon/so-09/figures/fig13-04.svg)

Gọi $$O$$ là tâm đường tròn ngoại tiếp tam giác $$BDE$$. Ta có

$$\angle DBE = 30^\circ \implies \angle DOE = 60^\circ,$$

mà $$OD = OE$$ nên tam giác $$ODE$$ đều. Do đó: $$EO = ED$$.

Bằng biến đổi góc, ta cũng có $$\angle DCE = 80^\circ - 60^\circ = 20^\circ$$.

Dễ thấy $$OC$$ là phân giác của $$\angle BCD$$ nên $$\angle OCB = \frac{80^\circ}{2} = 40^\circ$$, nên

$$\angle OCE = 60^\circ - 40^\circ = 20^\circ.$$

Hai tam giác $$CDE$$ và $$COE$$ có cạnh $$CE$$ chung, $$ED = EO$$ và $$\angle DCE = \angle OCE$$. Tuy góc này không nằm xen giữa 2 cạnh tương ứng, nhưng do góc $$\angle DEC, \angle OEC$$ đều nhọn (nằm trong góc $$\angle DEO$$ nên nhỏ hơn $$60^\circ$$), vì thế $$\triangle CDE = \triangle COE$$ và dẫn đến

$$\angle CED = \angle CEO = \frac{1}{2}\angle DEO = 30^\circ.$$

### Cách 5 *(của Maria Gelband, một học sinh THPT)*

![Hình 13.5: Cách 5](/public/epsilon/so-09/figures/fig13-05.svg)

Trên tia phân giác góc $$\angle BCD$$, lấy điểm $$M$$ sao cho $$\angle ABM = 30^\circ$$.

Khi đó, ta có $$MD = MB$$ và $$\angle MBD = \angle ABM + \angle ABD = 30^\circ + 30^\circ = 60^\circ$$, do đó, tam giác $$BDM$$ đều. Khi đó, ta cũng có $$CE$$ là phân giác của góc $$\angle DCM$$.

Vì $$BE$$ là phân giác của góc $$\angle DBM$$ nên nó cũng là trung trực của $$DM$$. Trong tam giác $$CDM$$, $$E$$ là giao điểm của phân giác góc $$\angle DCM$$ và trung trực của $$DM$$ nên $$E$$ thuộc đường tròn ngoại tiếp tam giác $$DCM$$.

Do đó,

$$\angle CED = \angle CMD = \frac{60^\circ}{2} = 30^\circ.$$
