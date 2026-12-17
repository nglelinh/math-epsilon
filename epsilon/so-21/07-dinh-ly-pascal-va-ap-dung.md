---
layout: epsilon_article
issue_slug: "so-21"
slug: "07-dinh-ly-pascal-va-ap-dung"
section: "TOÁN OLYMPIC"
title: "Định lý Pascal và áp dụng"
author: "Lê Viết Ân (Tp.HCM), Nguyễn Duy Phước (Thừa Thiên - Huế)"
pages: "74–92"
year: 2022
lang: vi
permalink: /epsilon/so-21/07-dinh-ly-pascal-va-ap-dung/
---

**Tóm tắt.** Định lý Pascal cho đường tròn là một trong những kết quả kinh điển nhất của hình học sơ cấp. Trong bài viết này, chúng tôi xin đề cập đến một chứng minh mới khá đơn giản dựa vào định lý về tâm đẳng phương của ba đường tròn được chúng tôi phát hiện trong quá trình giảng dạy. Bên cạnh đó sẽ nêu lên một vài ứng dụng ứng với những trường hợp đặc biệt của nó để bạn đọc thấy được sự ứng dụng tuyệt vời của định lý này.

---

## 1. Giới thiệu

Nội dung của định lý Pascal thường được phát biểu như sau:

**Định lý 1.** *Cho sáu điểm $$A, B, C, A', B', C'$$ cùng nằm trên một đường tròn. Đặt $$X = BC' \cap B'C$$, $$Y = CA' \cap C'A$$ và $$Z = AB' \cap A'B$$. Khi đó $$X, Y, Z$$ thẳng hàng.*

![Hình vẽ định lý Pascal ứng với bộ điểm (A B C; A' B' C')](/public/epsilon/so-21/figures/fig07-1.svg)

*Hình vẽ định lý Pascal ứng với bộ điểm $$\begin{pmatrix} A & B & C \\ A' & B' & C' \end{pmatrix}$$.*

## 2. Chứng minh

Có rất nhiều cách để chứng minh định lý Pascal, trong đó có một cách của tác giả Jan van Yzeren (xem tại [1]), là dùng tứ giác nội tiếp đưa về hai tam giác vị tự rất đẹp. Tuy nhiên trong bài viết này, chúng tôi cũng dùng một cách chứng minh bằng tứ giác nội tiếp kết hợp với trục đẳng phương như sau:

![Hình chứng minh định lý Pascal bằng tứ giác nội tiếp và trục đẳng phương](/public/epsilon/so-21/figures/fig07-2.svg)

*Lời giải.* Vẽ đường tròn ngoại tiếp tam giác $$ZBB'$$ cắt $$YZ$$ tại $$P$$ khác $$Z$$. Gọi $$(O)$$ là đường tròn đi qua sáu điểm $$A, B, C, A', B', C'$$. Khi đó

$$
\begin{aligned}
\widehat{YCB'} &= \widehat{A'CB'} && \text{(vì } Y \in A'C\text{)} \\
&= \widehat{A'BB'} && \text{(vì tứ giác } A'BCB' \text{ nội tiếp)} \\
&= \widehat{ZBB'} && \text{(vì } Z \in A'B\text{)} \\
&= \widehat{ZPB'} && \text{(vì tứ giác } ZBPB' \text{ nội tiếp)} \\
&= \widehat{YPB'} && \text{(vì } P \in YZ\text{)}.
\end{aligned}
$$

Suy ra tứ giác $$B'YPC$$ nội tiếp.

Chứng minh tương tự, cũng có tứ giác $$C'BYP$$ nội tiếp.

Áp dụng định lý về tâm đẳng phương cho hai đường tròn ngoại tiếp của các tam giác $$CB'Y, BC'Y$$ và đường tròn $$(O)$$ với chú ý $$X = B'C \cap BC'$$ thì ba trục đẳng phương $$B'C, BC'$$ và $$YP$$ đồng quy (tại $$X$$). Do đó $$YZ$$ đi qua $$X$$, tức là ba điểm $$X, Y, Z$$ thẳng hàng. $$\square$$

## 3. Các trường hợp suy biến của định lý Pascal

Từ định lý Pascal, ta xem xét một số tình huống có thể xảy ra của cấu hình của định lý, chẳng hạn:

- Nếu cho xảy ra $$X = BC' \cap B'C = \infty$$, tức $$BC' \parallel B'C$$ thì khi đó $$YZ \parallel BC' \parallel B'C$$.
- Còn nếu cho xảy ra một cặp điểm trùng nhau, hai cặp điểm trùng nhau hoặc thậm chí ba cặp điểm trùng nhau trong sáu điểm $$A, B, C, A', B', C'$$ thì khi đó lục giác suy biến thành ngũ giác, tứ giác, tam giác, chẳng hạn như $$A \equiv A'$$ thì đường thẳng $$AA'$$ trở thành tiếp tuyến của đường tròn $$(O)$$ tại $$A$$, chúng ta còn thu thêm nhiều kết quả đặc biệt nữa.

## 4. Một số ví dụ

**Ví dụ 1.** *Cho đường tròn $$(O)$$. $$AB, CD$$ là hai dây cung của $$(O)$$. Gọi $$E$$ là giao điểm của $$AD$$ và $$BC$$. $$MN, PQ$$ là hai dây cung khác $$AD, BC$$ của $$(O)$$ và đi qua $$E$$. Gọi $$X$$ là giao điểm của $$MQ$$ và $$AB$$, $$Y$$ là giao điểm của $$NP$$ và $$CD$$. Chứng minh rằng ba điểm $$X, E, Y$$ thẳng hàng.*

![Hình minh họa Ví dụ 1](/public/epsilon/so-21/figures/fig07-3.svg)

*Lời giải.* Gọi $$Z$$ là giao điểm của $$BP$$ và $$MD$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & M & P \\ Q & B & D \end{pmatrix}$$ ta thu được ba điểm $$X, Z, E$$ thẳng hàng.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} M & P & C \\ B & D & N \end{pmatrix}$$ ta thu được ba điểm $$Z, Y, E$$ thẳng hàng.

Suy ra bốn điểm $$X, Y, Z, E$$ thẳng hàng. $$\square$$

**Nhận xét 1.** Chúng ta nhận thấy không có bộ sáu điểm nào để suy ra ba điểm $$X, E, Y$$ thẳng hàng một cách trực tiếp bằng định lý Pascal. Điều này đòi hỏi chúng ta cần dựng thêm điểm phụ $$Z$$ sau đó chỉ ra bốn điểm $$X, Y, Z, E$$ thẳng hàng.

**Ví dụ 2 (Lê Viết Ân).** *Cho tam giác $$ABC$$, phân giác $$AP$$. Điểm $$D$$ nằm trên đoạn $$AP$$ sao cho $$\widehat{BDP} > \widehat{DCB}$$ và $$\widehat{CDP} > \widehat{DBC}$$. Lấy điểm $$K$$ nằm cùng nửa mặt phẳng chứa $$B$$ có bờ là $$AP$$ sao cho $$\widehat{KDP} = \widehat{DCB}$$ và $$\widehat{BKD} = \widehat{ACB}$$, và lấy điểm $$L$$ nằm cùng nửa mặt phẳng chứa $$C$$ có bờ là $$AP$$ sao cho $$\widehat{LDP} = \widehat{DBC}$$ và $$\widehat{CLD} = \widehat{ABC}$$. Giả sử $$BK$$ và $$CL$$ phân biệt và cắt nhau tại $$X$$. Chứng minh rằng $$AP$$ đi qua $$X$$.*

![Hình minh họa Ví dụ 2](/public/epsilon/so-21/figures/fig07-4.svg)

*Lời giải.* Kéo dài $$DK, DL$$ thứ tự cắt $$AC, AB$$ tại $$E, F$$. Ta sẽ chứng minh sáu điểm $$B, C, E, F, K, L$$ cùng nằm trên một đường tròn.

Gọi $$E', F'$$ thứ tự là đối xứng của $$E, F$$ qua phân giác $$AP$$ của $$\widehat{BAC}$$. Suy ra $$E' \in AB$$ và $$F' \in AC$$, hơn nữa: $$\widehat{E'DA} = \widehat{EDA} = \widehat{KDP} = \widehat{DCB}$$ và $$\widehat{F'DA} = \widehat{FDA} = \widehat{LDP} = \widehat{DBC}$$.

Áp dụng định lý sin cho tam giác $$ADE', ADF'$$ và $$DBC$$ với chú ý $$\widehat{E'AD} = \widehat{F'AD}$$, ta có:

$$
\frac{AE'}{AF'} : \frac{DE'}{DF'} = \frac{AE'}{DE'} : \frac{AF'}{DF'} = \frac{\sin\widehat{ADE'}}{\sin\widehat{E'AD}} : \frac{\sin\widehat{ADF'}}{\sin\widehat{F'AD}} = \frac{\sin\widehat{ADE'}}{\sin ADF'} = \frac{\sin DCB}{\sin\widehat{DBC}} = \frac{DB}{DC}.
$$

Suy ra

$$
\frac{AE'}{AF'} = \frac{DB \cdot DE'}{DC \cdot DF'}.
$$

Mặt khác: $$\widehat{E'DF'} = \widehat{E'DA} + \widehat{F'DA} = \widehat{DCB} + \widehat{DBC} = 180^\circ - \widehat{BDC}$$.

Suy ra $$\widehat{E'DF'} + \widehat{BDC} = 180^\circ$$.

Do đó $$\widehat{BDF'} + \widehat{CDE'} = 180^\circ$$. Suy ra $$\sin\widehat{BDE'} = \sin\widehat{CDF'}$$.

Chú ý rằng $$D$$ nằm trên phân giác góc $$BAC$$ nên $$D$$ cách đều $$AB$$ và $$AC$$. Suy ra

$$
\frac{BE'}{CF'} = \frac{S_{DBE'}}{S_{CDF'}} = \frac{\frac{DB \cdot DE' \cdot \sin\widehat{BDE'}}{2}}{\frac{DC \cdot DF' \cdot \sin\widehat{CDF'}}{2}} = \frac{DB \cdot DE'}{CD \cdot CF'}.
$$

Do đó $$\frac{AE'}{AF'} = \frac{BE'}{CF'}$$. Theo định lý Thales đảo, ta có $$E'F' \parallel BC$$. Suy ra $$\widehat{AE'F'} = \widehat{ABC}$$. Mặt khác, chú ý hai tam giác $$AEF$$ và $$AE'F'$$ đối xứng nhau qua $$AD$$ nên $$\widehat{AEF} = \widehat{AE'F'}$$ nên $$\widehat{AEF} = \widehat{ABC} = \widehat{FBC}$$. Suy ra tứ giác $$BCEF$$ nội tiếp.

Bây giờ chú ý rằng $$\widehat{EKB} = \widehat{DKB} = \widehat{ACB} = \widehat{ECB}$$ nên tứ giác $$BKCE$$ nội tiếp.

Chứng minh tương tự, cũng có tứ giác $$CLBF$$ nội tiếp.

Từ đó ta suy ra lục giác $$BKLCEF$$ nội tiếp. Đến đây, áp dụng định lý Pascal cho sáu điểm $$\begin{pmatrix} B & E & L \\ C & F & K \end{pmatrix}$$ thì ba điểm $$X = BK \cap CL$$, $$A = BF \cap CE$$ và $$D = EK \cap FL$$ thẳng hàng hay $$AP$$ đi qua $$X$$. $$\square$$

**Ví dụ 3.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P, Q$$ là hai điểm nằm trên $$(O)$$. Gọi $$A'$$ là điểm đối xứng với $$P$$ qua $$BC$$, $$A''$$ là giao điểm của $$A'Q$$ với $$BC$$. Định nghĩa $$B', B'', C', C''$$ một cách tương tự. Chứng minh rằng ba điểm $$A'', B'', C''$$ thẳng hàng.*

*Lời giải.* Trước hết, xin phát biểu và chứng minh bổ đề sau

**Bổ đề 1.** *Cho tam giác $$PBC$$ nội tiếp đường tròn $$(O)$$. $$A'$$ đối xứng với $$P$$ qua $$BC$$. $$A'B, A'C$$ lần lượt cắt $$(O)$$ tại các điểm thứ hai là $$N, L$$. Khi đó $$BL = BP, CN = CP$$.*

![Hình minh họa Bổ đề 1](/public/epsilon/so-21/figures/fig07-5.svg)

*Lời giải.* Ta có $$\widehat{BCA'} = \widehat{BCP}$$ nên $$BL = BP$$; $$\widehat{PBC} = \widehat{A'BC}$$ nên $$CN = CP$$. $$\square$$

*Quay trở lại bài toán.*

Gọi $$M, L, N$$ theo thứ tự là các giao điểm thứ hai của các đường tròn $$\odot(A; AP), \odot(B; BP), \odot(C; CP)$$ với $$(O)$$. Áp dụng **bổ đề 1** ta có ba điểm $$C', A, L$$ thẳng hàng và ba điểm $$C', B, M$$ thẳng hàng. Gọi $$X, Y, Z$$ lần lượt là các giao điểm khác $$Q$$ của $$A'Q, B'Q, C'Q$$ với $$(O)$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & B & C \\ M & L & N \end{pmatrix}$$ thì ba điểm $$A', B', C'$$ thẳng hàng (đường thẳng Steiner). (1)

Gọi $$I$$ là giao điểm của $$AX$$ và $$BY$$. Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & B & Q \\ Y & X & N \end{pmatrix}$$ thì ba điểm $$A', B', I$$ thẳng hàng hay $$AX, BY, A'B'$$ đồng quy. Chứng minh tương tự, $$AX, CZ, A'C'$$ đồng quy.

Từ đây, kết hợp với (1) ta thu được $$AX, BY, CZ, A'B'$$ đồng quy tại $$I$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & C & Q \\ Z & X & B \end{pmatrix}$$ thì ba điểm $$A'', C'', I$$ thẳng hàng. Chứng minh tương tự, ba điểm $$A'', B'', I$$ thẳng hàng. Vậy bốn điểm $$A'', B'', C'', I$$ thẳng hàng hay ta có điều phải chứng minh. $$\square$$

![Hình minh họa Ví dụ 3](/public/epsilon/so-21/figures/fig07-6.svg)

**Ví dụ 4.** *Cho tam giác $$ABC$$ nội tiếp $$(O)$$ với các đường cao $$BE, CF$$ giao nhau tại $$H$$. Gọi $$M, N$$ lần lượt là trung điểm của $$CA, AB$$. Chứng minh rằng $$EN, FM, OH$$ đồng quy.*

![Hình minh họa Ví dụ 4](/public/epsilon/so-21/figures/fig07-7.svg)

*Lời giải.* Gọi $$I, J$$ lần lượt là trung điểm của $$BH, CH$$; $$X$$ là tâm đường tròn Euler của tam giác $$ABC$$; $$K$$ là giao điểm của $$EN$$ và $$FM$$. Khi đó, ta có $$X$$ là trung điểm của $$OH$$ và 6 điểm $$E, F, M, N, I, J$$ cùng nằm trên đường tròn Euler của tam giác $$ABC$$. Ngoài ra, dễ thấy $$MI, NJ$$ là hai đường kính của đường tròn $$\odot(X)$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} E & M & J \\ F & N & I \end{pmatrix}$$ thì $$K, X, H$$ thẳng hàng hay $$K \in OH$$. $$\square$$

**Ví dụ 5 (Iran MO - 3rd Round - 2005).** *Giả sử $$H$$ và $$O$$ là trực tâm và tâm đường tròn ngoại tiếp tam giác $$ABC$$. $$\omega$$ là đường tròn ngoại tiếp tam giác $$ABC$$. $$AO$$ cắt $$\omega$$ tại điểm thứ hai là $$A_1$$. $$A_1H$$ cắt lại $$\omega$$ tại $$A'$$ và $$A''$$ là giao điểm thứ hai của $$\omega$$ với $$AH$$. Định nghĩa các điểm $$B', B'', C', C''$$ một cách tương tự. Chứng minh rằng $$A'A'', B'B'', C'C''$$ đồng quy tại một điểm trên đường thẳng Euler của tam giác $$ABC$$.*

![Hình minh họa Ví dụ 5](/public/epsilon/so-21/figures/fig07-8.svg)

*Lời giải.* Gọi $$I, J$$ lần lượt là giao điểm của các cặp đường thẳng $$A'A''$$ và $$C'C''$$, $$AC'$$ và $$A'C$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & A' & C'' \\ C & C' & A'' \end{pmatrix}$$ thì ba điểm $$H, I, J$$ thẳng hàng. (1)

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} A & A' & C_1 \\ C & C' & A_1 \end{pmatrix}$$ thì ba điểm $$H, O, J$$ thẳng hàng. (2)

Từ (1) và (2) suy ra $$A'A'', C'C''$$ và $$OH$$ đồng quy. Hoàn toàn tương tự, ta có $$A'A'', B'B''$$ và $$OH$$ đồng quy. Vì vậy $$A'A'', B'B'', C'C''$$ và $$OH$$ đồng quy. $$\square$$

**Nhận xét 2.** Chúng ta đã chứng minh $$A'A'', B'B'', C'C''$$ đồng quy tại một điểm nằm trên $$OH$$ bằng phương pháp tính duy nhất giao điểm của các đường thẳng cắt nhau. Đây là một trong những phương pháp chứng minh các đường thẳng đồng quy tại một điểm nằm trên một đối tượng đặc biệt nào đó.

Tiếp theo, chúng ta sẽ sử dụng các trường hợp suy biến của định lý Pascal cho việc chứng minh tiếp xúc hoặc song song.

**Ví dụ 6.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, trực tâm $$H$$. $$M$$ là trung điểm $$BC$$. Tia $$MH$$ cắt $$(O)$$ tại $$E$$. Đường thẳng qua $$A$$ song song với $$BC$$ cắt $$(O)$$ tại $$D$$. $$DE$$ giao $$OH$$ tại $$T$$. Chứng minh rằng $$TA$$ tiếp xúc với $$(O)$$.*

![Hình minh họa Ví dụ 6](/public/epsilon/so-21/figures/fig07-9.svg)

*Lời giải.* Gọi $$K, L$$ lần lượt là giao điểm thứ hai của $$AO, AH$$ với $$(O)$$. Ta có $$AL \equiv AH \perp BC \parallel AD$$ nên $$AL \perp AD$$ hay $$DL$$ là đường kính của đường tròn $$(O)$$.

Ta có $$KC \perp AC \perp BH$$ nên $$KC \parallel BH$$. Tương tự, $$CH \parallel KB$$. Suy ra tứ giác $$BHCK$$ là hình bình hành. Mà $$M$$ là trung điểm của $$BC$$ nên ba điểm $$H, K, M$$ thẳng hàng.

Áp dụng định lý Pascal cho bộ điểm $$\begin{pmatrix} A & D & K \\ E & A & L \end{pmatrix}$$ thì ta thu được tiếp tuyến tại $$A$$ của $$(O)$$, $$DE$$ và $$OH$$ đồng quy. Mà $$T = DE \cap OH$$ vì vậy $$TA$$ tiếp xúc với $$(O)$$. $$\square$$

**Ví dụ 7 (USA TSTST 2011).** *Cho tam giác nhọn $$ABC$$ với $$(O)$$ là đường tròn ngoại tiếp và $$H$$ là trực tâm. Gọi $$M$$ và $$N$$ lần lượt là trung điểm của $$AB$$ và $$AC$$. Các tia $$MH, NH$$ lần lượt cắt $$(O)$$ tại $$P$$ và $$Q$$. Hai đường thẳng $$MN$$ và $$PQ$$ cắt nhau tại $$R$$. Chứng minh rằng $$OA \perp RA$$.*

![Hình minh họa Ví dụ 7](/public/epsilon/so-21/figures/fig07-10.svg)

*Lời giải.* Gọi $$CO \cap (O) = E\ (E \neq C)$$. Khi đó, chứng minh tương tự như ví dụ 6, ta thu được tứ giác $$AEBH$$ là hình bình hành nên $$M$$ là trung điểm của $$EH$$.

Gọi $$D$$ là giao điểm của $$AE$$ và $$BQ$$ thì $$\widehat{DAN} = \widehat{DQN} = 90^\circ$$ nên tứ giác $$ADQN$$ nội tiếp. Suy ra $$\widehat{AND} = \widehat{AQD} = \widehat{ACB}$$, do đó $$DN \parallel BC$$. Điều này có nghĩa là $$D \in MN$$.

Áp dụng định lý Pascal cho bộ điểm $$\begin{pmatrix} A & B & P \\ Q & E & A \end{pmatrix}$$ với chú ý rằng $$AE \cap BQ = D, BA \cap PE = M, R \in PQ$$ và ba điểm $$D, M, R$$ thẳng hàng, suy ra $$RA$$ tiếp xúc với $$(O)$$. Nên $$OA \perp RA$$. $$\square$$

**Ví dụ 8 (Nguyễn Hữu Tâm).** *Cho tam giác $$ABC$$ nhọn, nội tiếp đường tròn $$\Gamma$$. Trên hai cạnh $$CA, AB$$ lần lượt lấy điểm $$E, F$$ sao cho $$AE = AF$$. Giả sử đường trung trực của $$BF$$ lần lượt cắt cung nhỏ $$AB$$, cung lớn $$AB$$ của đường tròn $$\Gamma$$ tại $$X, Y$$; đường trung trực của $$CE$$ lần lượt cắt cung nhỏ $$AC$$, cung lớn $$AC$$ của đường tròn $$\Gamma$$ tại $$Z, T$$. Gọi $$P$$ là giao điểm của $$BY$$ và $$CX$$, $$Q$$ là giao điểm của $$BZ$$ và $$CT$$. Chứng minh rằng $$PQ \parallel EF$$.*

*Lời giải.* Gọi $$M, N$$ lần lượt là giao điểm thứ hai của $$XF, ZE$$ với đường tròn $$\Gamma$$. Ta có $$\widehat{AMF} = \widehat{AMX} = \widehat{ABX} = \widehat{XBF} = \widehat{XFB} = \widehat{AFM}$$. Suy ra tam giác $$AFM$$ cân tại $$A$$, nên $$AF = AM$$. Tương tự, $$AN = AE$$. Mặt khác, ta có $$AE = AF$$. Do đó $$AM = AF = AE = AN$$ hay bốn điểm $$E, F, M, N$$ cùng nằm trên một đường tròn. Suy ra $$\angle NEF = \angle NMF = \angle NMX = \angle NZX$$. Vì vậy $$EF \parallel XZ$$.

Chứng minh tương tự như trên, ta có $$YT \parallel EF$$. Như vậy, ta thu được $$XZ \parallel EF \parallel YT$$.

![Hình minh họa Ví dụ 8](/public/epsilon/so-21/figures/fig07-11.svg)

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} B & X & T \\ C & Y & Z \end{pmatrix}$$ với chú ý $$BY \cap CX = P, BZ \cap CT = Q$$ và $$XZ \parallel YT$$ thì ta thu được $$PQ \parallel XZ \parallel YT \parallel EF$$. $$\square$$

Cuối cùng, xin giới thiệu đến độc giả một số bài toán sử dụng định lý Pascal để tiện cho việc khai thác các dữ kiện của bài toán.

**Ví dụ 9.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, một điểm $$P$$ bất kì nằm trong mặt phẳng và không thuộc các cạnh của tam giác. Một đường thẳng $$d$$ đi qua $$P$$ lần lượt cắt các đường tròn $$\odot(PBC), \odot(PCA), \odot(PAB)$$ tại các điểm thứ hai là $$D, E, F$$. $$AP, BP, CP$$ lần lượt cắt $$(O)$$ tại các điểm thứ hai là $$X, Y, Z$$. Chứng minh rằng $$XD, YE, ZF$$ đồng quy tại một điểm nằm trên $$(O)$$.*

*Lời giải.* Gọi $$A_1, B_1, C_1$$ theo thứ tự là giao điểm của $$BC, CA, AB$$ với đường thẳng $$d$$. Trước tiên, ta sẽ chứng minh $$XA_1, YB_1, ZC_1$$ đồng quy tại một điểm nằm trên $$(O)$$.

Gọi $$Q$$ là giao điểm thứ hai của $$ZC_1$$ và $$(O)$$, $$B_1'$$ là giao điểm của $$YQ$$ và $$CA$$. Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} Z & A & Y \\ B & Q & C \end{pmatrix}$$ ta suy ra ba điểm $$C_1, P, B_1'$$ thẳng hàng hay $$B_1'$$ là giao điểm của $$CA$$ và đường thẳng $$d$$. Do đó $$B_1 \equiv B_1'$$ hay $$ZC_1, YB_1$$ cắt nhau tại một điểm nằm trên đường tròn $$(O)$$. Chứng minh tương tự, ta thu được $$XA_1, YB_1, ZC_1$$ đồng quy tại $$Q$$ nằm trên đường tròn $$(O)$$.

Đến đây, $$\overline{A_1P} \cdot \overline{A_1D} = \overline{A_1B} \cdot \overline{A_1C} = \overline{A_1X} \cdot \overline{A_1Q}$$. Do đó bốn điểm $$X, Q, P, D$$ đồng viên.

Chứng minh tương tự, ta có hai bộ bốn điểm $$Y, Q, P, E$$; $$Z, Q, P, F$$ đồng viên.

![Hình minh họa Ví dụ 9](/public/epsilon/so-21/figures/fig07-12.svg)

Gọi $$R$$ là giao điểm thứ hai của $$QP$$ và $$(O)$$, $$S$$ là điểm trên $$(O)$$ sao cho $$RS \parallel d$$. Ta có biến đổi góc có hướng $$(DP, DX) \equiv (QP, QX) \equiv (QR, QX) \equiv (SR, SX)\pmod{\pi}$$. Chú ý $$RS \parallel d \equiv PD$$. Ta thu được ba điểm $$X, D, S$$ thẳng hàng.

Chứng minh tương tự, ta có hai bộ ba điểm $$Y, E, S$$; $$Z, F, S$$ thẳng hàng.

Vậy $$XD, YE, ZF$$ đồng quy tại điểm $$S$$ nằm trên đường tròn $$(O)$$. $$\square$$

**Ví dụ 10.** *Cho tam giác $$ABC$$ không cân, $$D, E, F$$ lần lượt là chân đường cao kẻ từ $$A, B, C$$. $$P$$ là điểm bất kì nằm trên đường thẳng Euler của tam giác $$ABC$$. $$DP, EP, FP$$ lần lượt cắt đường tròn Euler của tam giác $$ABC$$ tại các điểm thứ hai là $$X, Y, Z$$. Chứng minh rằng $$AX, BY, CZ$$ đồng quy.*

*Lời giải.* Gọi $$H$$ là trực tâm của tam giác $$ABC$$; $$M_a, M_b, M_c, T, S$$ lần lượt là trung điểm của $$BC, CA, AB, AH, BH$$; $$Q$$ là tâm đường tròn Euler của tam giác $$ABC$$.

Dễ thấy ba điểm $$H, P, Q$$ thẳng hàng; các điểm $$D, E, F, M_a, M_b, M_c, T, S$$ cùng nằm trên đường tròn $$Q$$; ba điểm $$Q, T, M_a$$ thẳng hàng; ba điểm $$S, Q, M_b$$ thẳng hàng.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} M_a & D & S \\ M_b & E & T \end{pmatrix}$$ ta suy ra giao điểm của $$M_aE$$ và $$M_bD$$ nằm trên $$HQ$$.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} M_a & Y & D \\ M_b & X & E \end{pmatrix}$$ với chú ý giao điểm của $$M_aE$$ và $$M_bD$$ nằm trên $$HQ$$ suy ra giao điểm của $$M_aX$$ và $$M_bY$$ thuộc $$HQ$$ hay nói cách khác $$M_aX, M_bY, HQ$$ đồng quy.

Chứng minh tương tự, ta thu được $$M_aX, M_bY, M_cZ, HQ$$ đồng quy.

![Hình minh họa Ví dụ 10](/public/epsilon/so-21/figures/fig07-13.svg)

Áp dụng định lý Ceva dạng sin vào tam giác $$AM_bM_c$$, ta có

$$
\frac{\sin\widehat{XAM_c}}{\sin\widehat{XAM_b}} \cdot \frac{\sin\widehat{XM_cM_b}}{\sin\widehat{XM_cA}} \cdot \frac{\sin\widehat{XM_bA}}{\sin\widehat{XM_bM_c}} = 1
$$

Suy ra

$$
\frac{\sin\widehat{XAB}}{\sin\widehat{XAC}} = \frac{\sin\widehat{XM_cA}}{\sin\widehat{XM_cM_b}} \cdot \frac{\sin\widehat{XM_bM_c}}{\sin\widehat{XM_bA}} = \frac{\sin\widehat{XDF}}{\sin\widehat{XM_aM_b}} \cdot \frac{\sin\widehat{XM_aM_c}}{\sin\widehat{XDE}}
$$

Xây dựng các đẳng thức tương tự và nhân lại, ta có

$$
\prod \frac{\sin\widehat{XAB}}{\sin\widehat{XAC}} = \prod \frac{\sin\widehat{XDF}}{\sin\widehat{XDE}} \cdot \prod \frac{\sin\widehat{XM_aM_c}}{\sin\widehat{XM_aM_b}} = 1
$$

vì $$DX, EY, FZ$$ đồng quy và $$M_aX, M_bY, M_cZ$$ đồng quy. Từ đó, áp dụng định lý Ceva dạng sin vào tam giác $$ABC$$ ta suy ra $$AX, BY, CZ$$ đồng quy. $$\square$$

**Ví dụ 11 (Nguyễn Minh Hà).** *Cho tam giác $$ABC$$ không cân tại $$A$$. Gọi $$(I)$$ là đường tròn nội tiếp của tam giác. $$(I)$$ tiếp xúc với $$CA, AB$$ lần lượt tại $$E, F$$. Các điểm $$M, N$$ thuộc $$(I)$$ sao cho $$EM \parallel FN \parallel BC$$. Gọi $$P, Q$$ theo thứ tự là giao điểm thứ hai của $$BM, CN$$ với đường tròn $$(I)$$. Chứng minh rằng $$BC, EP, FQ$$ đồng quy.*

*Lời giải.* Gọi $$S$$ là giao điểm của $$EF$$ và $$BC$$. Ta sẽ chứng minh ba điểm $$S, P, N$$ thẳng hàng; ba điểm $$S, Q, M$$ thẳng hàng, thật vậy. Ta có biến đổi góc có hướng

$$
(SF, SB) \equiv (EF, EM) \equiv (PF, PM) \equiv (PF, PB) \pmod{\pi}
$$

Suy ra bốn điểm $$S, F, P, B$$ cùng nằm trên một đường tròn. Từ đây, chú ý $$(I)$$ tiếp xúc với $$AB$$ tại $$F$$ nên ta có $$(SP, SB) \equiv (FP, FB) \equiv (NP, NF) \pmod{\pi}$$. Kết hợp với $$FN \parallel SB \equiv BC$$. Do đó ba điểm $$S, P, N$$ thẳng hàng. Chứng minh tương tự, ta có ba điểm $$S, Q, M$$ thẳng hàng.

Gọi $$X, Y, Z$$ lần lượt là giao điểm của các cặp đường thẳng $$PF$$ và $$QE$$, $$AB$$ và $$QN$$, $$AC$$ và $$PM$$.

![Hình minh họa Ví dụ 11](/public/epsilon/so-21/figures/fig07-14.svg)

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} E & P & Q \\ M & E & F \end{pmatrix}$$ ta thu được ba điểm $$Z, S, X$$ thẳng hàng.

Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} F & Q & P \\ N & F & E \end{pmatrix}$$ ta thu được ba điểm $$Y, X, S$$ thẳng hàng.

Do đó bốn điểm $$X, Y, Z, S$$ thẳng hàng. Áp dụng định lý Desargues vào hai tam giác $$BPF$$ và $$CEQ$$ có $$X = PF \cap EQ, Y = BF \cap CQ, Z = BP \cap CE$$ và ba điểm $$X, Y, Z$$ thẳng hàng suy ra $$BC, EP, FQ$$ đồng quy. $$\square$$

**Ví dụ 12 (Nguyễn Duy Phước).** *Cho tam giác $$ABC$$ nhọn ($$AB < AC$$) có các đường cao $$AD, BE, CF$$ đồng quy tại $$H$$. Gọi $$S$$ là giao điểm của $$AH$$ và $$EF$$, $$T$$ là giao điểm thứ hai của đường tròn đường kính $$AH$$ và đường tròn ngoại tiếp tam giác $$ABC$$. Giả sử $$TE, TF$$ lần lượt cắt $$BC$$ tại $$X, Y$$. Đường thẳng qua $$H$$ vuông góc với $$AH$$ cắt $$XS$$ tại $$P$$. Chứng minh rằng đường tròn đường kính $$XY$$ tiếp xúc với đường tròn $$(P; PH)$$.*

*Lời giải.* Dễ thấy các điểm $$A, E, F, H, T$$ cùng nằm trên đường tròn đường kính $$AH$$.

Ta có biến đổi góc (chú ý tứ giác $$ACDF$$ nội tiếp)

$$
\widehat{XTF} = 180^\circ - \widehat{ETF} = 180^\circ - \widehat{EAF} = 180^\circ - \widehat{FDX}.
$$

Suy ra tứ giác $$XTFD$$ nội tiếp.

Gọi $$K$$ là giao điểm thứ hai của $$AX$$ và đường tròn $$(AH)$$. Ta có

$$
\widehat{XKH} = 180^\circ - \widehat{AKH} = 90^\circ = \widehat{HDX}
$$

nên bốn điểm $$H, K, X, D$$ cùng nằm trên một đường tròn.

Áp dụng tính chất trục đẳng phương vào ba đường tròn $$\odot(AH), \odot(XDHK), \odot(XDFT)$$ và chú ý $$TF$$ cắt $$XD$$ tại $$Y$$ ta suy ra ba điểm $$H, K, Y$$ thẳng hàng.

Từ đó, $$\widehat{XKY} = \widehat{XKH} = 90^\circ$$ hay $$K$$ nằm trên đường tròn đường kính $$XY$$.

Hoàn toàn tương tự, nếu gọi $$L$$ là giao điểm thứ hai của $$AY$$ và đường tròn $$\odot(AH)$$ thì ba điểm $$X, H, L$$ thẳng hàng và $$L \in \odot(XY)$$.

Gọi $$S'$$ là giao điểm của $$AH$$ và $$KL$$. Khi đó, áp dụng hàng tứ giác toàn phần thì ta thu được $$(AH, SD) = -1 = (AH, S'D)$$. Suy ra $$S \equiv S'$$ hay $$AH, EF, KL$$ đồng quy tại $$S$$.

![Hình minh họa Ví dụ 12](/public/epsilon/so-21/figures/fig07-15.svg)

Gọi $$P'$$ là giao điểm của hai tiếp tuyến tại $$K, H$$ của đường tròn $$\odot(AH)$$. Áp dụng định lý Pascal cho 6 điểm $$\begin{pmatrix} K & H & L \\ H & K & A \end{pmatrix}$$ ta thu được ba điểm $$X, P', S$$ thẳng hàng. Chú ý $$PH$$ là tiếp tuyến của $$\odot(AH)$$ và $$P \in XS$$. Vì vậy $$P \equiv P'$$ hay $$PK$$ là tiếp tuyến tại $$K$$ của đường tròn $$\odot(AH)$$. Nên $$PK = PH$$ hay $$K \in \odot(P; PH)$$.

Gọi $$I$$ là trung điểm của $$XY$$. Từ chứng minh trên, ta thu được $$H$$ là trực tâm của tam giác $$AXY$$. Khi đó, ta có kết quả quen thuộc là $$IK$$ là tiếp tuyến tại $$K$$ của đường tròn $$\odot(AH)$$. Do đó ba điểm $$I, P, K$$ cùng nằm trên tiếp tuyến kẻ từ $$K$$ của đường tròn $$\odot(AH)$$.

Vậy đường tròn đường kính $$XY$$ tiếp xúc với đường tròn $$\odot(P; PH)$$ tại $$K$$. $$\square$$

Để kết thúc bài viết, xin đề nghị đến các bạn độc giả một số bài tập để luyện tập.

## 5. Bài tập tự luyện

**Bài tập 1 (APMO 2021).** Cho tứ giác lồi $$ABCD$$ nội tiếp và $$\Gamma$$ là đường tròn ngoại tiếp của nó. Gọi $$E$$ là giao điểm của hai đường chéo $$AC$$ và $$BD$$, gọi $$L$$ là tâm của đường tròn tiếp xúc với các cạnh $$AB, BC$$ và $$CD$$, gọi $$M$$ là trung điểm cung $$BC$$ của $$\Gamma$$ không chứa $$A$$ và $$D$$. Chứng minh rằng tâm đường tròn bàng tiếp góc $$E$$ của tam giác $$BCE$$ thì nằm trên đường thẳng $$LM$$.

**Bài tập 2 (Iran MO - 3rd Round - 2004).** Cho tam giác $$ABC$$ có $$O$$ là tâm đường tròn ngoại tiếp. Một đường thẳng qua $$O$$ lần lượt cắt các đường thẳng $$AB$$ và $$AC$$ tại $$M$$ và $$N$$. Gọi $$R$$ và $$S$$ theo thứ tự là trung điểm của $$BN$$ và $$CM$$. Chứng minh rằng $$\widehat{ROS} = \widehat{BAC}$$.

**Bài tập 3 (Australia 2001).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, đường cao kẻ từ các đỉnh $$A, B, C$$ lần lượt cắt lại $$(O)$$ tại $$A', B', C'$$ và $$D$$ là điểm nằm trên $$(O)$$. Giả sử $$A'', B'', C''$$ lần lượt là giao điểm của các cặp đường thẳng $$DA'$$ và $$BC$$, $$DB'$$ và $$CA$$, $$DC'$$ và $$AB$$. Chứng minh rằng $$A'', B'', C'', H$$ thẳng hàng (với $$H$$ là trực tâm của tam giác $$ABC$$).

**Bài tập 4 (Iran TST 2004).** Giả sử $$M$$ và $$M'$$ là hai điểm liên hợp đẳng giác trong tam giác $$ABC$$. Gọi $$P, Q, R$$ lần lượt là chân đường vuông góc kẻ từ $$M$$ đến $$BC, CA, AB$$; $$P', Q', R'$$ lần lượt là chân đường vuông góc kẻ từ $$M'$$ đến $$BC, CA, AB$$. Giả sử $$E, F, G$$ theo thứ tự là giao điểm của các cặp đường thẳng $$QR$$ và $$Q'R'$$, $$RP$$ và $$R'P'$$, $$PQ$$ và $$P'Q'$$. Chứng minh rằng các đường thẳng $$AE, BF, CG$$ đôi một song song với nhau.

**Bài tập 5 (China TST 2003).** Cho tam giác $$ABC$$ nội tiếp đường tròn tâm $$O$$. Tiếp tuyến $$PD$$ kẻ từ $$A$$, với $$D$$ thuộc tia $$BC$$, $$P$$ thuộc tia $$DA$$. Đường thẳng $$PU$$ ($$U \in BD$$) cắt đường tròn $$(O)$$ tại $$Q, T$$ và cắt $$AB, AC$$ lần lượt tại $$R$$ và $$S$$. Chứng minh rằng nếu $$QR = ST$$ thì $$PQ = UT$$.

**Bài tập 6 (Korea MO 2012).** Giả sử $$\omega$$ là đường tròn nội tiếp của tam giác $$ABC$$. Các cạnh $$BC, CA$$ lần lượt tiếp xúc với $$\omega$$ tại $$D, E$$. Một đường thẳng đi qua $$B$$ và song song với $$DE$$ cắt $$\omega$$ tại $$F$$ và $$G$$ ($$F$$ nằm giữa $$B$$ và $$G$$). Đường thẳng $$CG$$ cắt $$\omega$$ tại $$H$$ khác $$G$$. Một đường thẳng đi qua $$G$$ và song song với $$EH$$ cắt $$AC$$ tại $$I$$. $$IF$$ cắt $$\omega$$ tại $$J$$ khác $$F$$. $$CJ$$ cắt $$EG$$ tại $$K$$. Giả sử $$l$$ là đường thẳng đi qua $$K$$ và song song với $$JD$$. Chứng minh rằng $$l, IF, ED$$ có một điểm chung.

**Bài tập 7 (IMO Shortlist 1991).** Cho điểm $$P$$ thay đổi trong tam giác $$ABC$$. Gọi $$P', P''$$ là hình chiếu vuông góc của $$P$$ trên $$AC, BC$$; $$Q', Q''$$ là hình chiếu vuông góc của $$C$$ trên $$AP, BP$$ và gọi $$X = P'Q' \cap P''Q''$$. Chứng minh rằng $$X$$ di chuyển trên một đường thẳng cố định.

**Bài tập 8 (China National Olympiad 2015).** Cho $$A, B, D, E, F, C$$ là sáu điểm trên một đường tròn theo thứ tự đó sao cho $$AB = AC$$. Giả sử $$P = AD \cap BE, R = AF \cap CE, Q = BF \cap CD, S = AD \cap BF, T = AF \cap CD$$. $$K$$ là điểm nằm trên $$ST$$ sao cho $$\widehat{QKS} = \widehat{ECA}$$. Chứng minh rằng $$\frac{SK}{KT} = \frac{PQ}{QR}$$.

**Bài tập 9 (Nguyễn Văn Linh).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là điểm bất kì nằm trong tam giác $$ABC$$. $$H_1, H_2$$ lần lượt là trực tâm của các tam giác $$APB, APC$$. $$H_1H_2$$ cắt $$BC$$ tại $$S$$. $$AP$$ cắt $$BC$$ tại $$D$$. Đường tròn đường kính $$AP$$ cắt $$(O)$$ tại $$T$$. Chứng minh rằng $$A, T, S, D$$ đồng viên.

**Bài tập 10 (Nguyễn Duy Phước).** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, có $$I$$ là tâm đường tròn nội tiếp. $$OI$$ lần lượt cắt $$BC, CA, AB$$ tại $$X, Y, Z$$. Các đường thẳng theo thứ tự qua $$X, Y, Z$$ lần lượt vuông góc với $$IA, IB, IC$$ cắt nhau tạo thành tam giác $$PQR$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$PQR$$ tiếp xúc với $$(O)$$.

## Tài liệu tham khảo

[1] Van Yzeren, Jan (1993), *A simple proof of Pascal's haxagon theorem*, The American Mathematical Monthly. 100. Mathematical Association of America. tr. 930 - 931.

[2] Nguyễn Văn Linh, *Một số chủ đề hình học phẳng dành cho học sinh chuyên Toán*, nhà xuất bản Đại học Quốc gia Hà Nội.

[3] Trần Nam Dũng (Chủ biên), *Các phương pháp giải Toán qua các kì thi Olympic 2020*.
