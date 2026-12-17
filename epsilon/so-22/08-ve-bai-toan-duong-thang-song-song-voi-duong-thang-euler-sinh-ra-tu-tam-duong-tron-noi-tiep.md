---
layout: epsilon_article
issue_slug: "so-22"
slug: "08-ve-bai-toan-duong-thang-song-song-voi-duong-thang-euler-sinh-ra-tu-tam-duong-tron-noi-tiep"
section: "Hình học"
title: "Về bài toán đường thẳng song song với đường thẳng Euler sinh ra từ tâm đường tròn nội tiếp"
author: "Trần Quang Hùng"
pages: "82–88"
year: 2022
lang: vi
permalink: /epsilon/so-22/ve-bai-toan-duong-thang-song-song-voi-duong-thang-euler-sinh-ra-tu-tam-duong-tron-noi-tiep/
---

*Trần Quang Hùng*  
*Ngày 13 tháng 8 năm 2022*

**Tóm tắt.** Bài viết này giới thiệu hai lời giải cho bài toán đường thẳng song song với đường thẳng Euler sinh ra từ tâm nội tiếp đề nghị bởi tác giả trên diễn đàn AoPS. Cùng với đó là một số phân tích, bình luận và đôi lời tản mạn.

## 1. Mở đầu

Trong cùng một tam giác thì khái niệm đường thẳng Euler và tâm nội tiếp "dường như" không mấy liên quan. Thường thì đường thẳng Euler chỉ liên quan tới các điểm như trọng tâm, trực tâm, tâm đường tròn ngoại tiếp, tâm đường tròn Euler, hoặc xa hơn là một số điểm như de Longchamps, điểm Exeter v.v... Điều này khá dễ hiểu bởi đường thẳng Euler hầu như không liên quan tới tia phân giác của các góc tam giác. Tuy vậy ít không có nghĩa là không "tồn tại". Bài viết này giới thiệu với các bạn một bài toán dựng một đường thẳng song song với đường thẳng Euler từ tâm đường tròn nội tiếp tam giác.

Cuối bài viết này, tác giả cũng có đôi lời bàn về tọa độ trong hình học.

## 2. Bài toán và lời giải

Trong [3], tác giả Trần Quang Hùng đề nghị bài toán sau:

**Bài toán.** *Cho tam giác $$ABC$$ với tâm đường tròn nội tiếp $$I$$. $$N$$ là tâm đường tròn Euler của tam giác $$IBC$$. $$K$$ là tâm ngoại tiếp của tam giác $$NBC$$. $$L$$ là điểm đối xứng của $$K$$ qua $$BC$$. Chứng minh rằng $$NL$$ song song với đường thẳng Euler của tam giác $$ABC$$.*

Thoạt nhìn bài toán này trông có vẻ khá "dễ" khi đề bài ngắn gọn với toàn các "nguyên liệu" quen thuộc đó là tâm đường tròn nội tiếp, tâm đường tròn Euler, tâm đường tròn ngoại tiếp, đối xứng trục v.v... Tuy vậy khi thực hành phân tích kỹ để giải thì bài toán trên không phải "dễ".

Chúng tôi xin giới thiệu ở đây hai lời giải, lời giải thứ nhất dùng tọa độ phức của tác giả bài toán, lời giải thứ hai dùng hình học thuần túy của tác giả Nguyễn Cung Thành. (Thành hiện là học sinh lớp 11A1 Toán trường THPT chuyên KHTN, ĐHKHTN, ĐHQGHN).

Lời giải thứ nhất tham khảo từ [3].

*Lời giải thứ nhất.* Trong mặt phẳng phức, chọn hệ trục sao cho đường tròn ngoại tiếp $$(O)$$ của tam giác $$ABC$$ là đường tròn đơn vị với tọa độ các điểm $$A(a^2)$$, $$B(b^2)$$, $$C(c^2)$$. Khi đó theo [4] tâm đường tròn nội tiếp có tọa độ $$I(-ab - bc - ca)$$. Giao điểm của $$AI$$ và $$(O)$$ là điểm có tọa độ $$J(-bc)$$. $$J$$ cũng là tâm đường tròn ngoại tiếp tam giác $$IBC$$. Tâm đường tròn Euler $$N$$ của tam giác $$IBC$$ là trung điểm của đoạn $$IJ'$$ với $$J'$$ có tọa độ $$j' = b^2 + c^2 - b^2c^2 \cdot \dfrac{-1}{bc} = b^2 + c^2 + bc$$ (chính là đối xứng của $$J$$ qua $$BC$$). Như vậy, tọa độ $$N$$ là

$$n = \dfrac{i + j'}{2} = \dfrac{b^2 + c^2 - ab - ac}{2}$$

và liên hợp của $$n$$ là

$$\bar{n} = \dfrac{1}{2}\left(\dfrac{1}{b^2} + \dfrac{1}{c^2} - \dfrac{1}{ab} - \dfrac{1}{ac}\right).$$

Tâm $$K$$ của đường tròn ngoại tiếp tam giác $$NBC$$ được cho bởi công thức ([4])

$$k = \dfrac{\begin{vmatrix} b^2 & 1 & 1 \\ c^2 & 1 & 1 \\ n & n\bar{n} & 1 \end{vmatrix}}{\begin{vmatrix} b^2 & \frac{1}{b^2} & 1 \\ c^2 & \frac{1}{c^2} & 1 \\ n & \bar{n} & 1 \end{vmatrix}} = \dfrac{a^2b^2 + a^2c^2 - ab^3 - ac^3 + b^3c + bc^3}{2(bc + a^2)},$$

và khi đó liên hợp của $$k$$ là

$$\bar{k} = \dfrac{a^2b^2 + a^2c^2 - ab^3 - ac^3 + b^3c + bc^3}{2b^2c^2(bc + a^2)}.$$

Điểm $$L$$ đối xứng $$K$$ qua $$BC$$ thì tọa độ của $$L$$ là (xem công thức đối xứng trục trong [4])

$$l = b^2 + c^2 - b^2c^2\bar{k} = \dfrac{a^2b^2 + a^2c^2 + ab^3 + ac^3 + b^3c + c^3b}{2(bc + a^2)},$$

và liên hợp của $$l$$ là

$$\bar{l} = \dfrac{a^2b^2 + a^2c^2 + ab^3 + ac^3 + b^3c + c^3b}{2b^2c^2(bc + a^2)}.$$

Gọi $$H$$ là trực tâm tam giác $$ABC$$ thì $$h = a^2 + b^2 + c^2$$ và liên hợp của $$h$$ là $$\bar{h} = \dfrac{1}{a^2} + \dfrac{1}{b^2} + \dfrac{1}{c^2}$$.

Vậy ta xét

$$\dfrac{l - n}{h} = \dfrac{a(b + c)}{2(bc + a^2)} = \dfrac{\bar{l} - \bar{n}}{\bar{h}}.$$

Từ đẳng thức trên dễ thấy $$\dfrac{l - n}{h}$$ là một số thực $$k$$, nói cách khác $$\overrightarrow{NL} = k\overrightarrow{OH}$$ hay hai đường thẳng $$NL$$ và $$OH$$ song song. $$\square$$

Lời giải thứ hai đến từ trao đổi email trực tiếp của tác giả bài báo này và tác giả Nguyễn Cung Thành.

*Lời giải thứ hai.* Trước tiên, chúng ta chứng minh 3 bổ đề sau:

**Bổ đề 1.** *Cho tam giác $$ABC$$ nội tiếp $$(O)$$, với các đường cao $$BE, CF$$ giao nhau tại $$H$$. $$CH, BH$$ cắt lại $$(O)$$ lần thứ hai tại $$P, Q$$. $$J$$ là trực tâm tam giác $$HPQ$$. Khi đó $$AJ$$ đi qua tâm $$(BOC)$$.*

![Hình minh họa Bổ đề 1](/public/epsilon/so-22/figures/fig08-1.svg)

*Chứng minh.* Gọi $$G$$ là tâm $$(OBC)$$, $$O'$$ đối xứng $$O$$ qua $$BC$$. $$L$$ là tâm $$(JPQ)$$, $$K$$ là trực tâm tam giác $$AEF$$, $$M$$ là trung điểm $$BC$$. Vì $$P, Q$$ đối xứng $$H$$ qua $$AB, AC$$ nên $$A$$ là tâm $$(HPQ)$$, kết hợp với $$H$$ là trực tâm tam giác $$JPQ$$ nên $$AHJL$$ là hình bình hành và $$L, A$$ đối xứng nhau qua $$PQ$$. $$AHO'O$$ cũng là hình bình hành nên $$OLJO'$$ là hình bình hành. Lại vì $$P, Q$$ đối xứng $$H$$ qua $$AB, AC$$ nên $$PQ$$ đi qua $$K$$ ($$PQ$$ là đường thẳng Steiner của $$H$$ ứng với tam giác $$AEF$$), $$PQ$$ là trung trực $$AL$$ nên $$K$$ là trung điểm $$AL$$. Để chứng minh $$A, G, J$$ thẳng hàng thì ta chứng minh:

$$\begin{aligned}
\dfrac{AO}{AL} &= \dfrac{OG}{LJ} \\
\Leftrightarrow \dfrac{AO}{AL} &= \dfrac{OG}{OO'} \\
\Leftrightarrow \dfrac{AO}{AK} &= \dfrac{OG}{OM} \\
\Leftrightarrow \dfrac{R}{AK} &= \dfrac{R}{AH \cdot \sin\angle OBC} \\
\Leftrightarrow \dfrac{AK}{AH} &= \sin\angle OBC \\
\Leftrightarrow \dfrac{AK}{AH} &= \sin\angle ABE \\
\Leftrightarrow \dfrac{AK}{AH} &= \dfrac{AE}{AB}.
\end{aligned}$$

Điều này đúng do $$\triangle AEF \cup \{K\} \backsim \triangle ABC \cup \{H\}$$. $$\square$$

**Bổ đề 2.** *Cho tam giác $$ABC$$ nội tiếp $$(O)$$ ngoại tiếp $$(I)$$. Đường tròn nội tiếp $$(I)$$ tiếp xúc $$BC, CA, AB$$ tại $$D, E, F$$. $$K$$ là điểm Kosnita của tam giác $$DEF$$. Khi đó $$IK$$ song song đường thẳng Euler tam giác $$ABC$$.*

![Hình minh họa Bổ đề 2](/public/epsilon/so-22/figures/fig08-2.svg)

*Chứng minh.* Gọi $$M_a, M_b, M_c$$ lần lượt là các điểm chính giữa cung $$BC, CA, AB$$ của tam giác $$ABC$$. $$H_a, H_b, H_c$$ lần lượt là trực tâm các tam giác $$IBC, ICA, IAB$$. Với chú ý rằng $$M_a, M_b, M_c$$ là tâm các đường tròn ngoại tiếp các tam giác $$IBC, ICA, IAB$$ nên $$M_aH_a, M_bH_b, M_cH_c$$ đồng quy tại $$S$$ nằm trên đường thẳng Euler của tam giác $$ABC$$ ($$S$$ là điểm Schiffler của tam giác $$ABC$$). Mặt khác thì áp dụng bổ đề 1 cho tam giác $$M_aM_bM_c$$ với chú ý rằng $$I$$ là trực tâm tam giác $$M_aM_bM_c$$ ta cũng có $$M_aH_a, M_bH_b, M_cH_c$$ đồng quy tại điểm Kosnita của tam giác $$M_aM_bM_c$$. Từ đây $$S$$ là điểm Kosnita của tam giác $$M_aM_bM_c$$.

Hai tam giác $$DEF$$ và $$M_aM_bM_c$$ vị tự nhau lần lượt nhận $$I, K$$ và $$O, S$$ là tâm đường tròn ngoại tiếp và điểm Kosnita nên $$IK \parallel OS$$ hay $$IK$$ song song đường thẳng Euler tam giác $$ABC$$. $$\square$$

**Bổ đề 3.** *Cho tam giác $$ABC$$ nội tiếp $$(O)$$ đường cao $$AD, CF$$. Đối xứng $$O$$ qua $$AC$$ là $$O_c$$. $$E$$ là hình chiếu của $$C$$ lên $$BO_c$$, đối xứng $$D$$ qua $$AB$$ là $$P$$, $$Q$$ là trung điểm $$AC$$. Khi đó $$PQ \parallel EF$$.*

![Hình minh họa Bổ đề 3](/public/epsilon/so-22/figures/fig08-3.svg)

*Chứng minh.* Gọi $$Q'$$ đối xứng $$Q$$ qua $$AB$$ và $$G$$ là giao của $$BO_c$$ và $$PQ$$. Dễ thấy $$\triangle ABD \backsim \triangle AOQ$$ nên $$\dfrac{AQ'}{AD} = \dfrac{AQ}{AD} = \dfrac{AO}{AB} = \dfrac{AO_c}{AB}$$, từ đó $$\triangle AQ'D \backsim \triangle AO_cB$$. Điều này cho ta $$\angle ABG = \angle ABO_c = \angle ADQ' = \angle APQ = \angle APG$$ hay $$APBG$$ nội tiếp. Từ đây 5 điểm $$A, G, D, B, P$$ thuộc cùng một đường tròn nên $$\angle DPG = \angle DBG = \angle CFE$$ mà $$DP \parallel CF$$ nên $$PQ \parallel EF$$. $$\square$$

**Trở lại bài toán.**

![Hình minh họa chứng minh bài toán chính](/public/epsilon/so-22/figures/fig08-4.svg)

Gọi $$G$$ là tâm đường tròn Euler của tam giác $$BNC$$ thì $$G$$ là trung điểm $$NL$$. Gọi $$Y, Z$$ là trung điểm $$IB, IC$$ và $$EY$$ cắt $$FZ$$ tại $$X$$ thì $$X$$ là điểm Kosnita của tam giác $$DEF$$. Như vậy theo bổ đề 2 ta có $$IX$$ song song với đường thẳng Euler của tam giác $$ABC$$. Ta chỉ cần chứng minh $$IX \parallel NG$$. Gọi $$EF$$ cắt $$IB, IC$$ tại $$H_b, H_c$$ thì $$\angle BH_cC = \angle BH_bC = 90^\circ$$. Từ đó gọi $$CH_b$$ cắt $$BH_c$$ tại $$H$$ thì $$H$$ là trực tâm tam giác $$BIC$$. Gọi $$J$$ là trực tâm tam giác $$BNC$$ và $$BJ_b, CJ_c$$ là đường cao của tam giác $$BNC$$. Gọi $$P, Q$$ là trung điểm $$IH, NJ$$ và $$H_cJ_c$$ giao $$H_bJ_b$$ tại $$S$$. Xét cực và đối cực đường tròn đường kính $$BC$$ thì chú ý rằng $$PH_c, PH_b, QJ_b, QJ_c$$ tiếp xúc $$(BC)$$ nên $$P, S, Q$$ thẳng hàng vì cùng nằm trên đường đối cực của điểm $$W$$ là giao của $$H_bH_c$$ và $$J_bJ_c$$. Mặt khác áp dụng bổ đề 3 cho tam giác $$BIC$$ thì $$XE, XF$$ song song $$SH_c, SH_b$$. Như vậy hai tam giác $$SH_bH_c$$ và $$XFE$$ vị tự nhau nên gọi $$XS$$ cắt $$EF$$ tại $$T$$ thì $$T$$ là tâm vị tự hai tam giác. Từ đây $$\dfrac{\overline{TF}}{\overline{TH_b}} = \dfrac{\overline{TE}}{\overline{TH_c}}$$. Điều này cho ta $$\overline{TE} \cdot \overline{TH_b} = \overline{TF} \cdot \overline{TH_c}$$ hay $$\mathcal{P}_{T/(IB)} = \mathcal{P}_{T/(IC)}$$. Qua đó $$T$$ nằm trên $$ID$$.

Đường thẳng qua $$T$$ song song $$BC$$ cắt $$AC, AB$$ tại $$U, V$$. Khi đó vì $$ITVF$$ và $$ITEU$$ nội tiếp nên $$\angle IVT = \angle IFT = \angle IET = \angle IUT$$ hay tam giác $$IVU$$ cân tại $$I$$. Từ bổ đề hình thang ta suy ra $$AT$$ đi qua trung điểm $$M$$ của $$BC$$. Vì $$H_b$$ nằm trên đường trung bình ứng với đỉnh $$C$$ của tam giác $$ABC$$ nên $$H_bM \parallel AB$$. Gọi $$M_a$$ là điểm chính giữa cung $$BC$$ không chứa $$A$$ của $$(O)$$ thì $$M_a$$ là tâm $$(BIC)$$. Như vậy, ta sẽ có $$M_aM = \dfrac{1}{2}IH = IP$$. Từ đây, áp dụng định lí Thales thì $$\dfrac{IT}{IP} = \dfrac{IT}{M_aM} = \dfrac{AT}{AM} = \dfrac{FT}{FH_b} = \dfrac{XT}{XS}$$. Như vậy $$XI \parallel PS \equiv PQ$$ mà qua phép vị tự tâm $$M$$ tỉ số $$2$$ thì $$NG$$ biến thành $$PQ$$. Như vậy $$XI \parallel NG$$ nên ta có điều phải chứng minh. $$\square$$

## 3. Đôi lời bàn

Tác giả bài báo cũng lưu ý rằng tác giả còn có một lời giải khác dùng tọa độ Barycentric khá ngắn gọn, tuy nhiên bạn đọc có thể tự khám phá lời giải này. Một ý tưởng giải khác dùng "điểm động" có thể xem ở [3]. Một lời giải khác dùng bổ đề của Telv Cohl đối với tâm đường tròn Euler của tam giác $$IBC$$ cũng có thể xem trong [3].

Bài toán này được tác giả dùng trong quá trình tập huấn đội dự tuyển lớp 10 trường THPT chuyên KHTN. Trong quá trình làm việc, tôi đã nhận được hai lời giải khác nhau, một trong số đó là của bạn Thành như trên. Nhân việc này thì tôi cũng có một vài cảm nhận riêng. Trước tiên tôi mừng vì các em học sinh THPT chuyên KHTN đã chịu khó tìm tòi sau giờ học, kết quả là đã thực hiện được lời giải trên với ba bổ đề. Việc tích lũy kiến thức để tạo ra ba bổ đề đòi hỏi tác giả lời giải phải đọc nhiều. Tuy nhiên, lời giải cũng có thể còn đôi chỗ chưa được quá chặt chẽ, nhưng tác giả bài viết mong bạn đọc hãy châm trước một số "lỗi" này vì tác giả của lời giải còn trẻ tuổi và đã rất cố gắng.

Nếu so sánh về mặt câu chữ thì cảm giác như lời giải tọa độ ngắn gọn hơn. Nhưng thực chất trong lời giải tọa độ, đã sử dụng nhiều bổ đề phối hợp mà có thể khi đọc ta không để ý, vậy nếu diễn giải rõ các bổ đề này thì hàm lượng kiến thức sử dụng của lời giải tọa độ không ngắn hơn. Bạn đọc cũng không vội đưa ra thêm nhiều so sánh hơn giữa hai lời giải vì tác giả bài báo khi đưa ra cả hai lời giải chỉ muốn nói một điều, đó là các cách tiếp cận cho một bài toán rất phong phú. Chúng ta có thể đi hai con đường hoàn toàn khác hẳn nhau nhưng vẫn tới cùng một đích.

Qua bài toán này tác giả cũng nhấn mạnh một điều, việc đưa ra một vài bài toán thách thức "đủ tốt" cho các em học sinh chuyên toán là một việc làm quan trọng trong việc giảng dạy học sinh chuyên Toán. Tuy nhiên tôi xin phép bàn về chủ đề "giảng dạy học sinh chuyên toán" ở một bài viết khác.

Ngày trước, tôi đã có dịp được đọc hai cuốn sách về số phức trong hình học phẳng viết bằng tiếng Việt, một cuốn của GS Đoàn Quỳnh và một cuốn của TS Nguyễn Hữu Điển. Phải nói rằng tác giả ấn tượng và thích thú hai cuốn sách này. Đây cũng là hai cuốn sách mà tác giả khuyên các bạn học sinh chuyên toán nên đọc để có kiến thức về tọa độ phức. Gần đây nhiều tài liệu số phức trong hình học phẳng viết bằng tiếng Việt tràn lan. Tôi có từng nhìn qua một tài liệu thì cảm nhận người viết đó không hiểu lắm về tọa độ và chủ yếu đi dịch và chép lại y nguyên tài liệu nước ngoài. Trong suốt bài viết này, tôi chỉ tham khảo tài liệu [4] cho phương pháp tọa độ phức.

Bài toán trên được sáng tác trong lúc tác giả có dịp được đồng hành với đội tuyển Việt Nam dự thi Olympic Toán quốc tế (IMO) năm 2022 ở Na Uy. Tác giả xin bày tỏ sự biết ơn chân thành tới thầy **Lê Anh Vinh** và thầy **Lê Bá Khánh Trình**, hai người thầy lớn đã đồng hành với Olympic của Việt Nam suốt nhiều năm qua.

## Tài liệu

[1] Trần Quang Hùng, Nguyễn Tiến Dũng, Đào Thị Hoa Mai, Nguyễn Đăng Quả, Đỗ Xuân Long, *Tuyển chọn các chuyên đề bồi dưỡng học sinh giỏi Toán 9 hình học*, NXBĐHQG năm 2021.

[2] Trần Quang Hùng, *Mỗi tuần một bài toán hình học*, NXBĐHQG năm 2017.

[3] Trần Quang Hùng, *Topic: Line is parallel to the Euler generating from the incenter*, từ diễn đàn AoPS, `https://artofproblemsolving.com/community/q1h2883440p25768960`.

[4] Evan Chen, *Bashing Geometry with Complex Numbers*, `https://web.evanchen.cc/handouts/cmplx/en-cmplx.pdf`.
