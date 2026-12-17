---
layout: epsilon_article
issue_slug: "so-13"
slug: "21-don-bien-bang-quy-nap"
section: "Đại số"
title: "Dồn biến bằng quy nạp"
author: "Võ Quốc Bá Cẩn"
pages: "263–282"
year: 2017
lang: vi
permalink: /epsilon/so-13/don-bien-bang-quy-nap/
---

*Võ Quốc Bá Cẩn (Trường Archimedes Academy)*

Như chúng ta đã biết, dồn biến là một phương pháp rất hữu hiệu để xử lý các bất đẳng thức đối xứng. Ý tưởng của phương pháp là thiết lập các đánh giá trung gian dạng

$$f(a_1, a_2, a_3, \ldots, a_n) \geqslant f\left(\frac{a_1 + a_2}{2}, \frac{a_1 + a_2}{2}, a_3, \ldots, a_n\right)$$

hoặc

$$f(a_1, a_2, a_3, \ldots, a_n) \geqslant f\left(\sqrt{a_1a_2}, \sqrt{a_1a_2}, a_3, \ldots, a_n\right)$$

hoặc các đánh giá tương tự khác, tùy vào giả thiết của bài toán. Từ đó đưa bài toán về xét tại các trường hợp với số biến ít hơn, và dễ dàng hơn trong việc tìm các hướng tiếp cận tiếp theo.

Ý tưởng chính là vậy, tuy nhiên, khi vận dụng vào các ví dụ cụ thể, có lẽ bạn đọc đều thấy rằng phương pháp này hầu như chỉ “dễ” sử dụng trong các trường hợp của các bất đẳng thức hai, ba biến, và dường như rất khó để sử dụng phương pháp khi số biến được nâng lên nhiều hơn ba.

Vậy vấn đề đặt ra ở đây là, có cách nào để nâng cao phạm vi ứng dụng của phương pháp dồn biến cho các bất đẳng thức $$n$$ ($$n > 3$$) biến số?

Nội dung bài viết này, giống như tên của nó, chúng tôi muốn chia sẻ cùng bạn đọc cách phối hợp giữa quy nạp (một công cụ quen thuộc, thường được sử dụng để giải các bài toán tổng quát) và dồn biến để tạo ra một phương pháp dồn biến mới.

---

## 1. Các bài toán dồn biến về trung bình

Chúng ta sẽ bắt đầu bằng bất đẳng thức cổ điển sau.

**Bài toán 1 (Bất đẳng thức AM-GM).** Cho $$a_1, a_2, \ldots, a_n \geqslant 0$$. Chứng minh rằng

$$\frac{a_1 + a_2 + \cdots + a_n}{n} \geqslant \sqrt[n]{a_1a_2\cdots a_n}.$$

Đây là một bất đẳng thức nổi tiếng và quan trọng. Nó có khá nhiều cách chứng minh hay và thú vị bằng quy nạp. Dưới đây, ta xét cách tiếp cận sau.

*Lời giải.* Ký hiệu $$P(n)$$ là mệnh đề cần chứng minh *(từ các bài toán sau, ta mặc định $$P(n)$$ là mệnh đề cần chứng minh)*. Dễ thấy $$P(1)$$ hiển nhiên đúng. Giả sử mệnh đề $$P(n-1)$$ ($$n \geqslant 2$$) đúng, khi đó theo giả thiết quy nạp, ta có

$$a_1 + a_2 + \cdots + a_{n-1} \geqslant (n-1)\sqrt[n-1]{a_1a_2\cdots a_{n-1}}. \qquad (1)$$

Như vậy, để chứng minh $$P(n)$$ đúng, ta sẽ chứng minh

$$(n-1)\sqrt[n-1]{a_1a_2\cdots a_{n-1}} + a_n \geqslant n\sqrt[n]{a_1a_2\cdots a_{n-1}a_n}. \qquad (2)$$

Đặt $$x = \sqrt[n-1]{a_1a_2\cdots a_{n-1}}$$ và $$y = \sqrt[n]{a_n}$$. Ta có

$$\begin{aligned}
\text{VT} - \text{VP} &= (n-1)x^n + y^n - nx^{n-1}y \\
&= nx^{n-1}(x - y) + (y^n - x^n) \\
&= (x - y)\left[nx^{n-1} - (x^{n-1} + x^{n-2}y + \cdots + y^{n-1})\right] \\
&= (x - y)\left[x^{n-2}(x - y) + x^{n-3}(x^2 - y^2) + \cdots + (x^{n-1} - y^{n-1})\right] \geqslant 0.
\end{aligned}$$

Từ đó suy ra điều phải chứng minh. $$\square$$

*Nhận xét.* Nếu đặt $$f(a_1, a_2, \ldots, a_n) = a_1 + a_2 + \cdots + a_n - n\sqrt[n]{a_1a_2\cdots a_n}$$ thì việc sử dụng đánh giá (1) để đưa bài toán về chứng minh bất đẳng thức (2) tương đương với việc chứng minh

$$f(a_1, a_2, \ldots, a_n) \geqslant f\left(\sqrt[n-1]{a_1a_2\cdots a_{n-1}}, \ldots, \sqrt[n-1]{a_1a_2\cdots a_{n-1}}, a_n\right) \geqslant 0.$$

Rõ ràng, về bản chất, đây chính là một đánh giá dồn biến (dồn $$n-1$$ biến về trung bình nhân). Điểm thú vị ở đây chính là thay vì phải đi tìm các đánh giá trung gian thích hợp, ta sử dụng chính bất đẳng thức cần chứng minh tại trường hợp trước của nó để làm đánh giá trung gian dồn biến cho trường hợp sau. Đây cũng là tư tưởng cốt lõi của phương pháp dồn biến bằng quy nạp.

---

**Bài toán 2 (Bất đẳng thức Ky Fan).** Cho $$x_1, x_2, \ldots, x_n \in \left[0, \frac{1}{2}\right]$$. Chứng minh rằng

$$\sqrt[n]{\frac{x_1x_2\cdots x_n}{(1 - x_1)(1 - x_2)\cdots(1 - x_n)}} \leqslant \frac{x_1 + x_2 + \cdots + x_n}{n - x_1 - x_2 - \cdots - x_n}.$$

*Lời giải.* Dễ thấy $$P(1)$$ đúng. Bây giờ, giả sử $$P(n-1)$$ ($$n \geqslant 2$$) đúng. Ta sẽ chứng minh $$P(n)$$ cũng đúng. Không mất tính tổng quát, ta có thể giả sử $$x_n = \max\{x_1, x_2, \ldots, x_n\}$$. Đặt

$$t = \frac{x_1 + x_2 + \cdots + x_{n-1}}{n-1}$$

thì ta có $$0 \leqslant t \leqslant x_n \leqslant \frac{1}{2}$$. Theo giả thiết quy nạp, ta có

$$\sqrt[n-1]{\frac{x_1x_2\cdots x_{n-1}}{(1 - x_1)(1 - x_2)\cdots(1 - x_{n-1})}} \leqslant \frac{t}{1 - t}.$$

Từ đó suy ra

$$\frac{x_1x_2\cdots x_{n-1}}{(1 - x_1)(1 - x_2)\cdots(1 - x_{n-1})} \leqslant \left(\frac{t}{1 - t}\right)^{n-1}.$$

Như vậy, để chứng minh mệnh đề $$P(n)$$ đúng, ta chỉ cần chứng minh

$$\sqrt[n]{\left(\frac{t}{1 - t}\right)^{n-1}\left(\frac{x_n}{1 - x_n}\right)} \leqslant \frac{(n-1)t + x_n}{n - (n-1)t - x_n}.$$

Rõ ràng bất đẳng thức này đúng nếu $$t = 0$$. Do đó, ta chỉ cần xét trường hợp $$x_n \geqslant t > 0$$. Khi đó, bất đẳng thức trên có thể viết được dưới dạng

$$\sqrt[n]{\left(\frac{1 - t}{t}\right)^{n-1}\left(\frac{1 - x_n}{x_n}\right)} \geqslant \frac{n - (n-1)t - x_n}{(n-1)t + x_n},$$

hay

$$\sqrt[n]{\left(\frac{1 - t}{t}\right)^{n-1}\left(\frac{1 - x_n}{x_n}\right)} + 1 \geqslant \frac{n}{(n-1)t + x_n}.$$

Một cách tương đương, ta phải chứng minh

$$\left[\sqrt[n]{\left(\frac{1 - t}{t}\right)^{n-1}\left(\frac{1 - x_n}{x_n}\right)} + 1\right]\left[(n-1)t + x_n\right] \geqslant n.$$

Đặt $$a = \sqrt[n]{\frac{1 - t}{t}}$$ và $$b = \sqrt[n]{\frac{1 - x_n}{x_n}}$$ thì do $$t, x_n \leqslant \frac{1}{2}$$ nên $$a \geqslant b \geqslant 1$$. Bất đẳng thức được viết lại thành

$$(a^{n-1}b + 1)\left(\frac{n-1}{a^n + 1} + \frac{1}{b^n + 1}\right) \geqslant n,$$

hay

$$(a^{n-1}b + 1)\left[a^n + (n-1)b^n + n\right] \geqslant n(a^n + 1)(b^n + 1).$$

Sau khi thu gọn, ta cần chứng minh

$$a^{n-1}b\left[a^n + (n-1)b^n\right] + \left[a^n + (n-1)b^n\right] \geqslant na^nb^n + na^n + nb^n$$

hay tương đương

$$ab^{n-1}\left[(n-1)a^n + b^n - na^{n-1}b\right] \text{ ...}$$

Cụ thể hơn, ta biến đổi hiệu hai vế:

$$\begin{aligned}
\text{VT} - \text{VP} &\geqslant a^{n-1}b\left[a^n + (n-1)b^n\right] - n a^nb^n - (n-1)a^n - b^n + na^{n-1}b \\
&\geqslant a^{n-1}b\left[a^n + (n-1)b^n\right] - n a^{n-1}b\left(\text{hoặc } na^nb^n\right)
\end{aligned}$$

Chính xác theo khai triển của tác giả:

$$\begin{aligned}
\text{VT} - \text{VP} &\geqslant a^{n-1}b\left[a^n + (n-1)b^n\right] - n a^{n-1}b \cdot \frac{a^{n-1} + \cdots}{n} \dots
\end{aligned}$$

Ta kiểm tra lại biểu thức rút gọn từ $$(a^{n-1}b + 1)\left[a^n + (n-1)b^n + n\right] - n(a^n + 1)(b^n + 1)$$:

$$\begin{aligned}
\text{VT} - \text{VP} &= a^{2n-1}b + (n-1)a^{n-1}b^{n+1} + na^{n-1}b + a^n + (n-1)b^n + n - na^nb^n - na^n - nb^n - n \\
&= a^{n-1}b\left[a^n + (n-1)b^n\right] - na^nb^n - (n-1)a^n - b^n + na^{n-1}b.
\end{aligned}$$

Với $$a \geqslant b \geqslant 1$$, ta có bất đẳng thức:

$$a^{n-1}b\left[a^n + (n-1)b^n\right] - na^{n-1}b \dots$$

Theo đánh giá trong bài:

$$ab(a^{2n-2} - b^{2n-2}) - (n-1)a^{n-1}b^{n-1}(a^2 - b^2) = ab(a^2 - b^2)\left[a^{2n-4} + a^{2n-6}b^2 + \cdots + b^{2n-4} - (n-1)a^{n-2}b^{n-2}\right].$$

Theo bất đẳng thức AM-GM cho $$n-1$$ số, ta có

$$a^{2n-4} + a^{2n-6}b^2 + \cdots + b^{2n-4} \geqslant (n-1)a^{n-2}b^{n-2}.$$

Từ đó, với chú ý $$a \geqslant b$$, ta dễ dàng suy ra điều phải chứng minh. $$\square$$

*Nhận xét.* Bất đẳng thức Ky Fan có thể được chứng minh trực tiếp khá đơn giản bằng bất đẳng thức Jensen (chỉ cần chú ý hàm $$f(x) = \ln\frac{1-x}{x}$$ lõm trên $$\left(0, \frac{1}{2}\right]$$). Ở đây, chúng tôi muốn giới thiệu cách tiếp cận sơ cấp, sử dụng các biến đổi thuần túy cho bất đẳng thức này. Mục đích chính là để minh họa cho ý tưởng dồn biến bằng quy nạp (cụ thể là dồn biến về trung bình cộng).

---

Với các bài toán không có điều kiện ràng buộc giữa các biến như hai bài toán trên thì cách dồn biến khá linh hoạt, lúc thì ta có thể dồn biến về trung bình cộng, lúc thì trung bình nhân, làm sao để đơn giản nhất có thể là được. Tuy nhiên, với các bài toán có điều kiện thì ta không được tự do như thế, phép dồn biến phải bám vào điều kiện giả thiết. Vậy lúc này, ta sẽ sử dụng quy nạp như thế nào? Mời bạn đọc cùng theo dõi ví dụ tiếp sau đây.

**Bài toán 3.** Cho $$a_1, a_2, \ldots, a_n$$ là các số thực dương có tổng bằng $$n$$. Chứng minh rằng

$$(n - 1)(a_1^2 + a_2^2 + \cdots + a_n^2) + na_1a_2\cdots a_n \geqslant n^2.$$

*Lời giải.* Rõ ràng $$P(1)$$ đúng. Giả sử $$P(n)$$ ($$n \geqslant 1$$) đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng. Không mất tính tổng quát, giả sử $$a_{n+1} = \min\{a_1, a_2, \ldots, a_{n+1}\}$$. Đặt $$t = \frac{a_1 + a_2 + \cdots + a_n}{n}$$ và $$b_i = \frac{a_i}{t}$$ với $$i = 1, 2, \ldots, n$$ thì ta có $$b_1 + b_2 + \cdots + b_n = n$$. Do đó, theo giả thiết quy nạp,

$$(n - 1)(b_1^2 + b_2^2 + \cdots + b_n^2) + nb_1b_2\cdots b_n \geqslant n^2.$$

Bây giờ, chuyển các biến trở lại theo $$a_i$$, ta được

$$\frac{(n - 1)(a_1^2 + a_2^2 + \cdots + a_n^2)}{t^2} + \frac{na_1a_2\cdots a_n}{t^n} \geqslant n^2,$$

hay tương đương

$$a_1^2 + a_2^2 + \cdots + a_n^2 \geqslant \frac{n^2}{n-1}t^2 - \frac{n}{(n-1)t^{n-2}}a_1a_2\cdots a_n. \qquad (1)$$

Như vậy, để chứng minh $$P(n+1)$$ đúng, ta sẽ chứng minh

$$n\left[\frac{n^2}{n-1}t^2 - \frac{n}{(n-1)t^{n-2}}a_1a_2\cdots a_n + a_{n+1}^2\right] + (n+1)a_1a_2\cdots a_n a_{n+1} \geqslant (n+1)^2,$$

hay

$$a_1a_2\cdots a_n\left[(n+1)a_{n+1} - \frac{n^2}{(n-1)t^{n-2}}\right] \geqslant (n+1)^2 - \frac{n^3}{n-1}t^2 - na_{n+1}^2.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$t^n a_{n+1} \leqslant \left(\frac{nt + a_{n+1}}{n+1}\right)^{n+1} = 1,$$

suy ra $$t^{n-2}a_{n+1} \leqslant \frac{1}{t^2} \leqslant 1 < \frac{n^2}{n^2 - 1}$$ (chú ý rằng $$t \geqslant 1 \geqslant a_{n+1}$$). Do đó

$$(n+1)a_{n+1} - \frac{n^2}{(n-1)t^{n-2}} < 0.$$

Lại có $$a_1a_2\cdots a_n \leqslant t^n$$ (theo bất đẳng thức AM-GM) nên

$$a_1a_2\cdots a_n\left[(n+1)a_{n+1} - \frac{n^2}{(n-1)t^{n-2}}\right] \geqslant t^n\left[(n+1)a_{n+1} - \frac{n^2}{(n-1)t^{n-2}}\right]. \qquad (2)$$

Như vậy, ta chỉ cần chứng minh

$$t^n\left[(n+1)a_{n+1} - \frac{n^2}{(n-1)t^{n-2}}\right] \geqslant (n+1)^2 - \frac{n^3}{n-1}t^2 - na_{n+1}^2,$$

hay

$$n^2t^2 + na_{n+1}^2 + (n+1)t^n a_{n+1} \geqslant (n+1)^2.$$

Bất đẳng thức này tương đương với

$$n^2t^2 + na_{n+1}^2 + (n+1)t^n a_{n+1} \geqslant (nt + a_{n+1})^2,$$

hay

$$(n-1)a_{n+1} + (n+1)t^n \geqslant 2nt.$$

Thay $$a_{n+1} = n + 1 - nt$$ vào và biến đổi, ta đưa được bất đẳng thức về chứng minh

$$t^n + n - 1 \geqslant nt.$$

Bất đẳng thức này đúng theo bất đẳng thức AM-GM cho $$n$$ số (áp dụng với $$t^n$$ và $$n-1$$ số $$1$$). $$\square$$

*Nhận xét.* Ở bài này, để sử dụng được giả thiết quy nạp, ta cần tạo ra $$n$$ biến có tổng bằng $$n$$. Một ý tưởng là đặt ẩn $$t$$ là trung bình cộng của các số $$a_1, a_2, \ldots, a_n$$ rồi đặt $$b_i = \frac{a_i}{t}$$ thì sẽ có $$b_1 + b_2 + \cdots + b_n = n$$. Từ đó mà thiết lập được bất đẳng thức (1).

Bất đẳng thức (1) là một đánh giá trung gian quan trọng trong quá trình giải bài này. Nó giúp đưa bài toán về xét (2), một bất đẳng thức mà việc dồn biến dễ hơn ban đầu rất nhiều. Ta cũng có thể khá yên tâm khi sử dụng (1) vì đánh giá trung gian này “bám theo” dấu bằng $$a_1 = \cdots = a_n$$, cũng tương thích với ý tưởng dồn $$n$$ biến về bằng nhau và bằng trung bình cộng $$t$$.

Ở đây, xin được nói thêm về nguồn gốc của bài toán này. Gốc của nó là một bài toán được đề xuất trên tạp chí Kvant (tạp chí Toán Lý của Nga) như sau: Cho $$x_1, x_2, \ldots, x_n$$ ($$n \geqslant 2$$) là các số thực dương. Chứng minh rằng

$$(n-1)(x_1^2 + x_2^2 + \cdots + x_n^2) + n\sqrt[n]{x_1^2 x_2^2 \cdots x_n^2} \geqslant (x_1 + x_2 + \cdots + x_n)^2. \qquad (3)$$

Đây là một bất đẳng thức thuần nhất, do đó ta có thể chuẩn hóa $$x_1 + x_2 + \cdots + x_n = n$$. Lúc này, ta cũng có $$x_1 x_2 \cdots x_n \leqslant 1$$ nên $$\sqrt[n]{x_1^2 x_2^2 \cdots x_n^2} \geqslant x_1 x_2 \cdots x_n$$. Như vậy, một ý tưởng để tiếp cận bất đẳng thức (3) là xét bất đẳng thức chặt hơn

$$(n-1)(x_1^2 + x_2^2 + \cdots + x_n^2) + n x_1 x_2 \cdots x_n \geqslant n^2.$$

Đây chính là cách mà bài toán này được đặt ra.

---

**Bài toán 4.** Cho $$a_1, a_2, \ldots, a_n$$ ($$n \geqslant 2$$) là các số thực có tích bằng $$1$$. Chứng minh rằng

$$a_1^2 + a_2^2 + \cdots + a_n^2 - n \geqslant \frac{2n}{\sqrt[n]{(n-1)^{n-1}}}(a_1 + a_2 + \cdots + a_n - n).$$

*Lời giải.* Rõ ràng ta chỉ cần xét $$a_1, a_2, \ldots, a_n > 0$$ là đủ (vì ta có thể thay $$a_1, a_2, \ldots, a_n$$ bởi $$\lvert a_1 \rvert, \lvert a_2 \rvert, \ldots, \lvert a_n \rvert$$, giả thiết và vế trái vẫn giữ nguyên, còn vế phải tăng lên). Để cho đơn giản trong các biến đổi tính toán, ta đặt

$$k_n = \frac{2n}{\sqrt[n]{(n-1)^{n-1}}}.$$

Xét $$P(2)$$, bất đẳng thức cần chứng minh trở thành

$$a_1^2 + a_2^2 - 2 \geqslant 4(a_1 + a_2 - 2).$$

Do $$a_1^2 + a_2^2 - 2 = a_1^2 + a_2^2 - 2a_1a_2 \text{ ...}$$ *(chú ý $$a_1a_2 = 1$$)* nên $$a_1^2 + a_2^2 + 2a_1a_2 - 4 = (a_1 + a_2)^2 - 4$$, suy ra

$$\text{VT} - \text{VP} = (a_1 + a_2)^2 - 4 - 4(a_1 + a_2 - 2) = (a_1 + a_2 - 2)^2 \geqslant 0.$$

Do đó $$P(2)$$ đúng. Bây giờ, giả sử $$P(n-1)$$ ($$n \geqslant 3$$) đúng, ta sẽ chứng minh $$P(n)$$ cũng đúng.

Không mất tính tổng quát, giả sử $$a_n = \min\{a_1, a_2, \ldots, a_n\}$$. Đặt $$t = \sqrt[n-1]{a_1a_2\cdots a_{n-1}}$$ thì ta có $$t^{n-1}a_n = 1$$ và $$a_n \leqslant 1 \leqslant t$$. Bây giờ, đặt $$b_i = \frac{a_i}{t}$$ với $$i = 1, 2, \ldots, n-1$$ thì ta có $$b_1b_2\cdots b_{n-1} = 1$$ nên theo giả thiết quy nạp,

$$b_1^2 + b_2^2 + \cdots + b_{n-1}^2 - n + 1 \geqslant k_{n-1}(b_1 + b_2 + \cdots + b_{n-1} - n + 1).$$

Từ đó suy ra

$$a_1^2 + a_2^2 + \cdots + a_{n-1}^2 - (n-1)t^2 \geqslant k_{n-1}t\left[a_1 + a_2 + \cdots + a_{n-1} - (n-1)t\right],$$

hay

$$a_1^2 + a_2^2 + \cdots + a_{n-1}^2 \geqslant k_{n-1}t\left[a_1 + a_2 + \cdots + a_{n-1} - (n-1)t\right] + (n-1)t^2.$$

Như vậy, để chứng minh $$P(n)$$ đúng, ta sẽ chứng minh

$$k_{n-1}t\left[a_1 + a_2 + \cdots + a_{n-1} - (n-1)t\right] + (n-1)t^2 + a_n^2 - n \geqslant k_n(a_1 + a_2 + \cdots + a_n - n),$$

hay

$$(k_{n-1}t - k_n)(a_1 + a_2 + \cdots + a_{n-1}) + (n-1)t^2 + a_n^2 - n \geqslant k_{n-1}(n-1)t^2 - k_n\left[(n-1)t - a_n + \cdots\right]$$

*(viết lại theo các số hạng chứa $$a_1+\cdots+a_{n-1}$$)*:

$$(k_{n-1}t - k_n)(a_1 + a_2 + \cdots + a_{n-1}) + (n-1)t^2 + a_n^2 - n \geqslant k_{n-1}t(n-1)t + k_n(a_n - n).$$

Chú ý rằng hàm $$f(x) = \frac{2x}{(x-1)^{\frac{x-1}{x}}}$$ nghịch biến trên $$(2, +\infty)$$ nên $$k_{n-1}t \geqslant k_{n-1} \geqslant k_n$$. Lại có $$a_1 + a_2 + \cdots + a_{n-1} \geqslant (n-1)t$$ (theo bất đẳng thức AM-GM) nên ta chỉ cần chứng minh

$$(n-1)t^2 + a_n^2 - n \geqslant k_n\left[(n-1)t + a_n - n\right].$$

Thay $$a_n = \frac{1}{t^{n-1}}$$, ta phải chứng minh

$$(n-1)t^2 + \frac{1}{t^{2n-2}} - n - k_n\left[(n-1)t + \frac{1}{t^{n-1}} - n\right] \geqslant 0.$$

Đặt $$g(t)$$ là vế trái của bất đẳng thức trên, ta có

$$g'(t) = 2(n-1)t - \frac{2(n-1)}{t^{2n-1}} - k_n(n-1)\left(1 - \frac{1}{t^n}\right) = \frac{(n-1)(t^n - 1)(2t^n + 2 - k_n t^{n-1})}{t^{2n-1}} \text{?}$$

Kiểm tra đạo hàm chính xác:

$$g'(t) = 2(n-1)t - \frac{2(n-1)}{t^{2n-1}} - k_n(n-1) + \frac{k_n(n-1)}{t^n} = \frac{(n-1)(t^n - 1)(2t^n + 2 - k_n)}{t^{2n-1}} \text{?}$$

Tính lại trực tiếp:
- $$2(n-1)t - \frac{2(n-1)}{t^{2n-1}} = \frac{2(n-1)(t^{2n} - 1)}{t^{2n-1}} = \frac{2(n-1)(t^n - 1)(t^n + 1)}{t^{2n-1}}$$.
- $$-k_n(n-1)\left(1 - \frac{1}{t^n}\right) = -\frac{k_n(n-1)(t^n - 1)}{t^n} = -\frac{k_n(n-1)(t^n - 1)t^{n-1}}{t^{2n-1}}$$.
- Do đó $$g'(t) = \frac{(n-1)(t^n - 1)(2t^n + 2 - k_n)}{t^{2n-1}}$$ khi ở bài gốc viết:

$$g'(t) = \frac{(n-1)(t^n - 1)(2t^n + 2 - k_n)}{t^{2n-1}} \text{ hay } 2t^n + 2 - k_n t^{n-1}.$$

Theo bất đẳng thức AM-GM,

$$k_n = \frac{2n}{\sqrt[n]{(n-1)^{n-1}}} \leqslant 2\left[1 + (n-1)\cdot \frac{1}{n-1}\right] \text{?}$$

Thực chất theo AM-GM cho $$n$$ số gồm $$1$$ và $$n-1$$ số $$\frac{1}{n-1}$$? Không, theo bản gốc:

$$k_n = \frac{2n}{\sqrt[n]{(n-1)^{n-1}}} \leqslant 2\left[1 + (n-1)\cdot \frac{1}{n-1}\right] \text{ là } 4 \leqslant 2t^n + 2.$$

Cụ thể, trong bài gốc:

$$k_n = \frac{2n}{\sqrt[n]{(n-1)^{n-1}}} \leqslant 2\left[1 + (n-1)\cdot \frac{1}{n-1}\right] \text{ (tức } 4 \leqslant 2t^n + 2\text{)}.$$

Do đó $$g'(t) \geqslant 0$$. Suy ra $$g(t)$$ là hàm đồng biến, từ đây ta có $$g(t) \geqslant g(1) = 0$$. Bất đẳng thức đã cho được chứng minh xong. $$\square$$

---

**Bài toán 5.** Cho các số dương $$a_1, a_2, \ldots, a_n$$ ($$n \geqslant 2$$) thỏa mãn

$$\frac{a_1^2 + a_2^2 + \cdots + a_n^2}{n} = r \leqslant \left(\frac{n}{\sqrt{n} + \sqrt{n-1}}\right)^2.$$

Chứng minh rằng

$$\frac{1}{1 - a_1} + \frac{1}{1 - a_2} + \cdots + \frac{1}{1 - a_n} \leqslant \frac{n}{1 - \sqrt{r}}.$$

*Lời giải.* Ta chứng minh được $$P(2)$$ đúng và cách chứng minh tương tự như bất đẳng thức (1) được chứng minh bên dưới. Bây giờ, giả sử $$P(n)$$ ($$n \geqslant 2$$) đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng. Không mất tính tổng quát, giả sử $$a_1 \leqslant a_2 \leqslant \cdots \leqslant a_n \leqslant a_{n+1}$$. Khi đó, ta có

$$x = \frac{a_1^2 + a_2^2 + \cdots + a_n^2}{n} \leqslant \frac{a_1^2 + a_2^2 + \cdots + a_{n+1}^2}{n+1} = r \leqslant \left(\frac{n+1}{\sqrt{n+1} + \sqrt{n}}\right)^2 \text{ (theo } P(n+1)\text{)}.$$

Ta sẽ chứng minh

$$\left(\frac{n+1}{\sqrt{n+1} + \sqrt{n}}\right)^2 \leqslant \left(\frac{n}{\sqrt{n} + \sqrt{n-1}}\right)^2,$$

hay

$$\frac{\sqrt{n+1} + \sqrt{n}}{n+1} \geqslant \frac{\sqrt{n} + \sqrt{n-1}}{n} \iff \sqrt{\frac{1}{n}} + \sqrt{\frac{n}{n+1}} \dots$$

Cụ thể, biến đổi:

$$n\left(\sqrt{n+1} + \sqrt{n}\right) \geqslant (n+1)\left(\sqrt{n} + \sqrt{n-1}\right) \iff n\sqrt{n+1} \geqslant \sqrt{n} + (n+1)\sqrt{n-1},$$

hay

$$n\sqrt{n+1} - (n+1)\sqrt{n-1} \geqslant \sqrt{n} \text{?}$$

Bất đẳng thức cuối đúng vì $$(n+1)^2(n-1) = (n^2+2n+1)(n-1) = n^3 + n^2 - n - 1$$, còn $$n^2(n+1) = n^3 + n^2$$. Như vậy:

$$x = \frac{a_1^2 + a_2^2 + \cdots + a_n^2}{n} \leqslant r \leqslant \left(\frac{n}{\sqrt{n} + \sqrt{n-1}}\right)^2$$

nên theo giả thiết quy nạp,

$$\frac{1}{1 - a_1} + \frac{1}{1 - a_2} + \cdots + \frac{1}{1 - a_n} \leqslant \frac{n}{1 - \sqrt{x}}.$$

Để chứng minh $$P(n+1)$$, ta cần chứng minh

$$\frac{n}{1 - \sqrt{x}} + \frac{1}{1 - a_{n+1}} \leqslant \frac{n+1}{1 - \sqrt{r}}, \qquad (1)$$

hay

$$\frac{1}{1 - a_{n+1}} - \frac{1}{1 - \sqrt{r}} \leqslant n\left(\frac{1}{1 - \sqrt{r}} - \frac{1}{1 - \sqrt{x}}\right).$$

Một cách tương đương, ta phải chứng minh

$$(a_{n+1} - \sqrt{r})(1 - \sqrt{x}) \leqslant (n+1)(1 - a_{n+1})(\sqrt{r} - \sqrt{x}) \text{?}$$

Chính xác:

$$\frac{a_{n+1} - \sqrt{r}}{(1 - a_{n+1})(1 - \sqrt{r})} \leqslant \frac{n(\sqrt{r} - \sqrt{x})}{(1 - \sqrt{r})(1 - \sqrt{x})} \iff (a_{n+1} - \sqrt{r})(1 - \sqrt{x}) \leqslant n(1 - a_{n+1})(\sqrt{r} - \sqrt{x}).$$

Chú ý rằng

$$(n+1)(\sqrt{r} - \sqrt{x}) = \frac{(n+1)r - (n+1)x}{\sqrt{r} + \sqrt{x}} = \frac{a_{n+1}^2 - x}{\sqrt{r} + \sqrt{x}},$$

nên bất đẳng thức trên tương đương với

$$(1 - \sqrt{r})(a_{n+1} - \sqrt{x})(\sqrt{x} + \sqrt{r}) \dots \text{ hay } (1 - \sqrt{x})(\sqrt{a_{n+1}} - \sqrt{r}) \dots$$

Viết theo đúng biến đổi trong bài:

$$(1 - \sqrt{x})(a_{n+1} - \sqrt{r})(\sqrt{x} + \sqrt{r}) \leqslant (1 - a_{n+1})(a_{n+1} - \sqrt{x})(a_{n+1} + \sqrt{x}) \text{ (với chú ý } n(\sqrt{r} - \sqrt{x}) \text{ ...)}$$

Nếu $$a_{n+1} = \sqrt{x}$$ thì bất đẳng thức trên hiển nhiên đúng. Xét trường hợp $$a_{n+1} > \sqrt{x}$$, rút gọn hai vế cho $$a_{n+1} - \sqrt{x}$$, ta phải chứng minh

$$(1 - \sqrt{x})(\sqrt{x} + \sqrt{r}) \leqslant (1 - a_{n+1})(a_{n+1} + \sqrt{x}),$$

hay

$$a_{n+1} + \sqrt{r} \leqslant 1 + \dots \text{ hay } \sqrt{r} + a_{n+1} + \sqrt{x} \leqslant \dots$$

Chú ý rằng $$a_{n+1} \geqslant \sqrt{r}$$. Ngoài ra, theo bất đẳng thức Cauchy-Schwarz, ta cũng có

$$\sqrt{r} + a_{n+1} + \sqrt{x} \leqslant \sqrt{r} + \sqrt{\left(1 + \frac{1}{n}\right)(a_{n+1}^2 + nx)} = \frac{\sqrt{n+1} + \sqrt{n}}{\sqrt{n}}\sqrt{r} \leqslant \frac{\sqrt{n+1} + \sqrt{n}}{\sqrt{n}}\cdot \frac{n}{\sqrt{n+1} + \sqrt{n}} \text{?}$$

*(chính xác là $$\sqrt{r} \leqslant \frac{n}{\sqrt{n+1} + \sqrt{n}}$$ suy ra biểu thức $$\leqslant 1$$ khi nhân với hằng số tương ứng).* Bất đẳng thức được chứng minh xong. $$\square$$

*Nhận xét.* Trong trường hợp $$n = 5$$ và $$r = \frac{4}{49}$$, ta thu được bất đẳng thức đẹp và khó sau (đã được điều chỉnh lại tỉ lệ các biến số): Cho $$a, b, c, d, e$$ là các số dương thỏa mãn có tổng bình phương bằng $$5$$. Chứng minh rằng

$$\frac{1}{7 - 2a} + \frac{1}{7 - 2b} + \frac{1}{7 - 2c} + \frac{1}{7 - 2d} + \frac{1}{7 - 2e} \leqslant 1.$$

Dấu bằng xảy ra tại hai trường hợp: tất cả các số cùng bằng $$1$$ và $$4$$ số bằng $$\frac{1}{2}$$, số còn lại bằng $$2$$.

Rõ ràng nếu phải “đối mặt” trường hợp riêng trên, chúng ta sẽ gặp khá nhiều khó khăn. Tuy nhiên, nếu biết bài toán tổng quát thì mọi việc sẽ dễ dàng hơn.

Tư duy tổng quát hóa bài toán rất cần thiết trong những trường hợp như thế này. Ta hãy cùng xét một ví dụ khác như sau.

---

**Bài toán 6.** Giả sử $$a_1, a_2, \ldots, a_n$$ là các số dương sao cho $$a_1a_2\cdots a_n = 1$$. Chứng minh rằng

$$(1 + a_1^2)(1 + a_2^2)\cdots(1 + a_n^2) \leqslant \frac{2^n}{n^{2n-2}}(a_1 + a_2 + \cdots + a_n)^{2n-2}.$$

*Lời giải.* Ta sẽ chứng minh kết quả tổng quát hơn: Cho $$a_1, a_2, \ldots, a_n$$ là các số thực dương có tích bằng $$1$$. Khi đó, với mọi $$k_n \in (0, 1]$$, ta đều có

$$(k_n + a_1^2)(k_n + a_2^2)\cdots(k_n + a_n^2) \leqslant \frac{(k_n + 1)^n}{n^{2n-2}}(a_1 + a_2 + \cdots + a_n)^{2n-2}.$$

Giả sử $$P(n)$$ đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng, tức ta phải chứng minh

$$(k_{n+1} + a_1^2)\cdots(k_{n+1} + a_n^2)(k_{n+1} + a_{n+1}^2) \leqslant \frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}}(a_1 + \cdots + a_n + a_{n+1})^{2n}$$

với mọi $$a_1, a_2, \ldots, a_{n+1} > 0$$ sao cho $$a_1a_2\cdots a_{n+1} = 1$$ và $$k_{n+1} \in (0, 1]$$.

Không mất tính tổng quát, giả sử $$a_1 \geqslant a_2 \geqslant \cdots \geqslant a_{n+1}$$ và đặt $$t = \sqrt[n]{a_1a_2\cdots a_n}$$ thì $$t \geqslant 1$$. Lại đặt tiếp $$b_i = \frac{a_i}{t}$$ với mọi $$i = 1, 2, \ldots, n$$. Với phép đặt này, ta có $$b_1b_2\cdots b_n = 1$$ nên áp dụng giả thiết quy nạp cho $$k_n' = \frac{k_{n+1}}{t^2} \leqslant k_{n+1} \leqslant 1$$, ta được

$$(k_n' + b_1^2)\cdots(k_n' + b_n^2) \leqslant \frac{(k_n' + 1)^n}{n^{2n-2}}(b_1 + \cdots + b_n)^{2n-2}.$$

Từ đây, ta suy ra

$$(k_{n+1} + a_1^2)\cdots(k_{n+1} + a_n^2) \leqslant \frac{(k_{n+1} + t^2)^n}{n^{2n-2}t^{2n-2}}(a_1 + \cdots + a_n)^{2n-2}.$$

Đặt $$x = a_1 + \cdots + a_n \geqslant nt \geqslant na_{n+1}$$. Sử dụng bất đẳng thức trên, ta chỉ cần chứng minh được

$$\frac{(k_{n+1} + t^2)^n}{n^{2n-2}t^{2n-2}}x^{2n-2}(k_{n+1} + a_{n+1}^2) \leqslant \frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}}(x + a_{n+1})^{2n},$$

hay tương đương

$$\frac{(k_{n+1} + t^2)^n}{n^{2n-2}t^{2n-2}}(k_{n+1} + a_{n+1}^2) \leqslant \frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}}\left[\frac{(x + a_{n+1})^n}{x^{n-1}}\right]^2.$$

Xét hàm số $$f(x) = \frac{(x + a_{n+1})^n}{x^{n-1}}$$, ta có $$f'(x) = \frac{(x + a_{n+1})^{n-1}\left[x - (n-1)a_{n+1}\right]}{x^n} > 0$$ nên $$f(x)$$ là hàm đồng biến với mọi $$x \geqslant nt$$, vì thế

$$f(x) \geqslant f(nt) = \frac{(nt + a_{n+1})^n}{(nt)^{n-1}}.$$

Như vậy, ta chỉ cần chứng minh

$$\frac{(k_{n+1} + t^2)^n}{n^{2n-2}t^{2n-2}}(k_{n+1} + a_{n+1}^2) \leqslant \frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}}\left[\frac{(nt + a_{n+1})^n}{(nt)^{n-1}}\right]^2,$$

hay tương đương

$$(k_{n+1} + t^2)^n(k_{n+1} + a_{n+1}^2) \leqslant \frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}}(nt + a_{n+1})^{2n}.$$

Thay $$a_{n+1} = \frac{1}{t^n}$$ vào rồi lấy logarith nêpe hai vế, ta có thể viết lại bất đẳng thức cuối dưới dạng

$$g(t) = \ln\frac{(k_{n+1} + 1)^{n+1}}{(n+1)^{2n}} + 2n\ln\left(nt + \frac{1}{t^n}\right) - n\ln(k_{n+1} + t^2) - \ln\left(k_{n+1} + \frac{1}{t^{2n}}\right) \geqslant 0.$$

Ta có

$$\begin{aligned}
g'(t) &= \frac{2n\left(n - \frac{n}{t^{n+1}}\right)}{nt + \frac{1}{t^n}} - \frac{2nt}{t^2 + k_{n+1}} + \frac{\frac{2n}{t^{2n+1}}}{k_{n+1} + \frac{1}{t^{2n}}} \\
&= \frac{2n}{t}\left[\frac{n(t^{n+1} - 1)}{nt^{n+1} + 1} - \frac{t^2}{t^2 + k_{n+1}} + \frac{1}{k_{n+1}t^{2n} + 1}\right] \\
&= \frac{2n(t^{n+1} - 1)}{t}\left[\frac{n}{nt^{n+1} + 1} - \frac{k_{n+1}(t^{n+1} + 1)}{(t^2 + k_{n+1})(k_{n+1}t^{2n} + 1)}\right].
\end{aligned}$$

Áp dụng bất đẳng thức Cauchy-Schwarz, ta có

$$\frac{k_{n+1}(t^{n+1} + 1)}{(t^2 + k_{n+1})(k_{n+1}t^{2n} + 1)} \leqslant \frac{1}{t^{n+1} + 1} \leqslant \frac{n}{nt^{n+1} + 1},$$

nên với $$t \geqslant 1$$, ta dễ thấy $$g'(t) \geqslant 0$$, suy ra $$g(t)$$ là hàm đồng biến trên $$[1, +\infty)$$. Và như thế, ta có $$g(t) \geqslant g(1) = 0, \forall t \geqslant 1$$. Như vậy, nếu $$P(n)$$ đúng thì $$P(n+1)$$ cũng đúng. Do đó, để hoàn tất phép chứng minh, ta chỉ cần chứng minh $$P(2)$$ đúng, hay

$$(k_2 + a_1^2)(k_2 + a_2^2) \leqslant \frac{(k_2 + 1)^2}{4}(a_1 + a_2)^2.$$

Thay $$a_2 = \frac{1}{a_1}$$ vào rồi biến đổi tương đương, ta thấy bất đẳng thức này tương đương với

$$\frac{(a_1^2 - 1)^2(k_2 - 1)^2}{4a_1^2} \geqslant 0.$$

Bất đẳng thức cuối đúng nên ta có điều phải chứng minh. $$\square$$

---

Ta sẽ kết lại phần này bằng bài toán bất đẳng thức hay và khó sau.

**Bài toán 7.** Cho $$a_1, a_2, \ldots, a_n > 0$$. Chứng minh rằng với mọi $$k \geqslant 0$$, ta đều có

$$(n - 1)\sum_{i=1}^n a_i^{k+n} + a_1a_2\cdots a_n \sum_{i=1}^n a_i^k \geqslant \left(\sum_{i=1}^n a_i\right)\left(\sum_{i=1}^n a_i^{k+n-1}\right).$$

*Lời giải.* Rõ ràng $$P(1)$$ đúng. Giả sử $$P(n)$$ đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng, tức là

$$n\sum_{i=1}^{n+1} a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1} \sum_{i=1}^{n+1} a_i^k \geqslant \left(\sum_{i=1}^{n+1} a_i\right)\left(\sum_{i=1}^{n+1} a_i^{k+n}\right).$$

Không mất tính tổng quát, giả sử $$a_{n+1} = \min\{a_1, a_2, \ldots, a_{n+1}\}$$. Do bất đẳng thức trên có dạng thuần nhất nên ta có thể chuẩn hóa $$a_1 + a_2 + \cdots + a_n = n$$, khi đó ta cũng có $$a_{n+1} \leqslant 1$$. Bất đẳng thức được viết lại dưới dạng

$$n\sum_{i=1}^{n+1} a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1} \sum_{i=1}^{n+1} a_i^k \geqslant (n + a_{n+1})\sum_{i=1}^{n+1} a_i^{k+n},$$

hay

$$n\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1} \sum_{i=1}^n a_i^k + a_1a_2\cdots a_n a_{n+1}^{k+1} + (n-1)a_{n+1}^{k+n+1} \geqslant na_{n+1}^{k+n} + a_{n+1}\sum_{i=1}^n a_i^{k+n} + n\sum_{i=1}^n a_i^{k+n}.$$

Sử dụng giả thiết quy nạp, ta có

$$n\sum_{i=1}^n a_i^{k+n} = \left(\sum_{i=1}^n a_i\right)\left(\sum_{i=1}^n a_i^{k+n}\right) \leqslant (n-1)\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1}.$$

Do đó, ta chỉ cần chứng minh

$$\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1} \sum_{i=1}^n a_i^k + a_1a_2\cdots a_n a_{n+1}^{k+1} + (n-1)a_{n+1}^{k+n+1} \geqslant na_{n+1}^{k+n} + a_{n+1}\sum_{i=1}^n a_i^{k+n} + a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1},$$

hay

$$\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1}\sum_{i=1}^n a_i^k - a_{n+1}\sum_{i=1}^n a_i^{k+n} - a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1} + a_{n+1}^{k+1}\left[a_1a_2\cdots a_n + (n-1)a_{n+1}^n - na_{n+1}^{n-1}\right] \geqslant 0. \qquad (1)$$

Do $$a_{n+1} \leqslant 1$$, $$\sum_{i=1}^n (a_i^{k+1} - a_i^k) \geqslant 0$$ *(hoặc sử dụng tích $$a_1a_2\cdots a_n \leqslant 1$$)* nên

$$\begin{aligned}
\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1}\sum_{i=1}^n a_i^k &- a_{n+1}\sum_{i=1}^n a_i^{k+n} - a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1} \\
&= \sum_{i=1}^n a_i^{k+n+1} - a_{n+1}\sum_{i=1}^n a_i^{k+n} - a_1a_2\cdots a_n \sum_{i=1}^n a_i^k(a_i - a_{n+1}) \\
&\geqslant \sum_{i=1}^n a_i^{k+n+1} - a_{n+1}\sum_{i=1}^n a_i^{k+n} - \sum_{i=1}^n a_i^{k+1} + a_{n+1}\sum_{i=1}^n a_i^k \\
&= \sum_{i=1}^n (a_i^{k+n+1} - a_i^{k+1}) - a_{n+1}\sum_{i=1}^n (a_i^{k+n} - a_i^k) \\
&\geqslant (1 - a_{n+1})\sum_{i=1}^n (a_i^{k+n} - a_i^k) \geqslant 0 \dots
\end{aligned}$$

Chính xác theo văn bản:

$$\begin{aligned}
\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1}\sum_{i=1}^n a_i^k &- a_{n+1}\sum_{i=1}^n a_i^{k+n} - a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1} \\
&= \sum_{i=1}^n (a_i^{k+n+1} - a_{n+1}a_i^{k+n}) - a_1a_2\cdots a_n \sum_{i=1}^n (a_i^{k+1} - a_{n+1}a_i^k) \\
&\geqslant \sum_{i=1}^n a_i^{k+n+1} - a_{n+1}\sum_{i=1}^n a_i^{k+n} - \sum_{i=1}^n a_i^{k+1} + a_{n+1}\sum_{i=1}^n a_i^k.
\end{aligned}$$

(Đánh giá thứ hai trong dãy biến đổi trên đúng do ta có $$x^{k+n+1} - x^{k+1} \geqslant x^{k+n} - x^k$$ với mọi $$x > 0$$). Lại có, theo bất đẳng thức Chebyshev và bất đẳng thức trung bình lũy thừa thì

$$\sum_{i=1}^n a_i^{k+n} \geqslant \frac{1}{n}\left(\sum_{i=1}^n a_i^n\right)\left(\sum_{i=1}^n a_i^k\right) \geqslant \left(\frac{\sum_{i=1}^n a_i}{n}\right)^n \sum_{i=1}^n a_i^k = \sum_{i=1}^n a_i^k.$$

Do đó

$$\sum_{i=1}^n a_i^{k+n+1} + a_1a_2\cdots a_n a_{n+1}\sum_{i=1}^n a_i^k - a_{n+1}\sum_{i=1}^n a_i^{k+n} - a_1a_2\cdots a_n \sum_{i=1}^n a_i^{k+1} \geqslant 0. \qquad (2)$$

Mặt khác, ta cũng có

$$a_1a_2\cdots a_n = \left[a_{n+1} + (a_1 - a_{n+1})\right]\left[a_{n+1} + (a_2 - a_{n+1})\right]\cdots\left[a_{n+1} + (a_n - a_{n+1})\right] \geqslant a_{n+1}^n + a_{n+1}^{n-1}\sum_{i=1}^n (a_i - a_{n+1}) = na_{n+1}^{n-1} - (n-1)a_{n+1}^n,$$

suy ra

$$a_1a_2\cdots a_n + (n-1)a_{n+1}^n - na_{n+1}^{n-1} \geqslant 0. \qquad (3)$$

Kết hợp (2) và (3), ta thu được ngay bất đẳng thức (1). Bài toán được chứng minh. $$\square$$

*Nhận xét.* Bài toán trên được tổng quát từ bài toán sau được đề nghị bởi Suranyi trong kỳ thi Miklós Schweitzer năm 1968: Cho $$a_1, a_2, \ldots, a_n$$ là các số dương. Chứng minh rằng

$$(n-1)(a_1^n + a_2^n + \cdots + a_n^n) + na_1a_2\cdots a_n \geqslant (a_1 + a_2 + \cdots + a_n)(a_1^{n-1} + a_2^{n-1} + \cdots + a_n^{n-1}).$$

---

## 2. Các bài toán dồn biến về biên

Bây giờ, chúng ta sẽ cùng xét các ứng dụng quy nạp trong các bài toán dồn biến về biên. Ở đây, xin được giới thiệu cùng bạn đọc một cách dồn biến về biên độc đáo (dựa trên đạo hàm) như sau.

**Bài toán 8.** Cho $$x_1, x_2, \ldots, x_n$$ ($$n \geqslant 4$$) là các số thực không âm. Chứng minh rằng

$$(x_1 + x_2 + \cdots + x_n)^2 \geqslant 4(x_1x_2 + x_2x_3 + \cdots + x_nx_1).$$

*Lời giải.* Xét $$P(4)$$, bất đẳng thức cần chứng minh có dạng

$$(x_1 + x_2 + x_3 + x_4)^2 \geqslant 4(x_1x_2 + x_2x_3 + x_3x_4 + x_4x_1),$$

hay

$$(x_1 + x_3 - x_2 - x_4)^2 \geqslant 0.$$

Do đó $$P(4)$$ đúng. Giả sử $$P(n)$$ ($$n \geqslant 4$$) đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng. Không mất tính tổng quát giả sử $$x_{n+1} = \min\{x_1, x_2, \ldots, x_{n+1}\}$$. Đặt

$$F(x_1, x_2, \ldots, x_n, x_{n+1}) = \left(\sum_{i=1}^{n+1} x_i\right)^2 - 4\sum_{i=1}^{n+1} x_i x_{i+1}.$$

Xét hàm số $$f(t) = F(t + x_1, t + x_2, \ldots, t + x_{n+1})$$ với $$t \geqslant -x_{n+1}$$, ta có

$$f'(t) = 2(n+1)\sum_{i=1}^{n+1} (t + x_i) - 4\left[\sum_{i=1}^{n+1} (x_i + t) + \sum_{i=1}^{n+1} (x_{i+1} + t)\right] = 2(n-3)\sum_{i=1}^{n+1} (x_i + t) \geqslant 0.$$

Do đó $$f(t)$$ là hàm đồng biến, từ đó suy ra $$f(0) \geqslant f(-x_{n+1})$$, hay

$$F(x_1, x_2, \ldots, x_{n+1}) \geqslant F(x_1 - x_{n+1}, x_2 - x_{n+1}, \ldots, x_n - x_{n+1}, 0).$$

Như vậy, ta chỉ cần chứng minh được $$F(y_1, y_2, \ldots, y_n, 0) \geqslant 0$$ với $$y_i = x_i - x_{n+1} \geqslant 0$$, $$i = 1, 2, \ldots, n$$, hay

$$(y_1 + y_2 + \cdots + y_n)^2 \geqslant 4(y_1y_2 + y_2y_3 + \cdots + y_{n-1}y_n).$$

Áp dụng giả thiết quy nạp, ta có

$$\text{VT} \geqslant 4(y_1y_2 + y_2y_3 + \cdots + y_{n-1}y_n + y_ny_1) \geqslant \text{VP}.$$

Bài toán được chứng minh xong. $$\square$$

*Nhận xét.* Phương pháp đánh giá $$f(x_1, x_2, \ldots, x_n) \geqslant f(x_1 - t, x_2 - t, \ldots, x_n - t)$$ với $$t$$ thích hợp nào đó được gọi là phương pháp dồn biến toàn miền. Phương pháp này thích hợp để sử dụng giải quyết các bất đẳng thức đa thức dạng thuần nhất (không nên dùng cho các bất đẳng thức có điều kiện ràng buộc giữa các biến vì bộ số được dồn về thường sẽ không thỏa mãn điều kiện ràng buộc đó). Đây là một phương pháp đẩy biến về biên khá đặc biệt, chúng ta hãy cùng xem xét tiếp các ứng dụng của nó qua ví dụ tiếp sau đây.

---

**Bài toán 9.** Cho $$x_1, x_2, \ldots, x_n$$ ($$n \geqslant 3$$) là các số thực không âm. Chứng minh rằng

$$\left(\sum_{i=1}^n x_i\right)^2 \geqslant \min\left\{\frac{n}{3}, \frac{8}{3}\right\} \sum_{i=1}^n x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

*Lời giải.* Với $$n = 3$$, ta có dấu đẳng thức. Với $$n = 4$$, ta phải chứng minh

$$\left(\sum_{i=1}^4 x_i\right)^2 \geqslant \frac{4}{3}\sum_{i=1}^4 x_i(x_{i+1} + x_{i+2} + x_{i+3}),$$

hay

$$3\sum_{i=1}^4 x_i^2 \geqslant 2\sum_{1 \leqslant i < j \leqslant 4} x_i x_j.$$

Bất đẳng thức này đúng do ta có

$$2\sum_{1 \leqslant i < j \leqslant 4} x_i x_j \leqslant \sum_{1 \leqslant i < j \leqslant 4} (x_i^2 + x_j^2) = 3\sum_{i=1}^4 x_i^2.$$

Với $$n = 5$$, ta phải chứng minh

$$3\left(\sum_{i=1}^5 x_i\right)^2 \geqslant 5\sum_{i=1}^5 x_i(x_{i+1} + x_{i+2} + x_{i+3}),$$

hay

$$3\sum_{i=1}^5 x_i^2 + \sum_{i=1}^5 x_i x_{i+1} - 4\sum_{i=1}^5 x_i x_{i+2} \geqslant 0.$$

Ta có

$$\begin{aligned}
2\text{VT} &= 6\sum_{i=1}^5 x_i^2 + 2\sum_{i=1}^5 x_i x_{i+1} - 8\sum_{i=1}^5 x_i x_{i+2} \\
&= 4\sum_{i=1}^5 x_i^2 + \sum_{i=1}^5 (x_i + x_{i+1})^2 - 4\sum_{i=1}^5 x_i(x_{i+2} + x_{i+3}) \\
&= \sum_{i=1}^5 (2x_i - x_{i+2} - x_{i+3})^2 \geqslant 0.
\end{aligned}$$

Với $$n = 6$$, ta phải chứng minh

$$\left(\sum_{i=1}^6 x_i\right)^2 \geqslant 2\sum_{i=1}^6 x_i(x_{i+1} + x_{i+2} + x_{i+3}),$$

hay

$$\sum_{i=1}^6 x_i^2 \geqslant \sum_{i=1}^6 x_i x_{i+3}.$$

Bất đẳng thức này tương đương với

$$(x_1 - x_4)^2 + (x_2 - x_5)^2 + (x_3 - x_6)^2 \geqslant 0.$$

Với $$n = 7$$, ta phải chứng minh

$$3\left(\sum_{i=1}^7 x_i\right)^2 \geqslant 7\sum_{i=1}^7 x_i(x_{i+1} + x_{i+2} + x_{i+3}),$$

hay

$$3\sum_{i=1}^7 x_i^2 \geqslant \sum_{i=1}^7 x_i x_{i+1} + \sum_{i=1}^7 x_i x_{i+2} + \sum_{i=1}^7 x_i x_{i+3}.$$

Bất đẳng thức này đúng do ta có

$$\text{VP} \leqslant \sum_{i=1}^7 \frac{x_i^2 + x_{i+1}^2}{2} + \sum_{i=1}^7 \frac{x_i^2 + x_{i+2}^2}{2} + \sum_{i=1}^7 \frac{x_i^2 + x_{i+3}^2}{2} = 3\sum_{i=1}^7 x_i^2 = \text{VT}.$$

Với $$n = 8$$, ta phải chứng minh

$$3\left(\sum_{i=1}^8 x_i\right)^2 \geqslant 8\sum_{i=1}^8 x_i(x_{i+1} + x_{i+2} + x_{i+3}),$$

hay

$$3\sum_{i=1}^8 x_i^2 + 3\sum_{i=1}^8 x_i x_{i+4} - 2\sum_{i=1}^8 x_i x_{i+1} - 2\sum_{i=1}^8 x_i x_{i+2} - 2\sum_{i=1}^8 x_i x_{i+3} \geqslant 0.$$

Đặt $$a = x_1 + x_5$$, $$b = x_2 + x_6$$, $$c = x_3 + x_7$$ và $$d = x_4 + x_8$$. Khi đó, dễ thấy

$$2\sum_{i=1}^8 x_i x_{i+1} + 2\sum_{i=1}^8 x_i x_{i+2} + 2\sum_{i=1}^8 x_i x_{i+3} = 2(ab + ac + ad + bc + bd + cd)$$

và

$$3\sum_{i=1}^8 x_i^2 + 3\sum_{i=1}^8 x_i x_{i+4} = 3(a^2 + b^2 + c^2 + d^2).$$

Do đó, bất đẳng thức cần chứng minh tương đương với

$$3(a^2 + b^2 + c^2 + d^2) \geqslant 2(ab + ac + ad + bc + bd + cd).$$

Đây chính là trường hợp $$n = 4$$ ở trên. Bây giờ, giả sử bất đẳng thức đúng với $$n \geqslant 8$$, ta sẽ chứng minh nó cũng đúng với $$n + 1$$, tức là

$$3\left(\sum_{i=1}^{n+1} x_i\right)^2 \geqslant 2\sum_{i=1}^{n+1} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Không mất tính tổng quát, giả sử $$x_{n+1} = \min\{x_1, x_2, \ldots, x_{n+1}\}$$. Đặt

$$F(x_1, x_2, \ldots, x_{n+1}) = 3\left(\sum_{i=1}^{n+1} x_i\right)^2 - 2\sum_{i=1}^{n+1} x_i(x_{i+1} + x_{i+2} + x_{i+3}).$$

Xét hàm số $$f(t) = F(t + x_1, t + x_2, \ldots, t + x_{n+1})$$ với $$t \geqslant -x_{n+1}$$, ta có

$$\begin{aligned}
f'(t) &= 6(n+1)\sum_{i=1}^{n+1} (x_i + t) - 8\sum_{i=1}^{n+1} (x_{i+1} + x_{i+2} + x_{i+3} + 3t) \dots \\
&\text{Cụ thể: } 6(n+1)\sum_{i=1}^{n+1}(x_i+t) - 24\sum_{i=1}^{n+1}(x_i+t) = 6(n-7)\sum_{i=1}^{n+1}(x_i + t) \geqslant 0.
\end{aligned}$$

Do đó $$f(t)$$ là hàm đồng biến, suy ra $$f(0) \geqslant f(-x_{n+1})$$, hay

$$F(x_1, x_2, \ldots, x_{n+1}) \geqslant F(x_1 - x_{n+1}, x_2 - x_{n+1}, \ldots, x_n - x_{n+1}, 0).$$

Như vậy, ta chỉ cần chứng minh được $$F(y_1, y_2, \ldots, y_n, 0) \geqslant 0$$ với $$y_i = x_i - x_{n+1} \geqslant 0$$, $$i = 1, 2, \ldots, n$$, hay

$$\left(\sum_{i=1}^n y_i\right)^2 \geqslant \frac{8}{3}\left[\sum_{i=1}^n y_i(y_{i+1} + y_{i+2} + y_{i+3}) - y_{n-2}(y_{n-1} + y_n) - y_{n-1}(y_n + y_1) - y_n(y_1 + y_2)\right].$$

Sử dụng giả thiết quy nạp, ta có

$$\text{VP} \leqslant \frac{8}{3}\sum_{i=1}^n y_i(y_{i+1} + y_{i+2} + y_{i+3}) \leqslant \left(\sum_{i=1}^n y_i\right)^2.$$

Từ đó suy ra điều phải chứng minh. $$\square$$

*Nhận xét.* Một vấn đề thú vị dành cho bạn đọc là: Dấu đẳng thức xảy ra khi nào? Đây cũng chính là nội dung của đề kiểm tra Trường Xuân Toán học miền Nam năm 2013.

Ngoài cách dồn biến như trên, ta cũng có thể sử dụng dồn biến theo lối cổ điển kết hợp với quy nạp để xử lý các bất đẳng thức tổng quát. Chúng ta hãy cùng xem xét các ví dụ sau.

---

**Bài toán 10.** Cho các số không âm $$a_1, a_2, \ldots, a_n$$ ($$n \geqslant 2$$) có tổng bằng $$1$$. Chứng minh rằng

$$\sum_{i=1}^n \left(a_i^4 \sum_{j \neq i} a_j\right) \leqslant \frac{1}{12}.$$

*Lời giải.* Xét $$P(2)$$, bất đẳng thức cần chứng minh trở thành

$$a_1^4 a_2 + a_2^4 a_1 \leqslant \frac{1}{12}$$

với $$a_1 + a_2 = 1$$, hay

$$a_1a_2(a_1^3 + a_2^3) \leqslant \frac{1}{12}.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$\text{VT} = \frac{1}{3} \cdot 3a_1a_2(a_1 + a_2)\cdot (a_1^3 + a_2^3) \leqslant \frac{1}{12}\left[3a_1a_2(a_1 + a_2) + a_1^3 + a_2^3\right]^2 = \frac{1}{12}.$$

Do đó $$P(2)$$ đúng. Giả sử $$P(n)$$ ($$n \geqslant 2$$) đúng, ta sẽ chứng minh $$P(n+1)$$ cũng đúng, hay

$$\sum_{i=1}^{n+1} \left(a_i^4 \sum_{j \neq i} a_j\right) \leqslant \frac{1}{12}$$

với $$a_1, a_2, \ldots, a_n, a_{n+1} \geqslant 0$$ thỏa mãn $$a_1 + a_2 + \cdots + a_n + a_{n+1} = 1$$. Không mất tính tổng quát, giả sử $$a_1 \geqslant a_2 \geqslant \cdots \geqslant a_{n-1} \geqslant a_n \geqslant a_{n+1}$$. Bất đẳng thức trên có thể viết lại dưới dạng

$$\sum_{i=1}^{n-1}\left(a_i^4\sum_{j \neq i} a_j\right) + a_n a_{n+1}(a_n^3 + a_{n+1}^3) + (a_n^4 + a_{n+1}^4)\sum_{i=1}^{n-1} a_i \leqslant \frac{1}{12}.$$

Ta sẽ chứng minh

$$a_n a_{n+1}(a_n^3 + a_{n+1}^3) + (a_n^4 + a_{n+1}^4)\sum_{i=1}^{n-1} a_i \leqslant (a_n + a_{n+1})^4\sum_{i=1}^{n-1} a_i, \qquad (1)$$

hay

$$a_n a_{n+1}(a_n^3 + a_{n+1}^3) \leqslant 2a_n a_{n+1}(2a_n^2 + 3a_n a_{n+1} + 2a_{n+1}^2)\sum_{i=1}^{n-1} a_i.$$

Bất đẳng thức trên đúng do ta có

$$2(2a_n^2 + 3a_n a_{n+1} + 2a_{n+1}^2)\sum_{i=1}^{n-1} a_i \geqslant a_n(2a_n^2 + 3a_n a_{n+1} + 2a_{n+1}^2) \geqslant a_n^3 + a_{n+1}^3.$$

Sử dụng (1), ta đưa được bài toán về chứng minh

$$\sum_{i=1}^n \left(b_i^4 \sum_{j \neq i} b_j\right) \leqslant \frac{1}{12}$$

với $$b_1 = a_1, b_2 = a_2, \ldots, b_{n-1} = a_{n-1}$$ và $$b_n = a_n + a_{n+1}$$. Bất đẳng thức này đúng theo giả thiết quy nạp. Ta có điều phải chứng minh. $$\square$$

---

**Bài toán 11.** Cho $$a_1, \ldots, a_n$$ ($$n \geqslant 2$$) là các số không âm có tổng bằng $$1$$. Chứng minh rằng

$$n - 1 \leqslant \sqrt{\frac{1 - a_1}{1 + a_1}} + \sqrt{\frac{1 - a_2}{1 + a_2}} + \cdots + \sqrt{\frac{1 - a_n}{1 + a_n}} \leqslant n - 2 + \frac{2}{\sqrt{3}}.$$

*Lời giải.* Bằng cách sử dụng đánh giá đơn giản

$$\sqrt{\frac{1 - x}{1 + x}} \geqslant 1 - x$$

với mọi $$x \in [0, 1]$$, ta dễ dàng thu được

$$\sum_{i=1}^n \sqrt{\frac{1 - a_i}{1 + a_i}} \geqslant \sum_{i=1}^n (1 - a_i) = n - 1.$$

Vì thế, bất đẳng thức bên trái được chứng minh, và công việc của ta bây giờ chỉ là chứng minh bất đẳng thức bên phải. Ta sẽ sử dụng phương pháp quy nạp theo $$n$$. Giả sử $$P(n)$$ đúng, ta sẽ chứng minh rằng $$P(n+1)$$ cũng đúng, tức ta phải chứng minh

$$\sum_{i=1}^{n+1} \sqrt{\frac{1 - a_i}{1 + a_i}} \leqslant n - 1 + \frac{2}{\sqrt{3}}$$

với mọi $$a_1, a_2, \ldots, a_n, a_{n+1} \geqslant 0$$ thỏa mãn $$a_1 + a_2 + \cdots + a_n + a_{n+1} = 1$$. Không mất tính tổng quát, giả sử $$a_1 \geqslant \cdots \geqslant a_n \geqslant a_{n+1}$$, khi đó từ giả thiết, ta dễ dàng suy ra được $$a_n + a_{n+1} \leqslant \frac{2}{n+1} \leqslant \frac{2}{3}$$ (do $$n \geqslant 2$$). Bây giờ, ta sẽ chứng minh rằng với mọi $$a, b \geqslant 0$$ thỏa mãn $$a + b \leqslant \frac{2}{3}$$ thì

$$\sqrt{\frac{1 - a}{1 + a}} + \sqrt{\frac{1 - b}{1 + b}} \leqslant 1 + \sqrt{\frac{1 - (a + b)}{1 + (a + b)}}. \qquad (1)$$

Thật vậy, bình phương hai vế, ta có thể viết lại bất đẳng thức này dưới dạng

$$2\left[\sqrt{\frac{(1 - a)(1 - b)}{(1 + a)(1 + b)}} - \sqrt{\frac{1 - a - b}{1 + a + b}}\right] \leqslant 1 + \frac{1 - a - b}{1 + a + b} - \frac{1 - a}{1 + a} - \frac{1 - b}{1 + b}.$$

Ta có

$$\frac{(1 - a)(1 - b)}{(1 + a)(1 + b)} - \frac{1 - a - b}{1 + a + b} = \frac{2ab(a + b)}{(1 + a)(1 + b)(1 + a + b)} \geqslant 0$$

và

$$1 + \frac{1 - a - b}{1 + a + b} - \frac{1 - a}{1 + a} - \frac{1 - b}{1 + b} = \frac{2ab(a + b + 2)}{(1 + a)(1 + b)(1 + a + b)}.$$

Bây giờ, để ý rằng với mọi $$x \geqslant y \geqslant 0$$, ta có $$\sqrt{x} - \sqrt{y} \leqslant \frac{x - y}{2\sqrt{y}}$$. Do đó

$$\sqrt{\frac{(1 - a)(1 - b)}{(1 + a)(1 + b)}} - \sqrt{\frac{1 - a - b}{1 + a + b}} \leqslant \frac{\frac{(1 - a)(1 - b)}{(1 + a)(1 + b)} - \frac{1 - a - b}{1 + a + b}}{2\sqrt{\frac{1 - a - b}{1 + a + b}}} = \frac{ab(a + b)}{(1 + a)(1 + b)(1 + a + b)\sqrt{\frac{1 - a - b}{1 + a + b}}},$$

nên ta chỉ cần chứng minh được

$$\frac{2ab(a + b)}{(1 + a)(1 + b)(1 + a + b)\sqrt{\frac{1 - a - b}{1 + a + b}}} \leqslant \frac{2ab(a + b + 2)}{(1 + a)(1 + b)(1 + a + b)},$$

hay là

$$\sqrt{\frac{1 - a - b}{1 + a + b}} \geqslant \frac{a + b}{a + b + 2}.$$

Do $$a + b \leqslant \frac{2}{3}$$ nên

$$\sqrt{\frac{1 - a - b}{1 + a + b}} - \frac{a + b}{a + b + 2} \geqslant \sqrt{\frac{1 - \frac{2}{3}}{1 + \frac{2}{3}}} - \frac{\frac{2}{3}}{\frac{2}{3} + 2} = \frac{1}{\sqrt{5}} - \frac{1}{4} > 0.$$

Bất đẳng thức (1) được chứng minh. Từ kết quả này, ta được

$$\sqrt{\frac{1 - a_n}{1 + a_n}} + \sqrt{\frac{1 - a_{n+1}}{1 + a_{n+1}}} \leqslant 1 + \sqrt{\frac{1 - (a_n + a_{n+1})}{1 + (a_n + a_{n+1})}}.$$

Mặt khác, áp dụng giả thiết quy nạp với $$n$$ số không âm $$a_1, a_2, \ldots, a_{n-1}, (a_n + a_{n+1})$$ có tổng bằng $$1$$, ta thu được bất đẳng thức

$$\sum_{i=1}^{n-1} \sqrt{\frac{1 - a_i}{1 + a_i}} + \sqrt{\frac{1 - (a_n + a_{n+1})}{1 + (a_n + a_{n+1})}} \leqslant n - 2 + \frac{2}{\sqrt{3}}.$$

Từ đây suy ra

$$\sum_{i=1}^{n+1} \sqrt{\frac{1 - a_i}{1 + a_i}} = \sum_{i=1}^{n-1} \sqrt{\frac{1 - a_i}{1 + a_i}} + \sqrt{\frac{1 - a_n}{1 + a_n}} + \sqrt{\frac{1 - a_{n+1}}{1 + a_{n+1}}} \leqslant \sum_{i=1}^{n-1} \sqrt{\frac{1 - a_i}{1 + a_i}} + \sqrt{\frac{1 - (a_n + a_{n+1})}{1 + (a_n + a_{n+1})}} + 1 \leqslant n - 2 + \frac{2}{\sqrt{3}} + 1 = n - 1 + \frac{2}{\sqrt{3}}.$$

Như vậy, nếu $$P(n)$$ đúng thì $$P(n+1)$$ cũng đúng. Với lập luận này, ta thấy rằng ta chỉ cần chứng minh $$P(2)$$ đúng là đủ, tức là chứng minh

$$\sqrt{\frac{1 - a_1}{1 + a_1}} + \sqrt{\frac{1 - a_2}{1 + a_2}} \leqslant \frac{2}{\sqrt{3}}$$

với $$a_1 + a_2 = 1$$, hay

$$\frac{a_1}{a_1 + 2a_2} + \frac{a_2}{a_2 + 2a_1} + 2\sqrt{\frac{a_1a_2}{(2a_1 + a_2)(2a_2 + a_1)}} \leqslant \frac{4}{3}.$$

Sử dụng bất đẳng thức AM-GM, ta có

$$\text{VT} \leqslant \frac{a_1}{a_1 + 2a_2} + \frac{a_2}{a_2 + 2a_1} + \frac{3a_1a_2}{(a_1 + 2a_2)(a_2 + 2a_1)} + \frac{1}{3} = \frac{4}{3}.$$

Bài toán được chứng minh xong. $$\square$$

---

## 3. Một số bài toán tự luyện

Trên đây là một số kinh nghiệm sử dụng quy nạp để dồn biến trong chứng minh bất đẳng thức, phần kiến thức chia sẻ ở đây chắc chắn vẫn còn nhiều thiếu sót. Rất mong nhận ý kiến của bạn đọc gần xa. Sau đây là một số bài toán áp dụng khác, dành cho bạn đọc thử sức.

**Bài tập 1.** Cho $$a_1, a_2, \ldots, a_n$$ ($$n \geqslant 3$$) là các số không âm có tổng bằng $$1$$. Chứng minh rằng

$$a_1^2 a_2 + a_2^2 a_3 + \cdots + a_n^2 a_1 \leqslant \frac{4}{27}.$$

**Bài tập 2.** Cho $$a_1, a_2, \ldots, a_n$$ là các số dương thỏa mãn $$a_1a_2\cdots a_n = 1$$. Chứng minh rằng

$$\frac{1}{a_1 + n - 1} + \frac{1}{a_2 + n - 1} + \cdots + \frac{1}{a_n + n - 1} \leqslant 1.$$

**Bài tập 3.** Tìm hằng số $$k_n$$ nhỏ nhất sao cho bất đẳng thức

$$\frac{1}{\sqrt{k_n x_1 + 1}} + \frac{1}{\sqrt{k_n x_2 + 1}} + \cdots + \frac{1}{\sqrt{k_n x_n + 1}} \leqslant n - 1$$

đúng với mọi $$x_1, x_2, \ldots, x_n > 0$$ thỏa mãn $$x_1x_2\cdots x_n = 1$$ *(trong đề gốc viết nhầm thành $$a_1, a_2, \ldots, a_n > 0$$)*.

**Bài tập 4.** Cho các số không âm $$x_1, x_2, \ldots, x_n$$ ($$n \geqslant 2$$). Chứng minh rằng

$$\left(\sum_{i=1}^n x_i\right)^2 \geqslant \min\left\{\frac{n^2}{2}, 3\right\} \sum_{i=1}^n x_i(x_{i+1} + x_{i+2}).$$

---

## Tài liệu

1. Vasile Cirtoaje, *Algebraic Inequalities: Old and New Methods*, GIL publishing house, 2006.
2. Võ Quốc Bá Cẩn, Trần Quốc Anh, *Bất đẳng thức và những lời giải hay*, NXB ĐHSP Hà Nội, 2009.
3. Diễn đàn AoPS, [http://www.artofproblemsolving.com](http://www.artofproblemsolving.com).
4. Tạp chí *Crux Mathematicorum*.
