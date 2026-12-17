---
layout: epsilon_article
issue_slug: "so-11"
slug: "18-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay — Lời giải đẹp"
author: "Ban Biên tập Epsilon"
pages: "153–155"
year: 2016
lang: vi
permalink: /epsilon/so-11/bai-toan-hay-loi-giai-dep/
---

*Ban Biên tập Epsilon*

*Giới thiệu: Chuyên mục này được lấy cảm hứng từ bài viết của thầy Nguyễn Duy Liên ở số báo trước về bài toán số 6 trong kỳ thi IMO 2001 với 5 cách giải khác nhau. Mục này sẽ để dành viết về những bài toán hay, lời giải đẹp và những câu chuyện thú vị xung quanh những bài toán và lời giải đó.*

*Tên của chuyên mục được mượn từ tên của một nhóm những người yêu toán trên Facebook do anh Nguyễn Văn Lợi sáng lập “Bài toán hay – Lời giải đẹp – Đam mê toán học”. Chuyên mục ghi nhận các đề cử của bạn đọc và sẽ chọn đăng mỗi kỳ 1, 2 bài toán.*

*Số này chúng tôi sẽ giới thiệu với bạn đọc về bài toán số 3 trong đề thi toán quốc tế năm 2005 cùng với những lời giải rất độc đáo.*

**Bài toán.** Cho ba số thực dương $$x, y, z$$ thỏa mãn điều kiện $$xyz \geqslant 1$$. Chứng minh rằng

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} + \frac{y^5 - y^2}{y^5 + z^2 + x^2} + \frac{z^5 - z^2}{z^5 + x^2 + y^2} \geqslant 0.$$

**Lời giải 1.** *(Phạm Kim Hùng[^1])* Sử dụng giả thiết $$xyz \geqslant 1$$ và bất đẳng thức AM-GM, ta có

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} \geqslant \frac{x^5 - x^2 \cdot xyz}{x^5 + (y^2 + z^2) \cdot xyz} = \frac{x^4 - x^2 yz}{x^4 + yz(y^2 + z^2)} \geqslant \frac{2x^4 - x^2(y^2 + z^2)}{2x^4 + (y^2 + z^2)^2}.$$

Đặt $$a = x^2, b = y^2, c = z^2$$, ta cần chứng minh

$$\sum \frac{2c^2 - a(b + c)}{2a^2 + (b + c)^2} \geqslant 0,$$

hay là

$$\sum (a - b)\left[\frac{a}{2a^2 + (b + c)^2} - \frac{b}{2b^2 + (c + a)^2}\right] \geqslant 0,$$

hoặc

$$\sum (a - b)^2 \cdot \frac{c^2 + 2c(a + b) + a^2 - ab + b^2}{\left[2a^2 + (b + c)^2\right]\left[2b^2 + (c + a)^2\right]} \geqslant 0.$$

Hiển nhiên đúng, đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$.

**Lời giải 2.** *(Đáp án của BTC)* Chú ý rằng $$1 - \frac{x^5 - x^2}{x^5 + y^2 + z^2} = \frac{x^2 + y^2 + z^2}{x^5 + y^2 + z^2}$$, nên bất đẳng thức trên tương đương với

$$\sum \frac{x^2 + y^2 + z^2}{x^5 + y^2 + z^2} \leqslant 3.$$

Sử dụng giả thiết $$xyz \geqslant 1$$ và bất đẳng thức Cauchy-Schwarz, ta có

$$(x^2 + y^2 + z^2)^2 \leqslant \left(\sqrt{x^5 yz} + y^2 + z^2\right)^2 \leqslant (x^5 + y^2 + z^2)(yz + y^2 + z^2),$$

do đó

$$\frac{x^2 + y^2 + z^2}{x^5 + y^2 + z^2} \leqslant \frac{yz + y^2 + z^2}{x^2 + y^2 + z^2}.$$

Suy ra

$$\sum \frac{x^2 + y^2 + z^2}{x^5 + y^2 + z^2} \leqslant 2 + \frac{xy + yz + zx}{x^2 + y^2 + z^2} \leqslant 3.$$

Bài toán được chứng minh.

**Lời giải 3.** *(Iurie Boreico[^2])* Ta có

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} - \frac{x^5 - x^2}{x^5 + x^3(y^2 + z^2)} = \frac{(x^3 - 1)^2(y^2 + z^2)}{x(x^2 + y^2 + z^2)(x^5 + y^2 + z^2)} \geqslant 0,$$

kết hợp với giả thiết $$yz \geqslant \frac{1}{x}$$, ta được

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} \geqslant \frac{x^5 - x^2}{x^5 + x^3(y^2 + z^2)} = \frac{x^2 - \frac{1}{x}}{x^2 + y^2 + z^2} \geqslant \frac{x^2 - yz}{x^2 + y^2 + z^2}.$$

Từ đó suy ra

$$\frac{x^5 - x^2}{x^5 + y^2 + z^2} + \frac{y^5 - y^2}{y^5 + z^2 + x^2} + \frac{z^5 - z^2}{z^5 + x^2 + y^2} \geqslant 1 - \frac{xy + yz + zx}{x^2 + y^2 + z^2} \geqslant 0.$$

Vậy bài toán được chứng minh.

**Bình luận 1.** Bài toán này có 3 điểm khó, đó là:

1. Bất đẳng thức không thuần nhất bậc cao.
2. Bất đẳng thức dạng phân thức.
3. Điều kiện dạng bất đẳng thức.

Thông thường với các bất đẳng thức không thuần nhất có điều kiện đẳng thức, ta có thể dùng điều kiện đó để thực hiện bước chuẩn hóa, ở điều kiện bất đẳng thức sẽ khó hơn vì ta sẽ phải biết thay thế đúng chỗ (để sự thay thế đó là hợp lệ và không dẫn đến một bất đẳng thức sai).

Ba lời giải đã trình bày ở trên đã xử lý khéo léo 3 khó khăn mà bài toán đặt ra theo các trình tự khác nhau.

Lời giải của Phạm Kim Hùng xử lý vấn đề thuần nhất trước (thay $$1$$ bằng $$xyz$$ ở trên và ở dưới). Bước này là khá tinh tế và không hiển nhiên như thoạt nhìn (giảm tử số và tăng mẫu số lên) vì tử số có thể âm, do đó phải nhân chéo mới chứng minh được đánh giá đầu tiên. Tuy nhiên bước đánh giá đó là khá tự nhiên. Tiếp theo là bước đặt biến phụ để giảm bậc và cuối cùng là bước biến đổi về dạng SOS (một trong những sáng tạo của chính Phạm Kim Hùng).

Trong cách giải của đáp án, bước đầu tiên sử dụng mối liên hệ giữa tử số và mẫu số của các phân số để tạo ra 3 phân số mới có chung tử số. Tiếp theo là một áp dụng khá nghệ thuật của bất đẳng thức Cauchy - Schwarz, đồng thời sử dụng $$xyz \geqslant 1$$ để nâng bậc

$$x^2 + y^2 + z^2 \leqslant x^{\frac{5}{2}}(yz)^{\frac{1}{2}} + y^2 + z^2,$$

từ đó tạo ra bất đẳng thức đã được đồng bậc hóa (và lại có mẫu số chung, giải quyết được khó khăn thứ 2):

$$\frac{x^2 + y^2 + z^2}{x^5 + y^2 + z^2} \leqslant \frac{yz + y^2 + z^2}{x^2 + y^2 + z^2}.$$

Chú ý là ý thứ nhất của cách giải này cũng chứng minh được là chỉ cần chứng minh bất đẳng thức đề bài đúng cho trường hợp $$xyz = 1$$.

Trong cách giải của Iurie Boreico, việc thuần nhất hóa được chia thành 2 bước. Đầu tiên là thuần nhất hóa mẫu số. Bước này khá tự nhiên vì nếu $$x > 1$$ thì tử số dương và phân số sẽ nhỏ đi nếu ta tăng mẫu số lên (thay $$y^2 + z^2$$ bằng $$x^3(y^2 + z^2)$$) còn nếu $$x < 1$$ thì tử số âm và phân số cũng nhỏ đi nếu ta giảm mẫu số xuống (thay $$y^2 + z^2$$ bằng $$x^3(y^2 + z^2)$$). Cách viết trong lời giải chỉ là tường minh điều đó bằng công thức. Sau khi đã thuần nhất hóa được mẫu số rồi mới chuyển sang thuần nhất hóa tử số bằng cách thay $$\frac{1}{x}$$ bằng $$yz$$.

Với lời giải của mình, Iurie Boreico đã được nhận giải thưởng đặc biệt của IMO dành cho lời giải độc đáo. Đáng chú ý đây là giải đặc biệt duy nhất trong suốt 21 năm: từ năm 1996 đến 2016. Trước Iurie Boreico có Nikolay Nikolov được giải đặc biệt ở IMO 1995.

Có một điều thú vị là chính Nikolay Nikolov, học sinh đạt giải đặc biệt năm 1995, lấy cảm hứng từ bài toán IMO 2005 và lời giải của Iurie Boreico đã chứng minh được một mở rộng của bất đẳng thức này, cụ thể là:

Cho $$x_1, x_2, \dots, x_n$$ là các số thực dương thỏa mãn $$x_1 x_2 \cdots x_n \geqslant 1$$ và $$\alpha \geqslant 1$$. Khi đó ta có bất đẳng thức

$$\sum_{i=1}^n \frac{x_i^\alpha - x_i}{S - x_i + x_i^\alpha} \geqslant 0,$$

trong đó $$S = \sum_{i=1}^n x_i$$.

---

[^1]: Thành viên đội tuyển IMO Việt Nam 2 năm liên tiếp 2004 (giành HCV) và 2005 (giành HCB).
[^2]: Iurie Boreico là thành viên đội tuyển IMO của Moldova 5 năm liên tiếp từ 2003 đến 2007. Anh giành HCV với số điểm tuyệt đối (42/42) ở các năm 2005 và 2006.
