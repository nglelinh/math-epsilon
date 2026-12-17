---
layout: epsilon_article
issue_slug: "so-12"
slug: "14-giai-quyet-cac-bat-dang-thuc-tren-doan-bang-phuong-phap-doi-bien-so"
section: "Chuyên đề"
title: "Giải quyết các bất đẳng thức trên đoạn bằng phương pháp đổi biến số"
author: "Lương Văn Khải, Đỗ Trần Nguyên Huy"
pages: "142–152"
year: 2016
lang: vi
permalink: /epsilon/so-12/giai-quyet-cac-bat-dang-thuc-tren-doan-bang-phuong-phap-doi-bien-so/
---

*Lương Văn Khải — Đỗ Trần Nguyên Huy (Khoa Toán - Tin học, Trường Phổ thông Năng khiếu, ĐHQG Tp. HCM)*

## Giới thiệu

Bên cạnh các bất đẳng thức đối xứng, thuần nhất phổ biến, các bất đẳng thức trên đoạn hay khoảng cũng là một đề tài hấp dẫn với cái khó nằm ở việc khai thác triệt để giả thiết. Chẳng hạn, với giả thiết $$a, b, c \in [0, 1]$$, người ta thường dùng các đánh giá trung gian như $$abc \geqslant 0$$ hay $$(a-1)(b-1)(c-1) \leqslant 0$$; tuy nhiên việc áp dụng liên tiếp các đánh giá như vậy dễ làm giảm độ chặt và có thể không giải quyết được bài toán ban đầu. Bài viết này trình bày cách "phiên dịch" các giả thiết dạng đoạn, khoảng thành đẳng thức thông qua đổi biến số để bảo toàn độ chặt của bất đẳng thức cần chứng minh.

## 1. Cơ sở

**Bổ đề 1.** Cho số thực $$x \in (a, b]$$. Khi đó ta có các đánh giá

$$x - a \in (0; b - a] \to \frac{1}{x - a} \in \left[\frac{1}{b - a}, +\infty\right) \to \frac{1}{x - a} - \frac{1}{b - a} \in [0, +\infty).$$

Đặt $$m = \frac{1}{x - a} - \frac{1}{b - a}$$ thì $$m \geqslant 0$$, và ta có mối quan hệ

$$x = \frac{b - a}{m(b - a) + 1} + a.$$

**Chú ý.**
- Nếu $$b \to +\infty$$ thì đặt $$m = x - a$$.
- Nếu xét các biến trên $$[a, b]$$ thì cần xét trước trường hợp tồn tại một biến bằng $$a$$.

## 2. Bài tập

**Bài tập 1.** Cho $$a, b \in [0, 1]$$. Chứng minh rằng

$$ab + 1 \geqslant a + b.$$

*Lời giải.* Xét các trường hợp:
- Nếu tồn tại một biến bằng $$0$$. Không mất tính tổng quát, giả sử $$a = 0$$. Khi đó BĐT cần chứng minh trở thành $$b \leqslant 1$$, hiển nhiên đúng theo giả thiết.
- Nếu cả hai biến đều khác $$0$$. Đặt $$a = \frac{1}{x + 1}, b = \frac{1}{y + 1}$$ thì $$x, y \geqslant 0$$. Khi đó

$$a + b = \frac{x + y + 2}{(x + 1)(y + 1)}, \quad ab = \frac{1}{(x + 1)(y + 1)}$$

$$\Rightarrow ab + 1 \geqslant \frac{xy + x + y + 2}{(x + 1)(y + 1)} \geqslant \frac{x + y + 2}{(x + 1)(y + 1)} = a + b.$$

Bài toán được chứng minh xong.

**Nhận xét 1.** Cách làm quen thuộc cho bài toán cơ bản này là viết $$(ab + 1) - (a + b) = (a - 1)(b - 1) \geqslant 0$$. Cách đổi biến dài hơn nhưng chỉ ra rõ độ yếu của bất đẳng thức (chỉ cần $$xy \geqslant 0$$) và là nền tảng tư duy cho các bài tiếp theo.

---

**Bài tập 2.** Cho $$a, b, c \in [0; 1]$$. Chứng minh rằng

$$a + b + c \leqslant abc + 2.$$

*Lời giải.*

*Cách 1.* Theo đề bài ta có

$$(a - 1)(b - 1)(c - 1) \leqslant 0 \Rightarrow a + b + c \leqslant ab + bc + ca - abc + 1.$$

Lại để ý

$$(a - 1)(b - 1) \geqslant 0 \Rightarrow ab + 1 \geqslant a + b \Rightarrow abc + c \geqslant bc + ca$$

$$\Rightarrow a + b + c \leqslant abc + c + ab - abc + 1 = c + ab + 1. \quad (1)$$

Hơn nữa

$$(ab - 1)(c - 1) \geqslant 0 \Rightarrow c + ab \leqslant abc + 1 \Rightarrow c + ab + 1 \leqslant abc + 2. \quad (2)$$

Từ $$(1)$$ và $$(2)$$ ta có đpcm.

*Cách 2.*
- Giả sử tồn tại một biến bằng $$0$$. Không mất tính tổng quát, giả sử $$a = 0$$. BĐT cần chứng minh trở thành $$b + c \leqslant 2$$, hiển nhiên đúng theo giả thiết.
- Nếu cả ba biến đều khác $$0$$, đặt $$a = \frac{1}{1 + x}, b = \frac{1}{1 + y}, c = \frac{1}{1 + z}$$ thì $$x, y, z > 0$$. Khi đó

$$a + b + c = \frac{2(x + y + z) + xy + yz + zx + 3}{(1 + x)(1 + y)(1 + z)}, \quad abc = \frac{1}{(1 + x)(1 + y)(1 + z)}.$$

BĐT cần chứng minh tương đương với

$$\frac{2(x + y + z) + xy + yz + zx + 3}{(1 + x)(1 + y)(1 + z)} \leqslant \frac{1}{(1 + x)(1 + y)(1 + z)} + 2$$

$$\Leftrightarrow 2(x + y + z) + xy + yz + zx + 3 \leqslant 2(xyz + xy + yz + zx + x + y + z + 1) + 1$$

$$\Leftrightarrow xy + yz + zx + 2xyz \geqslant 0,$$

một điều hiển nhiên đúng. Bài toán được chứng minh xong.

**Nhận xét 2.** Bài này khó hơn bài đầu tiên: Cách 1 ngắn gọn nhưng đòi hỏi sự khéo léo, còn phương pháp đặt ẩn phụ giải quyết bài toán một cách tự nhiên về mặt ý tưởng.

---

**Bài tập 3.** Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng

$$a + b + c - (ab + bc + ca) \leqslant 1.$$

*(Đề chọn đội tuyển VMO trường Phổ thông Năng khiếu)*

*Lời giải.*
- Nếu trong ba số $$a, b, c$$ có một số bằng $$0$$, giả sử $$a = 0$$, BĐT cần chứng minh trở thành $$b + c - bc \leqslant 1$$, chính là Bài 1 ở trên.
- Nếu cả ba biến $$a, b, c$$ đều khác $$0$$, một lần nữa đặt $$a = \frac{1}{x + 1}, b = \frac{1}{y + 1}, c = \frac{1}{z + 1}$$ thì $$x, y, z \geqslant 0$$. Khi đó

$$a + b + c = \frac{2(x + y + z) + xy + yz + zx + 3}{(1 + x)(1 + y)(1 + z)},$$

$$ab + bc + ca = \frac{x + y + z + 3}{(1 + x)(1 + y)(1 + z)}.$$

BĐT cần chứng minh trở thành

$$\frac{x + y + z + xy + yz + zx}{(1 + x)(1 + y)(1 + z)} \leqslant 1$$

$$\Leftrightarrow x + y + z + xy + yz + zx \leqslant x + y + z + xy + yz + zx + xyz + 1 \Leftrightarrow xyz + 1 \geqslant 0,$$

một điều hiển nhiên đúng. Bài toán được chứng minh xong.

---

Khi mức độ bài toán tăng lên, các đánh giá trực tiếp trở nên khó khăn hơn nhiều, trong khi phương pháp đổi biến giữ được sự mạch lạc về ý tưởng và chỉ đòi hỏi thêm khối lượng tính toán.

**Bài tập 4.** Cho $$a, b, c \in [1, 2]$$. Chứng minh rằng

$$(a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) < 10.$$

*Lời giải.*

*Cách 1.* BĐT cần chứng minh tương đương với

$$\frac{a}{b} + \frac{b}{a} + \frac{b}{c} + \frac{c}{b} + \frac{c}{a} + \frac{a}{c} < 7.$$

Không mất tính tổng quát, giả sử $$1 \leqslant c \leqslant b \leqslant a \leqslant 2$$. Khi đó

$$(a - b)(a - c) \geqslant 0 \Leftrightarrow ab + bc \geqslant b^2 + ca \Leftrightarrow \begin{cases} \frac{a}{c} + 1 \geqslant \frac{a}{b} + \frac{b}{c} \\ \frac{c}{a} + 1 \geqslant \frac{c}{b} + \frac{b}{a} \end{cases}$$

Lại có

$$2 > \frac{a}{c} > \frac{1}{2} \Rightarrow (2c - a)(a - 2c) < 0 \Rightarrow 2(a^2 + c^2) < 5ca \Rightarrow 5 > 2\left(\frac{a}{c} + \frac{c}{a}\right).$$

Như vậy

$$\frac{a}{c} + \frac{c}{a} + 7 > \frac{a}{b} + \frac{b}{c} + 2\left(\frac{a}{c} + \frac{c}{a}\right),$$

tức là

$$\frac{a}{b} + \frac{b}{a} + \frac{b}{c} + \frac{c}{b} + \frac{c}{a} + \frac{a}{c} < 7.$$

Bài toán được chứng minh xong.

*Cách 2.* Đặt $$a = \frac{x + 2}{x + 1}, b = \frac{y + 2}{y + 1}, c = \frac{z + 2}{z + 1}$$ thì $$x, y, z \geqslant 0$$. Khi đó

$$a + b + c = \frac{4(xy + yz + zx) + 5(x + y + z) + 3xyz + 6}{(x + 1)(y + 1)(z + 1)},$$

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} = \frac{5(xy + yz + zx) + 8(x + y + z) + 3xyz + 12}{(x + 2)(y + 2)(z + 2)}.$$

Đặt

$$p = x + y + z, \quad q = xy + yz + zx, \quad r = xyz.$$

Để ý rằng

$$(x + 1)(y + 1)(z + 1) = p + q + r + 1,$$

$$(x + 2)(y + 2)(z + 2) = 4p + 2q + r + 8.$$

BĐT cần chứng minh trở thành

$$(8p + 5q + 3r + 12)(5p + 4q + 3r + 6) < 10(4p + 2q + r + 8)(p + q + r + 1)$$

$$\Leftrightarrow 40p^2 + 57pq + 27qr + 39pr + 20q^2 + 108p + 78q + 9r^2 + 54r + 72 < 40p^2 + 60pq + 30qr + 50pr + 20q^2 + 120p + 100q + 10r^2 + 90r + 80$$

$$\Leftrightarrow 3pq + 3qr + 11pr + 12p + 22q + r^2 + 36r + 8 > 0,$$

hiển nhiên đúng, và bài toán được chứng minh xong.

**Nhận xét 3.** Với bài này, ý tưởng ở Cách 1 rất đẹp mắt nhưng khó nghĩ ra, còn Cách 2 tuy tính toán có phần cồng kềnh nhưng lại đi theo hướng suy nghĩ tự nhiên.

---

**Bài tập 5.** Cho $$x, y, z \in [0, 1]$$. Chứng minh rằng

$$(x - x^2)(y - y^2)(z - z^2) \geqslant (x - yz)(y - zx)(z - xy).$$

*(Đề chọn đội tuyển chuyên Bảo Lộc - Lâm Đồng 2016)*

*Lời giải.*

*Cách 1.* Ta có các đẳng thức sau

$$(x - x^2)(y - y^2)(z - z^2) = (xyz - x^2 y^2 z^2) - xyz(x + y + z - xy - yz - zx),$$

$$(x - yz)(y - xz)(z - xy) = (xyz - x^2 y^2 z^2) - (x^2 y^2 + y^2 z^2 + z^2 x^2) + xyz(x^2 + y^2 + z^2).$$

BĐT cần chứng minh tương đương với

$$xyz(x + y + z - xy - yz - zx) \leqslant (x^2 y^2 + y^2 z^2 + z^2 x^2) - xyz(x^2 + y^2 + z^2)$$

$$\Leftrightarrow 3xyz(x + y + z - xy - yz - zx) \leqslant (xy + yz + zx)^2 - xyz(x + y + z)^2.$$

Nếu tồn tại một biến bằng $$0$$ thì vế trái bằng $$0$$, vế phải không âm nên BĐT đúng. Với $$x, y, z > 0$$, đặt $$x = \frac{1}{1 + a}, y = \frac{1}{1 + b}, z = \frac{1}{1 + c}$$ thì $$a, b, c \geqslant 0$$. Khi đó

$$x + y + z = \frac{2(a + b + c) + ab + bc + ca + 3}{(1 + a)(1 + b)(1 + c)},$$

$$xy + yz + zx = \frac{a + b + c + 3}{(1 + a)(1 + b)(1 + c)},$$

$$xyz = \frac{1}{(1 + a)(1 + b)(1 + c)}.$$

Thế thì

$$3xyz(x + y + z - xy - yz - zx) = \frac{3(a + b + c + ab + bc + ca)}{[(a + 1)(b + 1)(c + 1)]^2},$$

$$(xy + yz + zx)^2 - xyz(x + y + z)^2 = \frac{(a + b + c + 3)^2}{[(a + 1)(b + 1)(c + 1)]^2} - \frac{[2(a + b + c) + (ab + bc + ca) + 3]^2}{[(a + 1)(b + 1)(c + 1)]^3}.$$

Vậy ta cần chỉ ra

$$(a + b + c + 3)^2(a + 1)(b + 1)(c + 1) - [2(a + b + c) + (ab + bc + ca) + 3]^2 \geqslant 3(a + b + c + ab + bc + ca)(a + 1)(b + 1)(c + 1). \quad (3)$$

Đặt $$p = a + b + c, q = ab + bc + ca, r = abc$$ thì $$(a + 1)(b + 1)(c + 1) = p + q + r + 1$$.

Do $$(a - b)^2 + (b - c)^2 + (c - a)^2 \geqslant 0$$ nên $$p^2 \geqslant 3q$$. Khi đó $$(3)$$ trở thành

$$(p + q + r + 1)\left[(p + 3)^2 - 3(p + q)\right] \geqslant (2p + q + 3)^2$$

$$\Rightarrow (p + q + r + 1)(p^2 + 3p - 3q + 9) \geqslant (2p + q + 3)^2$$

$$\Leftrightarrow p^3 + p^2 q - 3q^2 + r(p^2 + 3p - 3q + 9) \geqslant q^2 + 4pq.$$

Theo BĐT Schur bậc 3 thì $$p^3 + 9r \geqslant 4pq$$, nên ta cần chứng minh

$$p^2 q + r(p^2 + 3p - 3q) \geqslant 4q^2. \quad (4)$$

Xét các trường hợp:
- Nếu $$4q \leqslant p^2$$ thì $$p^2 q \geqslant 4q^2$$ và $$r(p^2 + 3p - 3q) \geqslant r(p^2 - 4q) \geqslant 0$$ nên $$(4)$$ đúng.
- Nếu $$4q > p^2$$, theo BĐT Schur bậc 3 và để ý rằng $$p^2 + 3p - 3q \geqslant 3p$$, ta được

$$r(p^2 + 3p - 3q) \geqslant \frac{p(4q - p^2)}{9} \cdot 3p = \frac{p^2(4q - p^2)}{3},$$

nên bài toán sẽ được hoàn tất nếu chứng minh được

$$3p^2 q + p^2(4q - p^2) \geqslant 12q^2 \Leftrightarrow (4q - p^2)(p^2 - 3q) \geqslant 0,$$

một điều chắc chắn đúng. Bài toán được chứng minh xong.

*Cách 2 (Michael Rozenberg).* Với $$a \in [0, 1]$$ thì $$a - a^2 \geqslant 0$$ nên vế trái luôn không âm; do đó nếu vế phải không dương thì BĐT luôn đúng. Vì vậy, ta chỉ cần chứng minh BĐT cho trường hợp vế phải không âm.

Với $$x, y, z \in [0, 1]$$ thì

$$z(x + y) \leqslant x + y \Rightarrow x - yz + y - zx \geqslant 0,$$

tức là $$x - yz, y - zx$$ không thể cùng âm. Tương tự, $$y - zx, z - xy$$ không thể cùng âm. Vậy vế phải không âm khi và chỉ khi $$x - yz, y - zx, z - xy$$ đều không âm. Khi đó, BĐT cần chứng minh tương đương với

$$\sum_{\mathrm{cyc}} xyz(x^2 - yz) \geqslant \sum_{\mathrm{cyc}} (x^2 y^2 - xyz) \Leftrightarrow (x - y)^2(z^2 - xyz) \geqslant 0,$$

hiển nhiên đúng. Bài toán được chứng minh xong.

**Nhận xét 4.** Qua các ví dụ trên, việc biến đổi tương đương sau khi đặt ẩn phụ thường làm bất đẳng thức trở nên yếu hơn vì phép đặt đã cắt đi điểm dấu bằng tại một biên. Dù nhược điểm là biến đổi tương đương khá dài dòng, nếu kết hợp với các biến đổi ban đầu khéo léo thì lời giải sẽ gọn gàng hơn nhiều.

---

**Bài tập 6.** Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng

$$\frac{a}{b + c + 1} + \frac{b}{c + a + 1} + \frac{c}{a + b + 1} + (1 - a)(1 - b)(1 - c) \leqslant 1.$$

*(China TST 2003)*

*Lời giải.*
- Nếu $$a + b + c = 0$$ thì theo đề bài suy ra $$a = b = c = 0$$, BĐT xảy ra dấu bằng.
- Nếu $$a + b + c > 0$$, BĐT cần chứng minh tương đương với

$$1 - \left(\frac{a}{b + c + 1} + \frac{b}{c + a + 1} + \frac{c}{a + b + 1}\right) \geqslant (1 - a)(1 - b)(1 - c)$$

$$\Leftrightarrow \sum_{\mathrm{cyc}} \left(\frac{a}{a + b + c} - \frac{a}{b + c + 1}\right) \geqslant (1 - a)(1 - b)(1 - c)$$

$$\Leftrightarrow \frac{1}{a + b + c} \sum_{\mathrm{cyc}} \frac{a(1 - a)}{b + c + 1} \geqslant (1 - a)(1 - b)(1 - c)$$

$$\Leftrightarrow \sum_{\mathrm{cyc}} \frac{a(1 - a)}{b + c + 1} \geqslant (1 - a)(1 - b)(1 - c)(a + b + c)$$

$$\Leftrightarrow \sum_{\mathrm{cyc}} \left[a(1 - a)\left(\frac{1}{b + c + 1} - (1 - b)(1 - c)\right)\right] \geqslant 0.$$

Vậy ta chỉ cần chỉ ra với $$m, n \in [0, 1]$$ thì

$$\frac{1}{m + n + 1} - (1 - m)(1 - n) \geqslant 0. \quad (5)$$

- Nếu trong hai số $$m, n$$ có một số bằng $$0$$, giả sử $$m = 0$$ thì $$(5)$$ trở thành

$$\frac{1}{n + 1} - (1 - n) \geqslant 0 \Rightarrow 1 \geqslant 1 - n^2,$$

hiển nhiên đúng.
- Nếu cả hai số $$m, n$$ đều khác $$0$$, đặt $$m = \frac{1}{1 + x}, n = \frac{1}{1 + y}$$ thì $$x, y \geqslant 0$$. Khi đó

$$\frac{1}{m + n + 1} = \frac{(1 + x)(1 + y)}{(1 + x)(1 + y) + x + y + 2}, \quad (1 - m)(1 - n) = \frac{xy}{(1 + x)(1 + y)}.$$

Ta cần chứng minh

$$(1 + x)^2(1 + y)^2 \geqslant xy\left[(1 + x)(1 + y) + x + y + 2\right].$$

Bằng biến đổi tương đương, rút gọn điều cần chứng minh trở thành

$$(x + y + 1)(x + y + 1) \geqslant xy,$$

hiển nhiên đúng. Bài toán được chứng minh xong.

---

**Bài tập 7.** Cho $$a, b, c \in [0, 1]$$ thoả

$$\left(\frac{1}{a} - 1\right)\left(\frac{1}{b} - 1\right)\left(\frac{1}{c} - 1\right) = 1.$$

Tìm GTNN của biểu thức $$S = a^2 + b^2 + c^2$$.

*(Thi thử THPT QG 2016 THPT Thanh Hoa, Bình Phước)*

*Lời giải.* Trước hết xin phát biểu không chứng minh một bổ đề đơn giản nhưng rất quan trọng.

**Bổ đề 2.** Với $$a, b$$ là các số thực dương thoả mãn $$ab \geqslant 1$$, ta có BĐT

$$\frac{1}{a^2 + 1} + \frac{1}{b^2 + 1} \geqslant \frac{2}{1 + ab}.$$

*(Chứng minh bổ đề này khá đơn giản, xin dành lại cho bạn đọc.)*

Quay lại bài toán. Đặt $$a = \frac{1}{x + 1}, b = \frac{1}{y + 1}, c = \frac{1}{z + 1}$$ thì $$x, y, z > 0$$. Giả thiết trở thành $$xyz = 1$$ và $$S$$ trở thành

$$S = \frac{1}{(x + 1)^2} + \frac{1}{(y + 1)^2} + \frac{1}{(z + 1)^2}.$$

Theo BĐT Cauchy - Schwartz và bổ đề ở trên, ta có

$$\frac{1}{(x + 1)^2} + \frac{1}{(y + 1)^2} \geqslant \frac{1}{2}\left(\frac{1}{x^2 + 1} + \frac{1}{y^2 + 1}\right) \geqslant \frac{1}{xy + 1}$$

$$\Rightarrow S \geqslant \frac{1}{xy + 1} + \frac{1}{(1 + z)^2} = \frac{z}{z + 1} + \frac{1}{(1 + z)^2} = \frac{z^2 + z + 1}{(z + 1)^2} \geqslant \frac{3}{4}.$$

Vậy GTNN của $$S$$ là $$\frac{3}{4}$$ đạt tại $$a = b = c = \frac{1}{2}$$.

## 3. Một số bất đẳng thức không mẫu mực

Sự đơn giản về ý tưởng của phương pháp đổi biến đôi khi đi kèm khối lượng tính toán lớn, thậm chí khó khả thi khi gặp điều kiện chứa căn thức. Trong những tình huống đó, sự nhạy cảm và quan sát tinh tế là chìa khóa giải quyết.

**Bài tập 8.** Cho $$a, b, c \in \left(\frac{1}{\sqrt{6}}, \sqrt{6}\right)$$. Chứng minh rằng

$$\frac{4}{a + 3b} + \frac{4}{b + 3c} + \frac{4}{c + 3a} \geqslant \frac{3}{a + 2b} + \frac{3}{b + 2c} + \frac{3}{c + 2a}.$$

*(Mihaela Berindeanu)*

**Nhận xét 5.** Việc áp dụng phương pháp đổi biến ở đây đem lại khối lượng tính toán nặng, chưa kể căn thức xuất hiện ở điều kiện.

*Lời giải.* BĐT cần chứng minh tương đương với

$$\left(\frac{4}{a + 3b} - \frac{3}{a + 2b}\right) + \left(\frac{4}{b + 3c} - \frac{3}{b + 2c}\right) + \left(\frac{4}{c + 3a} - \frac{3}{c + 2a}\right) \geqslant 0.$$

Xét một số hạng đại diện là

$$\left(\frac{4}{a + 3b} - \frac{3}{a + 2b}\right) = \frac{a - b}{(a + 3b)(a + 2b)}.$$

Số hạng này không phải luôn không âm, nhưng nếu thêm một hạng tử có dạng $$\frac{1}{ka} - \frac{1}{kb}$$ vào số hạng đại diện và chứng minh được tổng thu được không âm, tức là

$$\left(\frac{4}{a + 3b} - \frac{3}{a + 2b}\right) + \frac{1}{ka} - \frac{1}{kb} = \frac{a - b}{(a + 3b)(a + 2b)} + \frac{1}{ka} - \frac{1}{kb} \geqslant 0,$$

thì BĐT ban đầu không đổi và được chứng minh. Giờ ta tìm hằng số $$k$$ sao cho

$$\frac{a - b}{(a + 3b)(a + 2b)} + \frac{1}{ka} - \frac{1}{kb} \geqslant 0 \quad \forall a, b.$$

Bằng các phép biến đổi tương đương và kĩ thuật chia đa thức hai biến, ta tìm được $$k = 12$$ là số cần tìm (việc chứng minh xin dành cho bạn đọc). Kiểm tra lại, ta thấy

$$\left(\frac{4}{a + 3b} - \frac{3}{a + 2b}\right) + \frac{1}{12a} - \frac{1}{12b} = \frac{a - b}{(a + 3b)(a + 2b)} + \frac{1}{12a} - \frac{1}{12b} = \frac{(a - b)^2(6b - a)}{12ab(a + 3b)(a + 2b)} \geqslant 0$$

(chú ý $$6b - a \geqslant 6 \cdot \frac{1}{\sqrt{6}} - \sqrt{6} \geqslant 0$$). Chứng minh tương tự với các trường hợp còn lại và cộng vế theo vế, ta có đpcm.

---

**Bài tập 9.** Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng

$$a + b + c \leqslant ab^2 + bc^2 + ca^2 + \frac{5}{4}.$$

*Lời giải.* Trước hết xin phát biểu và chứng minh một bổ đề quan trọng khác.

**Bổ đề 3.** Cho $$m, n, p > 0$$. Khi đó ta có

$$mn^2 + np^2 + pm^2 \leqslant \frac{4}{27}(m + n + p)^3.$$

*Chứng minh.* Không mất tính tổng quát, chuẩn hoá $$m + n + p = 3$$ và giả sử $$m$$ nằm giữa $$n, p$$. Khi đó

$$p(m - n)(m - p) \leqslant 0 \Rightarrow np^2 + pm^2 \leqslant m(p^2 + pn)$$

$$\Rightarrow mn^2 + np^2 + pm^2 \leqslant m(n^2 + p^2 + pn) \leqslant m(n + p)^2 = m(3 - m)^2 \leqslant 4.$$

Điều này chứng minh bổ đề.

Quay lại bài toán. BĐT cần chứng minh tương đương với

$$S = a(1 - b^2) + b(1 - c^2) + c(1 - a^2) \leqslant \frac{5}{4}.$$

Đặt $$x = 1 - a, y = 1 - b, z = 1 - c \in [0, 1]$$ và áp dụng bổ đề trên, ta có

$$S \leqslant 2(x + y + z) - (x + y + z)^2 + \frac{4}{27}(x + y + z)^3.$$

Đặt $$u = x + y + z \in [0, 3]$$. Khảo sát hàm $$g(u) = 2u - u^2 + \frac{4}{27}u^3$$ trên $$[0, 3]$$, ta tìm được GTLN của $$g(u)$$ là $$\frac{5}{4}$$ đạt tại $$u = \frac{3}{2}$$, và điều này chứng minh BĐT ban đầu.

## 4. Bài tập tự luyện

**Bài tập 10.** Cho $$a, b, c \in [0, 1]$$. Chứng minh rằng

$$(1 - a + ab)^2 + (1 - b + bc)^2 + (1 - c + ca)^2 \geqslant \frac{3}{2}.$$

**Bài tập 11.** *(TH & TT)* Cho $$a, b, c \in [1, 2]$$. Chứng minh rằng

$$a^3 + b^3 + c^3 \leqslant 5abc.$$

**Bài tập 12.** *(Nguyễn Anh Cường)* Cho $$x, y, z \in [1, 2]$$. Chứng minh rằng

$$\frac{xy}{yz + zx} + \frac{yz}{zx + xy} + \frac{zx}{xy + yz} \leqslant \frac{19}{12}.$$

**Bài tập 13.**
1. *(Algebraic Inequalities, Old and New methods)* Cho các số thực $$a, b, c$$ thuộc $$\left[\frac{1}{\sqrt{2}}, \sqrt{2}\right]$$. Chứng minh

$$\frac{3}{a + 2b} + \frac{3}{b + 2c} + \frac{3}{c + 2a} \geqslant \frac{2}{a + b} + \frac{2}{b + c} + \frac{2}{c + a}.$$

2. *(Bài toán tổng quát)* Cho số dương $$k$$ và $$a, b, c \in \left[\frac{1}{\sqrt{k(k + 1)}}, \sqrt{k(k + 1)}\right]$$. Chứng minh

$$\frac{k + 1}{a + kb} + \frac{k + 1}{b + kc} + \frac{k + 1}{c + ka} \geqslant \frac{k}{a + (k - 1)b} + \frac{k}{b + (k - 1)c} + \frac{k}{c + (k - 1)a}.$$

**Bài tập 14.** Cho $$a, b, c$$ thoả $$0 \leqslant a \leqslant 1 \leqslant b \leqslant c$$ và $$a + b + c = 3$$. Chứng minh rằng

$$a^2 b + b^2 c + c^2 a \geqslant abc + 2.$$

**Bài tập 15.** Cho $$a, b, c$$ thoả $$0 \leqslant a \leqslant 1 \leqslant b \leqslant c$$ và $$ab + bc + ca = 3$$. Chứng minh rằng

$$a^2 b + b^2 c + c^2 a \geqslant abc + 2.$$

## Tài liệu

[1] Nguyễn Anh Cường, *ABC Method Abstract Concreteness*.

[2] Võ Quốc Bá Cẩn, *Phân loại và phương pháp chứng minh bất đẳng thức*.

[3] Diễn đàn Art of Problem Solving: `http://www.artofproblemsolving.com/community/c6t243f6_inequalities`
