---
layout: epsilon_article
issue_slug: "so-21"
slug: "12-mo-rong-bat-dang-thuc-cua-vasile-cirtoaje"
section: "TOÁN OLYMPIC"
title: "Mở rộng bất đẳng thức của Vasile Cirtoaje"
author: "Ngô Văn Thái (Thái Bình), Đào Văn Nam (Hà Nội)"
pages: "147–152"
year: 2022
lang: vi
permalink: /epsilon/so-21/12-mo-rong-bat-dang-thuc-cua-vasile-cirtoaje/
---

## 1. Giới thiệu bất đẳng thức Vasile Cirtoaje

Bất đẳng thức Vasile Cirtoaje là một bất đẳng thức không khó nhưng rất chặt. Ngoài cấu trúc gọn, đẹp nó còn được phát biểu dưới hai dạng tương đương tường minh rất thuận tiện cho việc áp dụng để giải hàng loạt bài toán bất đẳng thức khác hay và khó. Trong bài viết này tác giả không đề cập đến ứng dụng của bất đẳng thức đó vào giải toán, mà chỉ xin giới thiệu một số mở rộng mới đã được các tác giả tìm ra trong thời gian gần đây.

Nội dung bất đẳng thức Vasile Cirtoaje như sau:

**Bài toán 1.** *Cho $$a, b, c$$ là ba số thực dương. Chứng minh rằng*

$$
\frac{a^2}{a^2 + ab + b^2} + \frac{b^2}{b^2 + bc + c^2} + \frac{c^2}{c^2 + ca + a^2} \geqslant 1. \tag{1}
$$

Từ bất đẳng thức (1) ta đưa về bất đẳng thức tương đương:

$$
\frac{1}{1 + \frac{b}{a} + \left(\frac{b}{a}\right)^2} + \frac{1}{1 + \frac{c}{b} + \left(\frac{c}{b}\right)^2} + \frac{1}{1 + \frac{a}{c} + \left(\frac{a}{c}\right)^2} \geqslant 1.
$$

Bây giờ ta đặt $$x = \frac{b}{a}, \ y = \frac{c}{b}, \ z = \frac{a}{c}$$ thì (1) được phát biểu dạng khác sau đây:

**Bài toán 2.** *Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$. Chứng minh rằng*

$$
\frac{1}{x^2 + x + 1} + \frac{1}{y^2 + y + 1} + \frac{1}{z^2 + z + 1} \geqslant 1. \tag{2}
$$

Bất đẳng thức (1) và (2) đã có vài cách chứng minh khác nhau đăng trên các diễn đàn Toán học sơ cấp. Song tất cả các cách chứng minh đó đều khá dài và phức tạp, kể cả cách chứng minh của chính tác giả Vasile Cirtoaje. Cách chứng minh đưa ra dưới đây của bạn Lê Khánh Sỹ ở Long An có lẽ là cách chứng minh hay nhất, đặc sắc nhất ở thời điểm hiện tại. Xin mời độc giả theo dõi thưởng thức. Thật vậy theo bất đẳng thức Cauchy-Schwarz sẽ được:

$$
\begin{aligned}
\frac{a^2}{a^2 + ab + b^2} + \frac{c^2}{c(a+b+c)} &\geqslant \frac{(a+c)^2}{a^2 + b^2 + c^2 + ab + bc + ca}, \\
\frac{b^2}{b^2 + bc + c^2} + \frac{a^2}{a(a+b+c)} &\geqslant \frac{(b+a)^2}{a^2 + b^2 + c^2 + ab + bc + ca}, \\
\frac{c^2}{c^2 + ca + a^2} + \frac{b^2}{b(a+b+c)} &\geqslant \frac{(c+b)^2}{a^2 + b^2 + c^2 + ab + bc + ca}.
\end{aligned}
$$

Cộng vế với vế của ba bất đẳng thức trên rồi rút gọn thì (1) đúng. Dấu đẳng thức xảy ra khi và chỉ khi $$a = b = c$$.

---

## 2. Một số mở rộng bất đẳng thức Vasile Cirtoaje

Theo các tác giả được biết bất đẳng thức (1) và (2) cũng mới chỉ có một mở rộng tầm thường sau đây đăng trên một số sách báo:

**Bài toán 3.** *Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$ và $$t \in \mathbb{R}$$. Chứng minh rằng*

$$
\frac{1}{x^{2t} + x^t + 1} + \frac{1}{y^{2t} + y^t + 1} + \frac{1}{z^{2t} + z^t + 1} \geqslant 1.
$$

Vì yêu mến vẻ đẹp quyến rũ của (1) và (2) các tác giả đã bỏ thời gian nghiên cứu mở rộng ra được các kết quả không tầm thường dưới đây. Các mở rộng này cũng đẹp, cũng chặt và cũng không dễ, hy vọng rằng các mở rộng đó sẽ có vai trò làm cầu nối để áp dụng giải được nhiều bài toán hay, khó, hóc búa hơn nữa.

**Mở rộng 1.** *Cho $$a, b, c$$ là ba số thực dương và $$k \geqslant 1$$. Chứng minh rằng*

$$
\frac{a^2}{a^2 + kab + b^2} + \frac{b^2}{b^2 + kbc + c^2} + \frac{c^2}{c^2 + kca + a^2} \geqslant \frac{3}{k+2}.
$$

*Lời giải.* Đặt vế trái của bài toán là $$A$$. Với giả thiết đã cho ta dễ dàng chứng minh được

$$
\frac{k+2}{a^2 + kab + b^2} \geqslant \frac{3}{a^2 + ab + b^2},
$$

hay

$$
\frac{(k+2)a^2}{a^2 + kab + b^2} \geqslant \frac{3a^2}{a^2 + ab + b^2}.
$$

Tương tự

$$
\frac{(k+2)b^2}{b^2 + kbc + c^2} \geqslant \frac{3b^2}{b^2 + bc + c^2},
$$

$$
\frac{(k+2)c^2}{c^2 + kca + a^2} \geqslant \frac{3c^2}{c^2 + ca + a^2}.
$$

Cộng vế với vế của ba bất đẳng thức trên sẽ được

$$
(k+2)A \geqslant \frac{3a^2}{a^2 + ab + b^2} + \frac{3b^2}{b^2 + bc + c^2} + \frac{3c^2}{c^2 + ca + a^2}.
$$

Mặt khác từ (1), ta có

$$
\frac{a^2}{a^2 + ab + b^2} + \frac{b^2}{b^2 + bc + c^2} + \frac{c^2}{c^2 + ca + a^2} \geqslant 1.
$$

Suy ra

$$
(k+2)A \geqslant 3,
$$

hay

$$
\frac{a^2}{a^2 + kab + b^2} + \frac{b^2}{b^2 + kbc + c^2} + \frac{c^2}{c^2 + kca + a^2} \geqslant \frac{3}{k+2}.
$$

Dấu đẳng thức của mở rộng 1 xảy ra khi và chỉ khi $$a = b = c$$. $$\square$$

Để tiếp tục có được mở rộng 2, 3, 4 cho (1) ta sử dụng đến bổ đề sau

*Nếu các số dương $$x_1, x_2, x_3, y_1, y_2, y_3$$ và*

$$
\begin{cases}
y_1 - x_1 > 0, \ y_2 - x_2 > 0, \ y_3 - x_3 > 0 \\
\frac{x_1}{y_1} + \frac{x_2}{y_2} + \frac{x_3}{y_3} \geqslant t > 0
\end{cases}
$$

*thì*

$$
\frac{x_1}{y_1 - x_1} + \frac{x_2}{y_2 - x_2} + \frac{x_3}{y_3 - x_3} \geqslant \frac{3t}{3 - t}.
$$

*Lời giải.* Từ giả thiết đã cho thì

$$
\frac{x_i}{y_i - x_i} > 0, \qquad \frac{y_i}{y_i - x_i} > 0, \qquad i = \overline{1, 3}.
$$

Theo bất đẳng thức Cauchy-Schwarz ta được

$$
\left(\sum_{i=1}^3 \frac{y_i}{y_i - x_i}\right)\left(\sum_{i=1}^3 \frac{y_i - x_i}{y_i}\right) \geqslant 3^2,
$$

tương đương với

$$
\left(\sum_{i=1}^3 \frac{y_i}{y_i - x_i}\right) - 3 \geqslant \frac{3^2}{\left(\sum_{i=1}^3 \frac{y_i - x_i}{y_i}\right)} - 3,
$$

$$
\sum_{i=1}^3 \left(\frac{y_i}{y_i - x_i} - 1\right) \geqslant \frac{3^2}{\sum_{i=1}^3 \left(1 - \frac{x_i}{y_i}\right)} - 3,
$$

$$
\sum_{i=1}^3 \frac{x_i}{y_i - x_i} \geqslant \frac{3^2}{3 - \sum_{i=1}^3 \frac{x_i}{y_i}} - 3,
$$

$$
\sum_{i=1}^3 \frac{x_i}{y_i - x_i} \geqslant \frac{3 \sum_{i=1}^3 \frac{x_i}{y_i}}{3 - \sum_{i=1}^3 \frac{x_i}{y_i}}.
$$

Đẳng thức của bất đẳng thức trên xảy ra khi và chỉ khi

$$
\frac{y_1}{y_1 - x_1} = \frac{y_2}{y_2 - x_2} = \frac{y_3}{y_3 - x_3},
$$

$$
\frac{x_1}{y_1} = \frac{x_2}{y_2} = \frac{x_3}{y_3}.
$$

Mặt khác từ giả thiết đã cho thì

$$
0 < t \leqslant \sum_{i=1}^3 \frac{x_i}{y_i} < 3.
$$

Hiển nhiên sẽ được

$$
\frac{3 \sum_{i=1}^3 \frac{x_i}{y_i}}{3 - \sum_{i=1}^3 \frac{x_i}{y_i}} \geqslant \frac{3t}{3 - t}.
$$

Vậy

$$
\sum_{i=1}^3 \frac{x_i}{y_i - x_i} \geqslant \frac{3t}{3 - t}.
$$

Đẳng thức của bổ đề xảy ra khi và chỉ khi

$$
\frac{x_1}{y_1} = \frac{x_2}{y_2} = \frac{x_3}{y_3} = \frac{t}{3}.
$$

Bổ đề được chứng minh. $$\square$$

**Mở rộng 2.** *Cho $$a, b, c$$ là ba số thực dương và $$0 \leqslant \alpha \leqslant 1$$. Chứng minh rằng*

$$
\frac{a^2}{\alpha a^2 + ab + b^2} + \frac{b^2}{\alpha b^2 + bc + c^2} + \frac{c^2}{\alpha c^2 + ca + a^2} \geqslant \frac{3}{2 + \alpha}. \tag{3}
$$

*Lời giải.* Trường hợp $$\alpha = 1$$ thì (3) chính là (1).

Trường hợp $$0 \leqslant \alpha < 1$$. Với giả thiết đã cho thì

$$
(1 - \alpha)VT_{(3)} = \frac{(1 - \alpha)a^2}{a^2 + ab + b^2 - (1 - \alpha)a^2} + \frac{(1 - \alpha)b^2}{b^2 + bc + c^2 - (1 - \alpha)b^2} + \frac{(1 - \alpha)c^2}{c^2 + ca + a^2 - (1 - \alpha)c^2}.
$$

Biểu thức vế phải của đẳng thức trên có các điều kiện đều phù hợp với giả thiết của bổ đề và theo (1) thì

$$
\frac{(1 - \alpha)a^2}{a^2 + ab + b^2} + \frac{(1 - \alpha)b^2}{b^2 + bc + c^2} + \frac{(1 - \alpha)c^2}{c^2 + ca + a^2} \geqslant (1 - \alpha).
$$

Do đó theo bổ đề ta được

$$
(1 - \alpha)VT_{(3)} \geqslant \frac{3(1 - \alpha)}{3 - (1 - \alpha)},
$$

cho nên

$$
VT_{(3)} \geqslant \frac{3}{2 + \alpha},
$$

hay

$$
\frac{a^2}{\alpha a^2 + ab + b^2} + \frac{b^2}{\alpha b^2 + bc + c^2} + \frac{c^2}{\alpha c^2 + ca + a^2} \geqslant \frac{3}{2 + \alpha}.
$$

Dấu đẳng thức của (3) xảy ra khi và chỉ khi $$a = b = c$$. $$\square$$

**Mở rộng 3.** *Cho $$a, b, c$$ là ba số thực dương và $$0 \leqslant \alpha \leqslant 1, \ k \geqslant 1$$. Chứng minh rằng*

$$
\frac{a^2}{\alpha a^2 + kab + b^2} + \frac{b^2}{\alpha b^2 + kbc + c^2} + \frac{c^2}{\alpha c^2 + kca + a^2} \geqslant \frac{3}{\alpha + k + 1}. \tag{4}
$$

*Lời giải.* Trường hợp $$\alpha = 1$$ thì (4) chính là mở rộng 1.

Trường hợp $$0 \leqslant \alpha < 1$$. Với giả thiết đã cho thì

$$
(1 - \alpha)VT_{(4)} = \frac{(1 - \alpha)a^2}{a^2 + kab + b^2 - (1 - \alpha)a^2} + \frac{(1 - \alpha)b^2}{b^2 + kbc + c^2 - (1 - \alpha)b^2} + \frac{(1 - \alpha)c^2}{c^2 + kca + a^2 - (1 - \alpha)c^2}.
$$

Biểu thức vế phải của đẳng thức trên có các điều kiện đều phù hợp với giả thiết của bổ đề và theo mở rộng 1 sẽ được

$$
\frac{(1 - \alpha)a^2}{a^2 + kab + b^2} + \frac{(1 - \alpha)b^2}{b^2 + kbc + c^2} + \frac{(1 - \alpha)c^2}{c^2 + kca + a^2} \geqslant \frac{3(1 - \alpha)}{k + 2}.
$$

Do đó theo bổ đề ta được

$$
(1 - \alpha)VT_{(4)} \geqslant \frac{3 \cdot \frac{3(1-\alpha)}{k+2}}{3 - \frac{3(1-\alpha)}{k+2}},
$$

hay

$$
VT_{(4)} \geqslant \frac{3}{\alpha + k + 1}.
$$

Hay

$$
\frac{a^2}{\alpha a^2 + kab + b^2} + \frac{b^2}{\alpha b^2 + kbc + c^2} + \frac{c^2}{\alpha c^2 + kca + a^2} \geqslant \frac{3}{\alpha + k + 1}.
$$

Dấu đẳng thức của (4) xảy ra khi và chỉ khi $$a = b = c$$. $$\square$$

Từ các mở rộng 1, 2, 3 nếu ta đặt $$x = \frac{b}{a}, \ y = \frac{c}{b}, \ z = \frac{a}{c}$$ thì sẽ lại được các bất đẳng thức mở rộng tương đương tương ứng sau đây:

**Mở rộng 4.** *Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$ và $$k \geqslant 1$$. Chứng minh rằng*

$$
\frac{1}{x^2 + kx + 1} + \frac{1}{y^2 + ky + 1} + \frac{1}{z^2 + kz + 1} \geqslant \frac{3}{k+2}.
$$

**Mở rộng 5.** *Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$, và $$0 \leqslant \alpha \leqslant 1$$. Chứng minh*

$$
\frac{1}{x^2 + x + \alpha} + \frac{1}{y^2 + y + \alpha} + \frac{1}{z^2 + z + \alpha} \geqslant \frac{3}{2 + \alpha}.
$$

**Mở rộng 6.** *Cho $$x, y, z$$ là ba số thực dương thỏa mãn $$xyz = 1$$ và $$0 \leqslant \alpha \leqslant 1, \ k \geqslant 1$$. Chứng minh rằng*

$$
\frac{1}{x^2 + kx + \alpha} + \frac{1}{y^2 + ky + \alpha} + \frac{1}{z^2 + kz + \alpha} \geqslant \frac{3}{1 + k + \alpha}.
$$

## Tài liệu tham khảo

[1] Trần Nam Dũng, 2017, *Phương pháp giải toán qua các bài toán Olympic*, NXB Thế giới.

[2] Phạm Kim Hùng, 2006, *Sáng tạo bất đẳng thức*, NXB Tri thức.

[3] Tạp chí Toán học và Tuổi trẻ Việt Nam.

[4] Tạp chí Epsilon Việt Nam.

[5] Mạng Internet.
