---
layout: epsilon_article
issue_slug: "so-05"
slug: "09-khoang-cach-tam-euler-va-apollonius"
section: "Hình học"
title: "Khoảng cách giữa tâm đường tròn Euler và tâm đường tròn Apollonius"
author: "Trịnh Xuân Minh"
pages: "75–80"
year: 2015
lang: vi
permalink: /epsilon/so-05/khoang-cach-tam-euler-va-apollonius/
---

*Trịnh Xuân Minh – Macau*

## Tóm tắt

Như tiêu đề đã nêu, phần này giới thiệu với bạn đọc về hệ thức liên hệ giữa tâm hai đường tròn tiếp xúc trong và ngoài với ba đường tròn bàng tiếp của một tam giác. Cách chứng minh của tác giả đã lâu (2009) và tương đối cồng kềnh nên hy vọng sau bài viết này có thể có một lời giải hình học đơn giản hơn dành cho nó. Để cho ngắn gọn và đỡ phức tạp, những điều đã biết hoặc cơ bản xin không chứng minh ở đây, thay vào đó người viết sẽ chú thích nguồn để bạn đọc tiện tham khảo.

---

Cho $$\triangle ABC$$ và những ký hiệu tương ứng sau:

- $$S$$ là diện tích $$\triangle ABC$$
- $$p$$ là nửa chu vi $$\triangle ABC$$
- $$R$$ là bán kính đường tròn ngoại tiếp $$\triangle ABC$$
- $$r$$ là bán kính đường tròn nội tiếp $$\triangle ABC$$
- $$M(\alpha_M, \beta_M, \gamma_M)$$ nếu $$\alpha_M \overrightarrow{MA} + \beta_M \overrightarrow{MB} + \gamma_M \overrightarrow{MC} = \vec{0}$$

Trước tiên chúng ta nhắc lại một số định lý và hệ thức cơ bản sau:

**Định lý Euler.** *Trong một tam giác, chân ba đường cao, ba trung điểm của ba cạnh, ba trung điểm của ba đoạn thẳng nối ba đỉnh với trực tâm, tất cả chín điểm này cùng nằm trên một đường tròn gọi là đường tròn 9 điểm hay đường tròn Euler.*

![Hình 1. Đường tròn Euler](/public/epsilon/so-05/figures/fig09-01.svg)
*Hình 1. Đường tròn Euler*

Đường tròn Euler có bán kính là $$\frac{R}{2}$$ và trong hệ thống các tâm Kimberling, tâm của nó là $$X_5$$ với $$\alpha_{X_5} = a\cos(B - C)$$.

**Định lý Feuerbach.** *Trong một tam giác, đường tròn Euler tiếp xúc đồng thời với đường tròn nội tiếp và ba đường tròn bàng tiếp.*

![Hình 2. Định lý Feuerbach](/public/epsilon/so-05/figures/fig09-02.svg)
*Hình 2. Định lý Feuerbach*

Định lý trên được công bố năm 1822 bởi nhà hình học người Đức, Karl Wilhelm Feuerbach (1800–1834).

**Định nghĩa (Đường tròn Apollonius).** *Đường tròn tiếp xúc trong với cả ba đường tròn bàng tiếp của một tam giác gọi là đường tròn Apollonius của tam giác đó.*

![Hình 3. Đường tròn Apollonius](/public/epsilon/so-05/figures/fig09-03.svg)
*Hình 3. Đường tròn Apollonius*

Đường tròn Apollonius có bán kính là $$\frac{p^2 + r^2}{4r}$$ và có tâm Kimberling $$X_{970}$$ với $$\alpha_{(X_{970})} = R(p^2 - r^2)a\cos A - a^2 S$$.

## Một số hệ thức cơ bản

**4.1)** $$S = \frac{abc}{4R} = pr = (p - a)r_a$$

**4.2)** $$a^2 + b^2 + c^2 = 2p^2 - 2r^2 - 8Rr$$

**4.3)** $$a\cos A + b\cos B + c\cos C = \frac{2S}{R}$$

**4.4)** $$\cos^2 A + \cos^2 B + \cos^2 C = 3 - \frac{a^2 + b^2 + c^2}{4R^2} = 3 - \frac{p^2 - r^2 - 4Rr}{2R^2}$$

**4.5)** $$ab\cos C + bc\cos A + ca\cos B = \frac{a^2 + b^2 + c^2}{2} = p^2 - r^2 - 4Rr$$

**4.6)** $$a\cos B\cos C + b\cos C\cos A + c\cos A\cos B = \frac{S}{R}$$

**4.7)** $$MA^2 = \frac{(\beta_M c)^2 + (\gamma_M b)^2 + 2bc\beta_M\gamma_M\cos A}{(\alpha_M + \beta_M + \gamma_M)^2}$$

**4.8)** $$(\alpha_M + \beta_M + \gamma_M)MS^2 = \alpha_M AS^2 + \beta_M BS^2 + \gamma_M CS^2 - \frac{\alpha_M\beta_M c^2 + \beta_M\gamma_M a^2 + \gamma_M\alpha_M b^2}{\alpha_M + \beta_M + \gamma_M}$$

Đường tròn Euler và đường tròn Apollonius gây sự chú ý đặc biệt với bản thân tôi bởi tính chất tiếp xúc của chúng với ba đường tròn bàng tiếp trong một tam giác. Cũng vì đó mà tôi từng nghĩ đến sự tồn tại của một hệ thức đẹp liên hệ giữa chúng, và quả đúng như vậy.

**Định lý.** *Gọi $$(E, R_E)$$ và $$(E', R_{E'})$$ lần lượt là đường tròn Euler và đường tròn Apollonius của $$\triangle ABC$$. Khi đó*

$$EE'^2 = (R_E + R_{E'})^2 \left(1 - \frac{r}{R_E}\right).$$

*Chứng minh.* Ta có $$\alpha_{E'} = R(p^2 - r^2)a\cos A - a^2 S$$.

Áp dụng **4.2** và **4.3**:

$$\begin{aligned}
\sum_{\text{cyclic}} \alpha_{E'} &= R(p^2 - r^2)\cdot \sum_{\text{cyclic}} a\cos A - S \cdot \sum_{\text{cyclic}} a^2 \\
&= R(p^2 - r^2)\cdot \frac{2S}{R} - S\cdot (2p^2 - 2r^2 - 8Rr) \\
&= 8RrS \qquad (1)
\end{aligned}$$

Áp dụng hệ thức **4.7** với $$M \equiv E$$ và $$\alpha_E = a\cos(B - C)$$ thu được $$4AE^2 = R^2 + 2bc\cos A$$. Kết quả trên cũng có được một cách gián tiếp thông qua việc xét quan hệ vị trí giữa $$E$$ với các điểm đặc biệt khác trên đường thẳng Euler (trọng tâm, trực tâm, tâm đường tròn ngoại tiếp...).

Như vậy,

$$\begin{aligned}
4\alpha_{E'} \cdot AE^2 &= (R^2 + 2bc\cos A)\left[R(p^2 - r^2)a\cos A - a^2 S\right] \\
&= \left[R^3(p^2 - r^2) - 8RS^2\right]a\cos A + 8R^2 S(p^2 - r^2)\cos^2 A - R^2 S \cdot a^2.
\end{aligned}$$

Áp dụng **4.2**, **4.3** và **4.4** ta có:

$$\begin{aligned}
4\sum_{\text{cyclic}} \alpha_{E'} \cdot AE^2 &= \left[R^3(p^2 - r^2) - 8RS^2\right]\cdot \sum_{\text{cyclic}} a\cos A \\
&\quad + 8R^2 S(p^2 - r^2)\cdot \sum_{\text{cyclic}} \cos^2 A - R^2 S \cdot \sum_{\text{cyclic}} a^2 \\
&= \left[R^3(p^2 - r^2) - 8RS^2\right]\frac{2S}{R} + 8R^2 S(p^2 - r^2)\left(3 - \frac{p^2 - r^2 - 4Rr}{2R^2}\right) \\
&\quad - R^2 S(2p^2 - 2r^2 - 8Rr) \\
&= 26R^2 S(p^2 - r^2) - 16S^3 - 2S(p^2 - r^2 - 4Rr)\left[2(p^2 - r^2) + R^2\right] \\
&= 26R^2 S(p^2 - r^2) - 16S^3 - 4S(p^2 - r^2)^2 - 2S(p^2 - r^2)(R^2 - 8Rr) + 8R^3 rS \\
&= -4S(p^2 - r^2)^2 + 8RS(3R + 2r)(p^2 - r^2) - 16S^3 + 8R^3 rS.
\end{aligned}$$

Suy ra,

$$\sum_{\text{cyclic}} \alpha_{E'} \cdot AE^2 = -S(p^2 - r^2)^2 + 2RS(3R + 2r)(p^2 - r^2) - 4S^3 + 2R^3 rS \qquad (2)$$

Lại có:

$$\begin{aligned}
\alpha_{E'} \beta_{E'} c^2 &= c^2\left[R(p^2 - r^2)a\cos A - a^2 S\right]\left[R(p^2 - r^2)b\cos B - b^2 S\right] \\
&= 4R^3 S(p^2 - r^2)^2 c\cos A\cos B - 4R^2 S^2(p^2 - r^2)(bc\cos A + ca\cos B) + 16R^2 S^4.
\end{aligned}$$

Áp dụng **4.5** và **4.6**:

$$\begin{aligned}
\sum_{\text{cyclic}} \alpha_{E'} \beta_{E'} c^2 &= 4R^3 S(p^2 - r^2)^2 \cdot \sum_{\text{cyclic}} c\cos A\cos B - 8R^2 S^2(p^2 - r^2)\cdot \sum_{\text{cyclic}} ab\cos C + 48R^2 S^4 \\
&= 4R^3 S(p^2 - r^2)^2 \cdot \frac{S}{R} - 8R^2 S^2(p^2 - r^2)(p^2 - r^2 - 4Rr) + 48R^2 S^4 \\
&= -4R^2 S^2(p^2 - r^2)^2 + 32R^3 r S^2(p^2 - r^2) + 48R^2 S^4 \qquad (3)
\end{aligned}$$

Sau cùng ta áp dụng $$(1)$$, $$(2)$$ và $$(3)$$ vào **4.8** với $$M \equiv E'$$ và $$S \equiv E$$ ta thu được:

$$\begin{aligned}
8RrS \cdot EE'^2 &= -S(p^2 - r^2)^2 + 2RS(3R + 2r)(p^2 - r^2) - 4S^3 + 2R^3 rS \\
&\quad + \frac{4R^2 S^2(p^2 - r^2)^2 - 32R^3 r S^2(p^2 - r^2) - 48R^2 S^4}{8RrS} \\
&= -S(p^2 - r^2)^2 + 2RS(3R + 2r)(p^2 - r^2) - 4S^3 + 2R^3 rS \\
&\quad + \frac{pR\left[(p^2 - r^2)^2 - 8Rr(p^2 - r^2) - 12S^2\right]}{2}.
\end{aligned}$$

Suy ra,

$$\begin{aligned}
EE'^2 &= \frac{(R - 2r)(p^2 - r^2)^2}{16Rr^2} + \frac{4RS(R + 2r)(p^2 - r^2)}{16RrS} + \frac{4Sr(R^3 - 3p^2 R - 2p^2 r)}{16RrS} \\
&= \frac{(R - 2r)(p^2 - r^2)^2 + 4Rr(R + 2r)(p^2 - r^2)}{16Rr^2} + \frac{R^3 - 3p^2 R - 2p^2 r}{4R} \\
&= \frac{R^2}{4} - \frac{Rr}{2} + \frac{Rr}{4} + \frac{p^2 R}{4r} - \frac{4p^2}{8} + \frac{p^2}{8} - \frac{8r^2}{16} + \frac{r^2}{16} + \frac{p^4}{16r^2} - \frac{p^4}{8Rr} - \frac{p^2 r}{4R} - \frac{r^3}{8R} \\
&= \frac{R^2}{4}\left(1 - \frac{2r}{R}\right) + R\frac{p^2 + r^2}{4r} - \frac{p^2 + r^2}{2} + \left(\frac{p^2 + r^2}{4r}\right)^2 - \frac{(p^2 + r^2)^2}{8Rr} \\
&= \left[\frac{R}{2} + \frac{p^2 + r^2}{4r}\right]^2 \left(1 - \frac{2r}{R}\right) = (R_E + R_{E'})^2 \left(1 - \frac{r}{R_E}\right) \quad \text{(điều phải chứng minh)}.
\end{aligned}$$

## Tài liệu tham khảo

[1] `http://faculty.evansville.edu/ck6/encyclopedia/ETC.html`

[2] `http://en.wikipedia.org/wiki/Euler_line`
