---
layout: epsilon_article
issue_slug: "so-11"
slug: "15-ve-bai-toan-tam-giac-80-80-20-tiep-theo"
section: "Hình học"
title: "Về bài toán tam giác 80-80-20 (tiếp theo)"
author: "Lê Phúc Lữ"
pages: "125–130"
year: 2016
lang: vi
permalink: /epsilon/so-11/ve-bai-toan-tam-giac-80-80-20-tiep-theo/
---

*Lê Phúc Lữ (Thành phố Hồ Chí Minh)*

*Giới thiệu: Tiếp theo Epsilon số 9, trong bài viết này, chúng ta sẽ xem xét tiếp 5 lời giải nữa cho bài toán tam giác $$80 - 80 - 20$$. Qua 10 lời giải cho bài toán thú vị này, ta thấy rằng hầu hết các cách tiếp cận đều tìm cách dựng tam giác đều và khai thác tính chất đặc biệt của mô hình. Bên cạnh đó, sẽ đi đến việc mở rộng trong một số giả thiết tương tự khác.*

*(Nhắc lại bài toán: Cho tam giác $$ABC$$ cân tại $$A$$ với $$\widehat{BAC} = 20^\circ$$, $$\widehat{ABC} = \widehat{ACB} = 80^\circ$$. Lấy $$D$$ trên $$AC$$ sao cho $$\widehat{DBC} = 50^\circ$$ và $$E$$ trên $$AB$$ sao cho $$\widehat{ECB} = 60^\circ$$. Tính góc $$\widehat{CED}$$.)*

## Cách 6 (của Alexander Kornienko)

![Hình minh họa Cách 6](/public/epsilon/so-11/figures/fig15-1.svg)

Gọi $$B'$$ là điểm đối xứng với $$B$$ qua $$AC$$ và $$C'$$ là điểm đối xứng với $$C$$ qua $$AB$$. Khi đó, dễ thấy rằng $$AB' = AB = AC = AC'$$ nên tam giác $$AB'C'$$ cân.

Ngoài ra, $$\widehat{B'AC'} = 20^\circ + 20^\circ + 20^\circ = 60^\circ$$ nên tam giác $$AB'C'$$ đều. Vì $$\widehat{AB'D} = \widehat{ABD} = 30^\circ$$ nên $$B'D$$ là phân giác của $$\widehat{AB'C'}$$ hay $$B'D$$ là trung trực của $$AC'$$.

Ta thấy $$EC = EA$$ (vì $$\widehat{ECA} = \widehat{EAC} = 20^\circ$$) nên $$EC' = EC = EA$$ hay $$E$$ cách đều $$A, C'$$.

Do đó, $$E \in DB'$$ hay $$E, D, B', M$$ thẳng hàng với $$M$$ là trung điểm của $$AC'$$.

Vậy ta có

$$\widehat{CED} = 180^\circ - (\widehat{C'EM} + \widehat{C'EB} + \widehat{BEC}) = 180^\circ - (70^\circ + 40^\circ + 40^\circ) = 30^\circ.$$

## Cách 7 (của Sergey Saprikin)

![Hình minh họa Cách 7](/public/epsilon/so-11/figures/fig15-2.svg)

Gọi $$T$$ là giao điểm phân giác $$\widehat{ACB}$$ với $$AB$$. Ta có:

$$\widehat{BTC} = 180^\circ - (\widehat{TBC} + \widehat{TCB}) = 180^\circ - (80^\circ + 40^\circ) = 60^\circ.$$

Ngoài ra, dễ thấy $$\triangle BTC = \triangle DTC$$ (c.g.c) nên $$\widehat{DTC} = 60^\circ$$.

Do đó, $$TE$$ là phân giác ngoài của góc $$\widehat{DTC}$$. Xét tam giác $$DTC$$ có $$E$$ là giao điểm của phân giác ngoài của $$\widehat{DTC}$$ và phân giác trong của $$\widehat{DCT}$$ nên $$E$$ là tâm đường tròn bàng tiếp góc $$C$$. Do đó $$\widehat{EDT} = \widehat{EDA}$$.

Cũng trong tam giác $$DTC$$, ta có $$\widehat{DTC} = 60^\circ$$, $$\widehat{DCT} = 40^\circ$$ nên $$\widehat{CDT} = 80^\circ$$. Do đó

$$\widehat{EDT} = \widehat{EDA} = \frac{180^\circ - 80^\circ}{2} = 50^\circ$$

nên

$$\widehat{EDC} = 50^\circ + 80^\circ = 130^\circ.$$

Vậy ta có

$$\widehat{CED} = 180^\circ - (130^\circ + 20^\circ) = 30^\circ.$$

## Cách 8 (bởi Luke Rapley)

![Hình minh họa Cách 8](/public/epsilon/so-11/figures/fig15-3.svg)

Đường tròn tâm $$C$$, bán kính $$CE$$ cắt $$CA, CB$$ lần lượt tại $$M, N$$.

Tam giác $$CEN$$ cân tại $$C$$, có $$\widehat{ECB} = 60^\circ$$ nên tam giác này đều. Suy ra $$EN = EC$$. Hơn nữa, tam giác $$EAC$$ cân tại $$E$$ nên $$EA = EC = EN$$.

Ngoài ra, $$\widehat{BEN} = 60^\circ - 40^\circ = 20^\circ = \widehat{EAM}$$.

Xét hai tam giác $$BEN$$ và $$MAE$$ có: $$\widehat{BEN} = \widehat{EAM}$$, $$EN = AE$$ và

$$BE = AB - AE = AC - EC = AC - CM = AM.$$

Do đó, hai tam giác này bằng nhau, suy ra $$BN = EM$$. Mặt khác $$MD = CM - CD = CN - CB = BN$$ nên $$ME = MD$$ hay tam giác $$MED$$ cân tại $$M$$.

Chú ý rằng

$$\widehat{DME} = 180^\circ - \widehat{AME} = 180^\circ - \widehat{EBN} = 80^\circ.$$

Ta tính được $$\widehat{MED} = \widehat{MDE} = \frac{180^\circ - 80^\circ}{2} = 50^\circ$$.

Do đó $$\widehat{CED} = \widehat{CEM} - \widehat{DEM} = 30^\circ$$.

## Cách 9 (bởi Mariano Perez)

![Hình minh họa Cách 9](/public/epsilon/so-11/figures/fig15-4.svg)

Trên $$AB$$ lấy điểm $$F$$ sao cho $$CF = CB$$. Khi đó, ta có $$CD = CB = CF$$ nên tam giác $$CDF$$ cân. Hơn nữa, $$\widehat{FCB} = 180^\circ - 2 \cdot 80^\circ = 20^\circ$$ nên $$\widehat{FCD} = 80^\circ - 20^\circ = 60^\circ$$. Suy ra tam giác $$CDF$$ đều.

Xét $$K \in AC$$ sao cho $$\widehat{CBK} = 60^\circ$$ và đặt $$P$$ là giao điểm của $$CE, BK$$.

Khi đó, ta cũng có $$\triangle CBP$$ đều nên tồn tại phép quay tâm $$C$$ biến $$\triangle CBP$$ thành $$\triangle CFD$$. Do đó, gọi $$M$$ là giao điểm của $$DF, BP$$ thì $$CM$$ là phân giác của $$\widehat{ACB}$$.

Xét phép đối xứng qua trục $$CM$$, ta có: $$P$$ biến thành $$F$$, $$D$$ biến thành $$B$$. Giả sử $$K$$ biến thành $$K'$$ thì $$K' \in BC$$.

Ta có:

$$\widehat{FCK'} = \widehat{PCK} = 20^\circ, \qquad \widehat{CFK'} = \widehat{CPK} = 120^\circ.$$

Do đó $$\widehat{CK'F} = 40^\circ$$ mà $$\widehat{FBK'} = 100^\circ$$ nên $$\widehat{BFK'} = 40^\circ$$. Suy ra $$\widehat{DPK} = \widehat{BFK'} = 40^\circ$$ và $$DP = DK$$.

Chú ý rằng tam giác $$CPK$$ là đều và $$EK = EP, DK = DP$$ nên $$ED$$ là trung trực của $$PK$$. Vì thế nên $$ED$$ cũng là phân giác của $$\widehat{PEK}$$.

Vậy ta có

$$\widehat{CED} = \widehat{PED} = \frac{60^\circ}{2} = 30^\circ.$$

## Cách 10

![Hình minh họa Cách 10](/public/epsilon/so-11/figures/fig15-5.svg)

Ta sẽ giải bài toán tổng quát. Đặt $$\widehat{A} = 2a, \widehat{DBC} = b, \widehat{ECB} = c, \widehat{CED} = x$$.

Theo định lý sin, ta có

$$
\begin{aligned}
\frac{CD}{\sin x} &= \frac{CE}{\sin(90^\circ + a + c - x)}, \\
\frac{CE}{\sin(90^\circ - a)} &= \frac{CB}{\sin(90^\circ - a - c)}, \\
\frac{CD}{\sin b} &= \frac{BC}{\sin(90^\circ + a - b)}.
\end{aligned}
$$

Từ đó, ta suy ra đẳng thức

$$\frac{\cos(a + c - x)}{\sin x} = \frac{\cos(a - b) \cos a}{\cos(a - c) \sin b}.$$

Mặt khác $$\cos(a + c - x) = \cos(a + c) \cos x + \sin(a + c) \sin x$$ nên

$$
\begin{aligned}
\cos(a + c) \cot x + \sin(a + c) &= \frac{\cos(a - b) \cos a}{\cos(a - c) \sin b} \\
\Leftrightarrow \cot x &= \frac{\cos(a - b) \cos a}{\cos(a + c) \cos(a - c) \sin b} - \tan(a + c).
\end{aligned}
$$

Với $$a = 10^\circ, b = 50^\circ, c = 60^\circ$$, ta có

$$
\begin{aligned}
\cot x &= \frac{\cos 40^\circ \cos 10^\circ}{\cos 70^\circ \cos 50^\circ \sin 50^\circ} - \tan 70^\circ = \frac{\cos 10^\circ}{\cos 70^\circ \cos 50^\circ} - \tan 70^\circ \\
&= \frac{\sin 100^\circ - \sin 70^\circ \cos 50^\circ}{\cos 70^\circ \cos 50^\circ} = \frac{2 \sin 50^\circ - \sin 70^\circ}{\cos 70^\circ} = \frac{2 \sin 130^\circ - \sin 70^\circ}{\cos 70^\circ} \\
&= \frac{2 \sin 60^\circ \cos 70^\circ + \cos 60^\circ \sin 70^\circ - \sin 70^\circ}{\cos 70^\circ} = \frac{\sqrt{3} \cos 70^\circ}{\cos 70^\circ} = \sqrt{3}.
\end{aligned}
$$

Do đó $$x = 30^\circ$$.

**Nhận xét.** Từ đẳng thức ở trên, ta còn xây dựng được một số trường hợp cho ra góc $$x$$ đẹp cho tam giác $$80 - 80 - 20$$ này:

| STT | Góc $$b$$ | Góc $$c$$ | Góc $$x$$ |
|---|---|---|---|
| 1 | 20 | 50 | 10 |
| 2 | 40 | 50 | 30 |
| 3 | 30 | 60 | 10 |
| 4 | 50 | 60 | 30 |
| 5 | 25 | 65 | 5 |
| 6 | 60 | 65 | 40 |
| 7 | 50 | 70 | 10 |
| 8 | 60 | 70 | 20 |

Chúng tôi sẽ giới thiệu lời giải cho một số trường hợp trong đó vào số tiếp theo.

Các thông tin này được tham khảo từ trang web: `http://www.qbyte.org/puzzles/p022s.html` và `http://www.qbyte.org/puzzles/p022ss.html`.
