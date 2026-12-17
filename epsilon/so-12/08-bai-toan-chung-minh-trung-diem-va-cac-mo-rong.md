---
layout: epsilon_article
issue_slug: "so-12"
slug: "08-bai-toan-chung-minh-trung-diem-va-cac-mo-rong"
section: "Hình học"
title: "Bài toán chứng minh trung điểm và các mở rộng"
author: "Trần Quang Hùng"
pages: "51–62"
year: 2016
lang: vi
permalink: /epsilon/so-12/bai-toan-chung-minh-trung-diem-va-cac-mo-rong/
---

*Trần Quang Hùng (THPT chuyên KHTN, Hà Nội)*

**Tóm tắt.** Bài viết mở rộng và phát triển bài toán hình học hay về chứng minh trung điểm sử dụng các công cụ hình học thuần túy và hàng điểm điều hòa.

Bài toán nổi tiếng này xuất hiện lần đầu trong [1] và được tiếp tục phát triển trong [2, 3, 4] với nhiều lời giải xạ ảnh cũng như thuần túy hình học.

## Bài toán gốc và các mở rộng trực tiếp

**Bài toán 1.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$AD$$ là đường kính của $$(O)$$. Tiếp tuyến tại $$D$$ của $$(O)$$ cắt $$BC$$ tại $$T$$. $$OT$$ cắt $$CA, AB$$ tại $$E, F$$. Chứng minh rằng $$O$$ là trung điểm của $$EF$$.*

![Hình 1 — Bài toán 1](/public/epsilon/so-12/figures/fig08-1.svg)

*Lời giải.* Gọi $$M$$ là trung điểm của $$BC$$ thì $$OM \perp BC$$. Từ đó tứ giác $$OMDT$$ nội tiếp, suy ra $$\angle DMC = \angle TOD = \angle AOF$$. Lại có $$\angle FAO = \angle MCD$$, nên $$\triangle AOF \sim \triangle CMD$$. Tương tự $$\triangle AOE \sim \triangle BMD$$. Suy ra

$$\frac{OE}{OF} = \frac{OE}{OA} \cdot \frac{OA}{OF} = \frac{MD}{MB} \cdot \frac{MC}{MD} = 1.$$

Vậy $$O$$ là trung điểm $$EF$$. $$\square$$

**Bài toán 2.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$AD$$ là đường kính của $$(O)$$. $$P$$ là một điểm trên trung trực $$BC$$. $$AP$$ cắt $$(O)$$ tại $$Q$$ khác $$A$$. $$QD$$ cắt $$BC$$ tại $$T$$. $$TP$$ cắt $$CA, AB$$ tại $$E, F$$. Chứng minh rằng $$P$$ là trung điểm của $$EF$$.*

![Hình 2 — Bài toán 2](/public/epsilon/so-12/figures/fig08-2.svg)

*Lời giải.* Gọi $$M$$ là trung điểm $$BC$$; do $$AD$$ là đường kính của $$(O)$$ nên $$\angle PMT = \angle PQT = 90^\circ$$ (tứ giác $$PMTQ$$ nội tiếp). Từ đó $$\angle QMC = \angle QPT = \angle APF$$ và $$\angle PAF = \angle MCQ$$. Suy ra $$\triangle APF \sim \triangle CMQ$$ và tương tự $$\triangle APE \sim \triangle BMQ$$. Do đó

$$\frac{PE}{PF} = \frac{PE}{AP} \cdot \frac{AP}{PF} = \frac{MQ}{MB} \cdot \frac{MC}{MQ} = 1.$$

Vậy $$P$$ là trung điểm $$EF$$. $$\square$$

*(Khi $$P \equiv O$$ thì $$QD$$ là tiếp tuyến tại $$D$$ của $$(O)$$, ta thu lại Bài toán 1.)*

**Bài toán 3.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$D$$ là một điểm thuộc cung $$BC$$ không chứa $$A$$. Tiếp tuyến tại $$D$$ của $$(O)$$ cắt $$BC$$ tại $$T$$. Đường tròn ngoại tiếp tam giác $$ODT$$ cắt $$AD$$ tại $$P$$ khác $$D$$. $$PT$$ cắt $$CA, AB$$ tại $$E, F$$. Chứng minh rằng $$P$$ là trung điểm của $$EF$$.*

![Hình 3 — Bài toán 3](/public/epsilon/so-12/figures/fig08-3.svg)

*Lời giải.* Gọi $$M$$ là trung điểm $$BC$$ thì $$M$$ thuộc đường tròn đường kính $$OT$$, cũng là đường tròn ngoại tiếp $$\triangle ODT$$. Từ đó $$\angle DMC = \angle DPT = \angle APF$$ và $$\angle PAF = \angle MCD$$, suy ra $$\triangle APF \sim \triangle CMD$$. Tương tự $$\triangle APE \sim \triangle BMD$$, nên

$$\frac{PE}{PF} = \frac{PE}{AP} \cdot \frac{AP}{PF} = \frac{MD}{MB} \cdot \frac{MC}{MD} = 1.$$

Vậy $$P$$ là trung điểm $$EF$$. $$\square$$

**Bài toán 4.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và điểm $$P$$ bất kỳ. $$AP$$ cắt $$(O)$$ tại $$D$$ khác $$A$$. $$Q$$ là điểm bất kỳ thuộc $$BC$$. Đường tròn ngoại tiếp tam giác $$PQD$$ cắt $$BC$$ tại $$T$$ khác $$Q$$. $$TP$$ cắt $$CA, AB$$ tại $$E, F$$. Chứng minh rằng $$\frac{PE}{PF} = \frac{QC}{QB}$$.*

![Hình 4 — Bài toán 4](/public/epsilon/so-12/figures/fig08-4.svg)

*Lời giải.* Ta có $$\angle QDC = \angle DPT = \angle APF$$ và $$\angle PAF = \angle QCD$$, nên $$\triangle QCD \sim \triangle PAF$$. Tương tự $$\triangle QBD \sim \triangle PAE$$. Từ đó

$$\frac{PE}{PF} = \frac{PE}{AP} \cdot \frac{AP}{PF} = \frac{QD}{QB} \cdot \frac{QC}{QD} = \frac{QC}{QB}. \quad \square$$

## Chùm đường thẳng và trường hợp riêng đối xứng

**Bài toán 5.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$P$$ là một điểm trên cung $$BC$$ không chứa $$A$$ của $$(O)$$. Tiếp tuyến tại $$P$$ của $$(O)$$ cắt $$BC$$ tại $$T$$. $$AP$$ cắt đường thẳng qua $$T$$ vuông góc $$OA$$ tại $$Q$$. $$M$$ là trung điểm $$AQ$$. $$TM$$ cắt $$AB, AC$$ lần lượt tại $$X, Y$$. Chứng minh rằng $$M$$ là trung điểm $$XY$$.*

![Hình 5 — Bài toán 5](/public/epsilon/so-12/figures/fig08-5.svg)

*Lời giải thứ nhất (hàng điểm điều hòa).* Gọi $$AD$$ là đường kính của $$(O)$$ và $$AD$$ cắt $$TQ$$ tại $$E$$. Qua $$A$$ kẻ đường thẳng song song $$TM$$ cắt $$TQ$$ tại $$R$$. Do $$M$$ là trung điểm $$AQ$$ nên $$T$$ là trung điểm $$QR$$. Gọi $$AB, AC$$ giao $$ET$$ tại $$K, L$$. Vì $$AD$$ là đường kính nên $$\angle ACD = 90^\circ = \angle DEL$$, do đó tứ giác $$DCLE$$ nội tiếp. Suy ra $$\angle CLK = \angle CDA = \angle CBA$$, nên tứ giác $$BCLK$$ nội tiếp. Lại có $$PT$$ tiếp xúc $$(O)$$ nên

$$\angle PQT = \angle K + \angle PAB = \angle ACB + \angle PCB = \angle ACP = 180^\circ - \angle ABP = 180^\circ - \angle APT = \angle TPQ.$$

Do đó $$\triangle TPQ$$ cân tại $$T$$. Kết hợp với $$BCLK$$ nội tiếp và $$PT$$ là tiếp tuyến của $$(O)$$, ta có $$TQ^2 = TP^2 = \overline{TB}\cdot\overline{TC} = \overline{TL}\cdot\overline{TK}$$. Vì $$T$$ là trung điểm $$QR$$, theo hệ thức Newton ta có $$(LK, QR) = -1$$, suy ra $$A(LK, QR) = -1$$. Do $$AQ \parallel TM$$, từ liên hệ tỷ số đơn và tỷ số kép suy ra $$M$$ là trung điểm $$XY$$. $$\square$$

*Lời giải thứ hai (thuần túy hình học).* Dựng $$D, E, R$$ như trên. Dễ thấy tứ giác $$PDEQ$$ nội tiếp, suy ra $$\angle Q = \angle ADP = 180^\circ - \angle ABP = 180^\circ - \angle APT = \angle TPQ$$, nên $$\triangle PTQ$$ cân tại $$T$$, kéo theo $$\triangle TPR$$ cân tại $$T$$. Do tứ giác $$APER$$ nội tiếp nên $$\angle OAP = \angle TRP$$, suy ra hai tam giác cân $$OAP$$ và $$TRP$$ đồng dạng, dẫn đến $$\triangle POT \sim \triangle PAR$$. Từ đó $$\angle POT = \angle PAR = \angle PMT$$, nên $$M$$ thuộc đường tròn đường kính $$OT$$ và $$OM \perp XY$$. Gọi $$N$$ là trung điểm $$BC$$, ta có $$\angle PNC = \angle PMT = \angle AMX$$ và $$\angle PCN = \angle MAX$$, nên $$\triangle AMX \sim \triangle CNP$$. Tương tự $$\triangle AMY \sim \triangle BNP$$. Suy ra

$$\frac{MX}{MY} = \frac{MX}{AM} \cdot \frac{AM}{MY} = \frac{NP}{NC} \cdot \frac{NB}{NP} = 1.$$

Vậy $$M$$ là trung điểm $$XY$$. $$\square$$

*(Khi $$E \equiv D$$ ta thu lại Bài toán 1.)*

**Bài toán 6.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$M$$ là trung điểm $$BC$$. $$AM$$ cắt $$(O)$$ tại $$P$$ khác $$A$$. Tiếp tuyến tại $$P$$ của $$(O)$$ cắt $$BC$$ tại $$T$$. Một đường thẳng qua $$T$$ cắt $$(O)$$ tại $$K, L$$. $$AK, AL$$ cắt $$BC$$ tại $$U, V$$. Chứng minh rằng $$M$$ là trung điểm của $$UV$$.*

![Hình 6 — Bài toán 6](/public/epsilon/so-12/figures/fig08-6.svg)

*Lời giải thứ nhất.* Gọi $$AD$$ là đường kính của $$(O)$$. Đường thẳng qua $$T$$ vuông góc $$AD$$ cắt $$AD, AP$$ tại $$E, Q$$; gọi $$PD$$ cắt $$QE$$ tại $$R$$. Tương tự lời giải 2 của Bài toán 5, tứ giác $$PDEQ$$ nội tiếp, $$\triangle PTQ$$ và $$\triangle TPR$$ cân tại $$T$$, tứ giác $$APER$$ nội tiếp và $$\triangle POT \sim \triangle PAR$$. Từ đó $$\angle PMT = \angle POT = \angle PAR$$, suy ra $$AR \parallel MT$$ nên $$M$$ là trung điểm $$AQ$$. Áp dụng Bài toán 5 vào tam giác $$AKL$$ suy ra $$M$$ là trung điểm $$UV$$. $$\square$$

*Lời giải thứ hai.* Gọi $$N$$ là trung điểm $$KL$$ thì $$M, N, P$$ đều thuộc đường tròn đường kính $$OT$$. Từ đó $$\angle AMU = \angle TMP = \angle TNP$$ và $$\angle MAU = \angle PLN$$, nên $$\triangle LPN \sim \triangle AUM$$. Tương tự $$\triangle KPN \sim \triangle AVM$$. Suy ra

$$\frac{MU}{MV} = \frac{MU}{AM} \cdot \frac{AM}{MV} = \frac{NP}{NL} \cdot \frac{NK}{NP} = 1.$$

Vậy $$M$$ là trung điểm $$UV$$. $$\square$$

## Mở rộng sang tứ giác nội tiếp

Trong [4], Trần Minh Ngọc đề xuất mở rộng Bài toán 1 sang tứ giác nội tiếp:

**Bài toán 7.** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ với $$AE, BF$$ là đường kính của $$(O)$$. $$EF$$ cắt $$CD$$ tại $$T$$. $$OT$$ cắt $$AD, BC$$ tại $$M, N$$. Chứng minh rằng $$O$$ là trung điểm $$MN$$.*

Để giải bằng hình học thuần túy, ta dùng bổ đề sau:

**Bổ đề 7.1.** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. $$AB$$ cắt $$CD$$ tại $$E$$. Các điểm $$P, Q$$ thuộc $$BD, AC$$ sao cho $$AP, BQ$$ cùng vuông góc với $$OE$$. Khi đó $$E, P, Q$$ thẳng hàng.*

![Hình 7 — Bổ đề 7.1](/public/epsilon/so-12/figures/fig08-7.svg)

*Chứng minh.* Qua $$E$$ kẻ đường thẳng vuông góc với $$OE$$ cắt $$CA, BD$$ tại $$K, L$$. Theo bài toán con bướm thì $$E$$ là trung điểm $$KL$$. Từ đó

$$\frac{AP}{BQ} = \frac{AP}{EL} \cdot \frac{EK}{BQ} = \frac{AB}{EB} \cdot \frac{EA}{AB} = \frac{EA}{EB}.$$

Theo định lý Thales đảo suy ra $$E, P, Q$$ thẳng hàng. $$\square$$

![Hình 8 — Bài toán 7](/public/epsilon/so-12/figures/fig08-8.svg)

*Lời giải thứ nhất của Bài toán 7.* Dễ thấy $$ABEF$$ là hình chữ nhật. Gọi $$MN$$ cắt $$AF, BE$$ tại $$G, H$$ thì $$O$$ là trung điểm $$GH$$. Ta chứng minh $$MG = NH$$. Gọi $$K, L$$ thuộc $$DE, FC$$ sao cho $$FK, EL \perp OT$$. Theo Bổ đề 7.1, $$K, L$$ thẳng hàng với $$T$$, suy ra $$\frac{EL}{FK} = \frac{TE}{TF} = \frac{EG}{FH} = \frac{HA}{GB}$$. Lại có $$\angle MAH = \angle SEF$$ và $$\angle AHM = \angle THF = 90^\circ - \angle HTF = \angle SFE$$ (với $$S$$ là giao điểm phù hợp hay từ góc chắn cung), nên $$\triangle AHM \sim \triangle EFK$$. Tương tự $$\triangle BGN \sim \triangle FEL$$. Do đó

$$\frac{HM}{GN} = \frac{HM}{HA} \cdot \frac{HA}{GB} \cdot \frac{GB}{GN} = \frac{FK}{FE} \cdot \frac{EL}{FK} \cdot \frac{EF}{EL} = 1.$$

Suy ra $$MG = NH$$, và vì $$O$$ là trung điểm $$GH$$ nên $$O$$ là trung điểm $$MN$$. $$\square$$

*Lời giải thứ hai (Lê Thị Hải Linh, lớp 12 chuyên Toán Bắc Ninh).* Gọi $$OD$$ cắt $$NE$$ tại $$P$$. Áp dụng định lý Pascal đảo cho bộ sáu điểm $$\begin{pmatrix} D & B & E \\ F & P & C \end{pmatrix}$$ với $$O, N, T$$ thẳng hàng suy ra $$P \in (O)$$. Từ đó tứ giác $$APED$$ là hình chữ nhật, suy ra $$O$$ là trung điểm $$MN$$. $$\square$$

*(Khi $$A \equiv B$$ ta thu lại Bài toán 1.)*

**Bài toán 8 (Đề nghị luyện tập).** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ và $$P$$ trên trung trực $$AB$$. $$PA, PB$$ cắt $$(O)$$ tại $$E, F$$ khác $$A, B$$. Các điểm $$M, N$$ lần lượt thuộc $$BC, AD$$ sao cho $$EM \parallel AD$$ và $$FN \parallel BC$$. $$MN$$ cắt $$AE, BF$$ tại $$K, L$$. Chứng minh rằng điểm đẳng giác của $$O$$ trong tam giác $$PKL$$ cách đều $$M, N$$.*

**Bài toán 9.** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$. $$M$$ là trung điểm $$CD$$. $$AM, BM$$ cắt $$(O)$$ tại $$E, F$$ khác $$A, B$$. $$EF$$ cắt $$CD$$ tại $$T$$. Một đường thẳng qua $$T$$ cắt $$(O)$$ tại $$K, L$$. $$AK, BL$$ cắt $$CD$$ tại $$U, V$$. Chứng minh rằng $$M$$ là trung điểm $$UV$$.*

![Hình 9 — Bài toán 9](/public/epsilon/so-12/figures/fig08-9.svg)

*Lời giải.* Gọi $$KM$$ cắt $$EV$$ tại $$S$$. Áp dụng định lý Pascal đảo cho $$\begin{pmatrix} S & F & L \\ A & K & E \end{pmatrix}$$ với $$M, V, T$$ thẳng hàng suy ra $$S \in (O)$$. Từ đó áp dụng định lý con bướm cho tứ giác $$AKES$$ suy ra $$M$$ là trung điểm $$UV$$. $$\square$$

## Các bài toán luyện tập

**Bài toán 10.** *Cho tam giác $$ABC$$ vuông tại $$A$$. $$D$$ là điểm sao cho $$CD \perp BC$$. $$M$$ là trung điểm $$BC$$. $$DM$$ cắt $$AB$$ tại $$E$$. $$F$$ thuộc $$AD$$ sao cho $$BF \parallel CE$$. Chứng minh rằng $$BF \perp CF$$.*

**Bài toán 11.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ có đường cao $$AD$$. $$E, F$$ là hình chiếu của $$D$$ lên $$CA, AB$$. $$EF$$ cắt $$BC$$ tại $$G$$. $$AG$$ cắt $$(O)$$ tại $$L$$ khác $$A$$. $$K$$ đối xứng $$A$$ qua $$BC$$. Đường tròn ngoại tiếp tam giác $$AKL$$ cắt $$CA, AB$$ tại $$M, N$$ khác $$A$$.*
- *a) Gọi $$P$$ là trung điểm $$MN$$. Chứng minh rằng $$\angle PAC = \angle DAB$$.*
- *b) Gọi $$Q, R$$ là trung điểm $$BC, EF$$. Chứng minh rằng $$P, Q, R$$ thẳng hàng.*

**Bài toán 12.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với $$AD$$ là đường kính của $$(O)$$. Tiếp tuyến tại $$D$$ của $$(O)$$ cắt $$BC$$ tại $$T$$. Tiếp tuyến tại $$B, C$$ của $$(O)$$ cắt nhau tại $$S$$. Chứng minh rằng đường thẳng qua $$O$$ vuông góc với $$OT$$ chia đôi $$AS$$.*

**Bài toán 13.** *Cho tứ giác $$ABCD$$ nội tiếp đường tròn $$(O)$$ với $$AE, BF$$ là đường kính của $$(O)$$. $$EF$$ cắt $$CD$$ tại $$T$$. Tiếp tuyến tại $$C, D$$ của $$(O)$$ cắt nhau tại $$S$$. Tiếp tuyến tại $$A, B$$ của $$(O)$$ cắt nhau tại $$R$$. Chứng minh rằng đường thẳng qua $$O$$ vuông góc $$OT$$ chia đôi $$SR$$.*

## Tài liệu tham khảo

1. Topic *Tangent to circumcircle at antipode meets sideline*: `http://artofproblemsolving.com/community/c6h108346`
2. Topic *Equal segments?*: `http://artofproblemsolving.com/community/c6h110996`
3. Darij Grinberg: `http://web.mit.edu/~darij/www/Butterfly.zip`
4. Trần Minh Ngọc: `https://tranminhngocctlhp.wordpress.com/2015/03/11/xung-quanh-mot-bai-toan-kinhdien/`
