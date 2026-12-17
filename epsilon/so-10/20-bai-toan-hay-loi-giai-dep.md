---
layout: epsilon_article
issue_slug: "so-10"
slug: "20-bai-toan-hay-loi-giai-dep"
section: "Chuyên mục"
title: "Bài toán hay - lời giải đẹp"
author: "Trần Nam Dũng"
pages: "205–208"
year: 2016
lang: vi
permalink: /epsilon/so-10/bai-toan-hay-loi-giai-dep/
---

**Tác giả:** Trần Nam Dũng (Đại học Khoa học Tự nhiên - ĐHQG TP.HCM)

## Giới thiệu

Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.

Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập *"Bài toán hay – Lời giải đẹp – Đam mê toán học"*.

Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.

Số này chúng tôi giới thiệu buổi trò chuyện của TS Trần Nam Dũng tại Trại hè Phương Nam năm 2016 nhân một bài toán khá dễ của kỳ thi này, bài số 1.

---

**Bài toán 1 (Olympic Trại hè Phương Nam 2016).** Giải phương trình:

$$\frac{13(1 - 2x^2)}{\sqrt{1 - x^2}} + \frac{9(1 + 2x^2)}{\sqrt{1 + x^2}} = 0. \qquad (1)$$

Bài toán này rất đơn giản, vì nhìn kỹ, nó chỉ là một phương trình bậc ba của $$x^2$$, và phương trình đó lại có nghiệm đặc biệt. Nhiều bạn học sinh đã giải được bài này, và đây là lời giải mà đại đa số học sinh đã tìm ra:

Điều kiện $$\lvert x \rvert < 1$$. Ta thực hiện biến đổi tương đương:

$$\begin{aligned}
\frac{13(2x^2 - 1)}{\sqrt{1 - x^2}} &= \frac{9(1 + 2x^2)}{\sqrt{1 + x^2}} \iff \begin{cases} 2x^2 - 1 \geqslant 0 \\ 169(2x^2 - 1)^2 (1 + x^2) = 81(1 + 2x^2)^2 (1 - x^2) \end{cases} \\
&\iff \begin{cases} 2x^2 - 1 \geqslant 0 \\ 1000x^6 - 750x^2 + 88 = 0 \end{cases} \iff \begin{cases} 2x^2 - 1 \geqslant 0 \\ 2(5x^2 - 4)(100x^4 + 80x^2 - 11) = 0 \end{cases}
\end{aligned}$$

Ta thấy trong điều kiện $$2x^2 - 1 \geqslant 0$$ thì $$100x^4 + 80x^2 - 11 > 0$$ nên từ đây suy ra phải có $$5x^2 - 4 = 0$$, tức là $$x = \pm \frac{2}{\sqrt{5}}$$.[^1]

[^1]: Khi được giới thiệu bài này, bạn Võ Quốc Bá Cẩn cũng có đề xuất thêm lời giải sau đây:  
    Ta biến đổi phương trình về dạng:  
    $$\frac{13(2x^2 - 1)}{2x^2 + 1} = 9 \sqrt{\frac{1 - x^2}{1 + x^2}} \iff 13\left(1 - \frac{2}{1 + 2x^2}\right) = 9 \sqrt{\frac{2}{1 + x^2} - 1}.$$  
    Đến đây, chỉ cần để ý rằng vế trái là hàm liên tục và tăng theo ẩn $$x^2$$, còn vế phải là hàm liên tục và giảm theo $$x^2$$; ta chứng minh được $$x^2$$ phải bằng $$\frac{4}{5}$$.

Câu chuyện có lẽ đã dừng lại vì cũng không có gì để bình luận. Một phương trình vô tỷ bình thường được giải bằng một phương pháp bình thường không có gì đặc biệt. Thế nhưng tôi (Trần Nam Dũng) đặt câu hỏi:

*"Bài toán được giải xong rồi. Nhưng bây giờ mới là câu hỏi khó: Bài toán này liên quan đến một bài toán quen thuộc nào?"*

Do các em học sinh không đoán được (quá khó để đoán), tôi đã gợi ý: Đó là bài toán bất đẳng thức trong đề thi Olympic 30/4 năm 1996, khối lớp 10.

**Bài toán 2 (Olympic 30/4, 1996, khối lớp 10).** Cho $$0 \leqslant x \leqslant 1$$. Chứng minh rằng:

$$x \left(13\sqrt{1 - x^2} + 9\sqrt{1 + x^2}\right) \leqslant 16. \qquad (2)$$

Tôi đặt câu hỏi: *"Biết là liên quan rồi đó, nhưng liên quan thế nào?"*

Sau vài giây, một bạn học sinh trả lời: *"Dạ thưa thầy, nếu gọi vế trái của bất đẳng thức là $$f(x)$$ thì phương trình $$f'(x) = 0$$ chính là phương trình ở bài toán của chúng ta ạ"*.

Đúng là như vậy. Để chứng minh $$(2)$$, ta chỉ cần chứng minh giá trị lớn nhất của hàm số ở vế trái bằng $$16$$. Nếu biết đạo hàm, điều này sẽ quy về việc giải phương trình $$f'(x) = 0$$ rồi xét dấu $$f'(x)$$ để tìm cực đại. Sơ đồ giải quen thuộc này nêu lên ý nghĩa quan trọng của đạo hàm và cũng giải thích các phương trình xuất hiện từ đâu và vì sao ta phải học giải phương trình.

Tôi lại đặt tiếp câu hỏi: *"Giải bằng đạo hàm thì đơn giản rồi, nhưng đây là bài toán cho khối lớp 10. Vậy làm sao các bạn ấy giải được? Tại sao BTC lại chọn bài toán này? Tôi xin bật mí cho các bạn là bài toán được chọn do lời giải chỉ có 1 dòng, và không cần dùng đến đạo hàm. Các bạn đã biết điểm rơi tại $$x = \frac{2}{\sqrt{5}}$$, các bạn có thể phục dựng lại lời giải 1 dòng của đáp án không?"*

Sau vài phút, có một bạn học sinh đã lên trình bày lời giải sau: Theo bất đẳng thức AM-GM,

$$13x\sqrt{1 - x^2} = \frac{13}{2}\left(x \cdot 2\sqrt{1 - x^2}\right) \leqslant \frac{13}{4}\left[x^2 + 4(1 - x^2)\right],$$

$$9x\sqrt{1 + x^2} = \frac{3}{2}\left(3x \cdot 2\sqrt{1 + x^2}\right) \leqslant \frac{3}{4}\left[9x^2 + 4(1 + x^2)\right].$$

Cộng các bất đẳng thức trên lại, ta có điều phải chứng minh. Dấu bằng xảy ra khi và chỉ khi $$x > 0, x^2 = 4(1 - x^2)$$ và $$9x^2 = 4(1 + x^2)$$ tức là khi $$x = \frac{2}{\sqrt{5}}$$.

Tôi nói rằng đó chính là lời giải của đáp án, chỉ khác là đáp án viết gộp lại nên chứng minh chính chỉ có một dòng!

Có lẽ vì lời giải ngắn gọn đó mà bài toán đã được chọn, lại được xếp vào vị trí bài toán... dễ. Sự thật diễn ra cho thấy đó là một nhận định sai lầm: chỉ có duy nhất một thí sinh của kỳ thi giải được bài này, đó là em Vũ Đức Phú. Em đã giải bằng bất đẳng thức Cauchy-Schwarz.

Lời giải đó như sau: Ta có

$$\left(13\sqrt{1 - x^2} + 9\sqrt{1 + x^2}\right)^2 \leqslant (13 + 27)\left[13(1 - x^2) + 3(1 + x^2)\right] = 80(8 - 5x^2).$$

Từ đó suy ra:

$$x^2 \left(13\sqrt{1 - x^2} + 9\sqrt{1 + x^2}\right)^2 \leqslant 80x^2 (8 - 5x^2) \leqslant 4(5x^2 + 8 - 5x^2)^2 = 256.$$

Lấy căn bậc hai hai vế, ta dễ có điều phải chứng minh.

Trong khi đó 3 học trò cưng của tôi là Lê Quang Nẫm, Nguyễn Lê Lực, Lưu Minh Đức đã bó tay. Nẫm còn nói *"Em đã thử dùng đạo hàm mà cũng không được"*. Chắc cậu ấy tính sai, chứ nếu tính đúng sẽ dẫn đến phương trình $$(1)$$ và đã giải được rồi.

Quay trở lại với hai lời giải trên, một bạn học sinh lại thắc mắc: Có được các lời giải này là do ta biết điểm rơi $$x = \frac{2}{\sqrt{5}}$$ và tìm cách cân bằng hệ số thích hợp khi áp dụng AM-GM. Nhưng giá trị này đâu dễ đoán ra. Vậy phải làm thế nào?

Tôi nói: Đây chính là câu hỏi mà tôi muốn nghe. Lời giải 1 dòng ở đáp án tuy đẹp và đáng ngưỡng mộ, có thể vỗ tay nhưng ta chưa học nhiều được ở đó, vì các hằng số khi áp dụng AM-GM vẫn là bí ẩn. Làm sao để tìm ra các hằng số này với điều kiện chưa biết điểm rơi. Đây là câu trả lời: ta dùng phương pháp hệ số bất định. Với hai số dương $$\alpha, \beta$$ bất kỳ, ta có:

$$13x\sqrt{1 - x^2} = \frac{13}{\alpha}\left(\alpha x \cdot \sqrt{1 - x^2}\right) \leqslant \frac{13}{2\alpha}(\alpha^2 x^2 + 1 - x^2),$$

$$9x\sqrt{1 + x^2} = \frac{9}{\beta}\left(\beta x \cdot \sqrt{1 + x^2}\right) \leqslant \frac{9}{2\beta}(\beta^2 x^2 + 1 + x^2).$$

Cộng các bất đẳng thức vế theo vế, ta được:

$$13x\sqrt{1 - x^2} + 9x\sqrt{1 + x^2} \leqslant \frac{13}{2\alpha}(\alpha^2 x^2 + 1 - x^2) + \frac{9}{2\beta}(\beta^2 x^2 + 1 + x^2). \qquad (3)$$

Dấu bằng xảy ra khi và chỉ khi $$\alpha^2 x^2 = 1 - x^2, \beta^2 x^2 = 1 + x^2$$.

Để tìm giá trị lớn nhất của vế trái, ta cần chọn $$\alpha, \beta$$ sao cho:

i) Vế phải của $$(3)$$ không phụ thuộc vào $$x$$;

ii) Tồn tại $$x$$ sao cho $$\alpha^2 x^2 = 1 - x^2, \beta^2 x^2 = 1 + x^2$$.

Từ đây ta dễ dàng tìm được điều kiện đối với $$\alpha, \beta$$ là hệ phương trình:

$$\begin{cases}
\dfrac{13}{2\alpha}(\alpha^2 - 1) + \dfrac{9}{2\beta}(\beta^2 + 1) = 0 \\
\alpha^2 + 1 = \beta^2 - 1
\end{cases}$$

Giải hệ này ra, ta được (cũng là một phương trình bậc ba của $$\alpha$$) $$\alpha = \frac{1}{2}, \beta = \frac{3}{2}$$. Từ đó mà có lời giải như trên. Chú ý hệ phương trình rất giống hay chính xác hơn là tương đương với phương trình $$(1)$$. Một lần nữa lý do để ta phải học giải phương trình, hệ phương trình được giải thích.

Cuối cùng, tôi đề nghị các bạn học sinh áp dụng các phương pháp tương tự để giải quyết bài toán 3 của kỳ thi:

**Bài toán 3 (Olympic Trại hè Phương Nam 2016).** Một nhà địa chất đang ở vị trí $$A$$ trong sa mạc, cách con đường thẳng $$10\text{ km}$$ ($$AN = 10\text{ km}$$). Trên con đường thì xe của nhà địa chất có thể chạy với vận tốc $$50\text{ km/h}$$ nhưng trên sa mạc thì nó chỉ chạy được với vận tốc $$30\text{ km/h}$$. Nhà địa chất đang rất khát nước và ông biết rằng có một trạm xăng $$P$$ ở vị trí xuôi theo đường $$25\text{ km}$$ ($$NP = 25\text{ km}$$) và ở đó có xá xị Chương Dương ướp lạnh.

![Hình minh họa Bài toán 3](/public/epsilon/so-10/figures/fig20-01.svg)

a) Nhà địa chất tốn bao nhiêu phút để đi từ $$A$$ đến $$P$$ theo đường sa mạc?

b) Nếu nhà địa chất đi từ $$A$$ đến $$N$$, sau đó sử dụng con đường để đến $$P$$ thì có nhanh hơn đi từ $$A$$ đến $$P$$ theo đường sa mạc không?

c) Hãy tìm một cách đi nhanh hơn cho nhà địa chất. Cách của bạn đã là nhanh nhất chưa?

Các bạn học sinh ở Tiền Giang đã giải quyết rất tốt bài toán (ý nói câu cuối – tìm phương án tối ưu) mà không dùng đến đạo hàm. Còn các bạn thì sao?
