---
layout: epsilon_article
issue_slug: "so-10"
slug: "17-chung-minh-bdt-bang-phuong-phap-phan-tich-binh-phuong"
section: "Toán sơ cấp"
title: "Chứng minh BĐT bằng phương pháp phân tích bình phương với sự trợ giúp của máy tính"
author: "Nguyễn Quốc Anh"
pages: "174–192"
year: 2016
lang: vi
permalink: /epsilon/so-10/chung-minh-bdt-bang-phuong-phap-phan-tich-binh-phuong/
---

**Tác giả:** Nguyễn Quốc Anh (Thành phố Hồ Chí Minh)  
**Email:** `bdtilove@live.com`

## Giới thiệu

Với khả năng hiện nay, máy tính đã giúp ta giải được rất nhiều bài toán khó mà trước kia thường bó tay. Mặc dù vậy, vẫn còn một số lớn các bài toán rất thú vị nhưng chưa có "thuật giải" hợp lý để giải chúng. Trong số đó, bài toán phân tích về dạng tổng bình phương trong chứng minh bất đẳng thức là bài toán thường xuyên gặp phải. Trong bài viết này, tác giả sẽ giới thiệu về việc ứng dụng các lệnh có sẵn trong phần mềm Maple[^1] (http://www.maplesoft.com/), một công cụ đã khá quen thuộc với mọi người, để xử lý một số bài bất đẳng thức; trên cơ sở đó, xây dựng một chương trình dùng Maple để giải quyết một số bài toán phức tạp hơn.

[^1]: Maple, cùng với các ngôn ngữ lập trình khác như Mathematica, Matlab, ... thuộc thế hệ thứ tư (Fourth-generation Programming Language) với các hàm built-in vô cùng mạnh mẽ có thể hỗ trợ, giải quyết hầu hết các tính toán cần thiết, từ đơn giản cho đến phức tạp.

---

## 1. Bài toán mở đầu

Ta sẽ bắt đầu với bài toán sau đây. Cho các số thực $$a, b$$ chứng minh rằng:

$$a^2 + b^2 \geqslant 2ab.$$

Ta có ngay: $$a^2 + b^2 - 2ab = (a - b)^2 \geqslant 0$$.

Xuất phát từ bất đẳng thức hiển nhiên đúng: $$x^2 \geqslant 0$$, lời giải này là vô cùng dễ hiểu với mọi người. Tuy nhiên, việc quy một đa thức nhiều biến bất kỳ về dạng tổng bình phương không phải là điều dễ dàng chút nào, kể cả với một đa thức đối xứng thuần nhất ba biến.

---

## 2. Một vài bài toán hai biến số

Để hiểu rõ vai trò của máy vi tính trong việc phân tích các bất đẳng thức về dạng bình phương ta sẽ bắt đầu với các bài toán bất đẳng thức hai biến số, nơi máy tính mang một sức mạnh "áp đảo" gần như tuyệt đối.

**Ví dụ 1.** Cho $$a, b$$ là các số thực dương. Chứng minh rằng:

$$f(a, b) = \frac{1}{a^2} + \frac{1}{b^2} + \frac{4}{a^2 + b^2} - \frac{32(a^2 + b^2)}{(a + b)^4} \geqslant 0.$$

*Lời giải.* Chỉ với lệnh `factor` đơn giản, Maple cho ta phân tích như sau:

$$f(a, b) = \frac{(a^4 + 8a^3 b + 6a^2 b^2 + 8ab^3 + b^4)(a - b)^4}{a^2 b^2 (a^2 + b^2)(a + b)^4} \geqslant 0.$$

**Ví dụ 2.** Cho $$a, b$$ là các số thực dương và $$ab \geqslant 1$$. Chứng minh rằng:

$$f(a, b) = \frac{1}{1 + a^2} + \frac{1}{1 + b^2} - \frac{2}{1 + ab} \geqslant 0.$$

*Lời giải.* Bằng lệnh `factor` ta thu được kết quả sau:

$$f(a, b) = \frac{(ab - 1)(a - b)^2}{(a^2 + 1)(b^2 + 1)(ab + 1)}.$$

Để ý với $$ab \leqslant 1$$ ta có:

$$f(a, b) = \frac{1}{1 + a^2} + \frac{1}{1 + b^2} - \frac{2}{1 + ab} \leqslant 0.$$

**Ví dụ 3.** Cho $$a, b$$ là các số thực dương. Chứng minh rằng:

$$f(a, b) = \frac{6}{(a + b)^2} - \frac{2}{a^2 + b^2} - \frac{1}{ab + \frac{(a + b)^2}{4}} \geqslant 0.$$

*Lời giải.* Ta có:

$$f(a, b) = 12 \cdot \frac{ab(a - b)^2}{(a + b)^2 (a^2 + b^2)(a^2 + 6ab + b^2)} \geqslant 0.$$

**Ví dụ 4.** Cho các số thực dương $$a, b$$. Chứng minh rằng:

$$f(a, b) = \frac{a^2 b}{2a^3 + b^3} + \frac{2}{3} - \frac{a^2 + 2ab}{2a^2 + b^2} \geqslant 0.$$

*Lời giải.* Ta có phân tích như sau:

$$f(a, b) = \frac{(a + b)(a - b)^4}{3(2a^3 + b^3)(2a^2 + b^2)} \geqslant 0.$$

**Ví dụ 5.** Cho các số thực $$a, b$$ thỏa mãn $$a + b = 1$$. Chứng minh rằng:

$$ab(a^4 + b^4) \leqslant \frac{5\sqrt{10} - 14}{27}.$$

*Lời giải.* Nếu giữ nguyên như thế, ta sẽ không thể nào phân tích được, ta sẽ có một bước chuyển nho nhỏ là đồng bậc hóa để có thể phân tích bài toán, sử dụng điều kiện đầu bài $$a + b = 1$$ ta có phép đồng bậc và phân tích như sau:

$$\begin{aligned}
f(a, b) &= \frac{5\sqrt{10} - 14}{27}(a + b)^6 - ab(a^4 + b^4) \\
&= \frac{\left(5\sqrt{10} - 14\right)\left(2a^2 + \left(6 - \sqrt{10}\right)ab + 2b^2\right)\left[a^2 - \left(\sqrt{10} + 2\right)ab + b^2\right]^2}{54} \geqslant 0.
\end{aligned}$$

Trong phần tiếp theo, ta quy ước ký hiệu $$\sum f(a, b, c)$$ là tổng đối xứng (hoặc hoán vị vòng quanh) tính theo biến $$a, b, c$$ đối với hàm số $$f$$.

---

## 3. Phân tích bình phương cho các bài toán ba biến số

Như đã thấy ở mục trên, máy tính có sức mạnh áp đảo đối với lớp các bài toán hai biến số. Nhưng với lớp các bài toán ba biến số thì sao?

### 3.1. Phân tích trực tiếp

Với một số bài toán tương đối đơn giản ta có thể phân tích bằng hàm `factor` như đối với các bài toán hai biến số ở trên.

**Ví dụ 6.** Cho các số thực $$a, b, c$$. Chứng minh rằng:

$$\sum a^4 + \sum a^3 b + \sum ab^3 \geqslant 3 \sum a^2 bc.$$

*Lời giải.* Ta có thể chứng minh dễ dàng bằng bất đẳng thức AM-GM, tuy nhiên ở đây là các biến thực. Với sự trợ giúp của Maple ta có phân tích như sau:

$$\sum a^4 + \sum a^3 b + \sum ab^3 - 3 \sum a^2 bc = (a^2 + b^2 + c^2 - ab - bc - ca)(a + b + c)^2 \geqslant 0.$$

Đẳng thức xảy ra khi $$a = b = c$$ hoặc $$a + b + c = 0$$.

**Ví dụ 7.** Cho các số thực $$a, b, c$$ thỏa mãn $$a + b + c \geqslant 0$$. Chứng minh rằng:

$$\sum a^3 b^2 + \sum a^2 b^3 \geqslant \sum a^3 bc + \sum a^2 b^2 c.$$

*Lời giải.* Lại là một bài toán với các biến thực "khó chịu" khiến ta không thể áp dụng AM-GM như thường lệ. Ta có phân tích như sau với sự trợ giúp của Maple:

$$\sum a^3 b^2 + \sum a^2 b^3 - \left(\sum a^3 bc + \sum a^2 b^2 c\right) = \left(\sum a^2 b^2 - \sum a^2 bc\right)(a + b + c) \geqslant 0.$$

Đẳng thức xảy ra khi $$a = b = c$$ hoặc $$a + b + c = 0$$.

Tuy nhiên ta sẽ không bàn nhiều về các bất đẳng thức dạng này.

---

### 3.2. Một vài kiểu phân tích hỗn hợp

Nếu cứ sử dụng một hàm `factor` và có ngay kết quả sẽ gây nhàm chán và trên thực tế khi chứng minh một bất đẳng thức không bao giờ đơn giản như những bài toán trên.

**Ví dụ 8.** Cho các số thực không âm $$x, y, z$$ thỏa mãn $$x + y + z = 32$$. Tìm giá trị lớn nhất của biểu thức sau:

$$f(x, y, z) = x^3 y + y^3 z + z^3 x.$$

*Phân tích.* Cho $$x = 24, y = 8, z = 0$$ ta có $$f(x, y, z) = 110592$$ ta sẽ chứng minh đây là giá trị lớn nhất của $$f(x, y, z)$$. Tuy nhiên nếu cứ để nguyên và cố chứng minh thì rất khó, ta sẽ có một bước chuyển nho nhỏ là đồng bậc hóa bất đẳng thức này thành:

$$\frac{27}{256}(x + y + z)^4 \geqslant x^3 y + y^3 z + z^3 x.$$

Tới đây, liệu bạn đã có ý tưởng hé mở? Rõ ràng cách phân tích trực tiếp sẽ không hiệu quả với bài toán có dấu bằng lệch tại biên như thế này. Nhưng hãy để ý lại dấu đẳng thức $$x = 3y, z = 0$$. Từ đây gợi cho ta phân tích bài toán về dạng:

$$(x - 3y)^{2n} g(x, y, z) + z \, h(x, y, z) \geqslant 0.$$

*Lời giải và thao tác máy tính.* Không mất tính tổng quát giả sử $$x = \max\{x, y, z\}$$.

```maple
> f := 27*(x + y + z)^4 - 256*(x^3*y + y^3*z + z^3*x);
```

$$f := 27(x + y + z)^4 - 256(x^3 y + y^3 z + z^3 x)$$

Để dễ thao tác với bất đẳng thức này ta sẽ khai triển hoàn toàn bất đẳng thức với lệnh `expand`.

```maple
> g := expand(f);
```

$$g := 27x^4 - 148x^3 y + 108x^3 z + 162x^2 y^2 + 324x^2 yz + 162x^2 z^2 + 108xy^3 + 324xy^2 z + 324xyz^2 - 148z^3 x + 27y^4 - 148y^3 z + 162y^2 z^2 + 108yz^3 + 27z^4$$

Như trong bài ta đã biết đẳng thức xảy ra khi $$z = 0$$, thay $$z = 0$$ vào $$g$$ bằng lệnh `subs`.

```maple
> h := subs(z = 0, g);
```

$$h := 27x^4 - 148x^3 y + 162x^2 y^2 + 108xy^3 + 27y^4$$

```maple
> h1 := factor(h);
```

$$h_1 := (27x^2 + 14xy + 3y^2)(-3y + x)^2$$

Vậy là dự đoán của chúng ta đã đúng được một nửa. Ta sẽ tiếp tục với nửa còn lại.

```maple
> g1 := g - h;
```

$$g_1 := 108x^3 z + 324x^2 yz + 162x^2 z^2 + 324xy^2 z + 324xyz^2 - 148z^3 x - 148y^3 z + 162y^2 z^2 + 108yz^3 + 27z^4$$

```maple
> factor(g1);
```

$$z(108x^3 + 324x^2 y + 162x^2 z + 324xy^2 + 324xyz - 148xz^2 - 148y^3 + 162y^2 z + 108yz^2 + 27z^3)$$

Dễ thấy bất đẳng thức này luôn đúng. Thật vậy do:

$$324x^2 y \geqslant 148y^3 \quad \text{và} \quad 162x^2 z^2 \geqslant 148xz^3.$$

Ta có thể viết lại lời giải ngắn gọn như sau:

Không mất tính tổng quát giả sử $$x = \max\{x, y, z\}$$, ta có:

$$\begin{aligned}
f &= 27(x + y + z)^4 - 256(x^3 y + y^3 z + z^3 x) \\
&= (27x^2 + 14xy + 3y^2)(-3y + x)^2 + z\big[108x^3 + 176x^2 y + 14x^2 z + 176xy^2 + 324xyz \\
&\quad + (148x^2 z - 148xz^2) + (148xy^2 - 148y^3) + 162y^2 z + 108yz^2 + 27z^3\big] \geqslant 0.
\end{aligned}$$

Đúng do $$x = \max\{x, y, z\}$$. Đẳng thức xảy ra khi $$x = 24, y = 8, z = 0$$.

**Ví dụ 9.** Cho các số thực dương $$x, y, z$$. Chứng minh rằng:

$$\left[(x^2 + y^2 + z^2)(x + y + z) + 3xyz\right]^2 \geqslant \left[2(x^2 + y^2 + z^2) + (x + y + z)^2\right]\left[x^3 y + y^3 z + z^3 x + xyz(x + y + z)\right].$$

*Lời giải.* Việc phân tích cụm đa thức cồng kềnh này thành tổng các bình phương tương đối khó vì sự xuất hiện của cụm đại lượng $$x^3 y + y^3 z + z^3 x$$ trong vế phải khiến việc phân tích trở nên khó khăn và gần như "phá sản". Tuy nhiên với một chút khéo léo ta có phân tích như sau:

$$\begin{aligned}
&\left[(x^2 + y^2 + z^2)(x + y + z) + 3xyz\right]^2 - \left[2(x^2 + y^2 + z^2) + (x + y + z)^2\right]\left[x^3 y + y^3 z + z^3 x + xyz(x + y + z)\right] \\
&= \left(x^3 - x^2 y + x^2 z - xy^2 + xyz + xz^2 - y^3 - y^2 z - yz^2 + z^3\right)^2 + 4(x - y)(y - z)(y + z)z(x^2 + xy + xz + y^2 + yz + z^2) \geqslant 0
\end{aligned}$$

với $$y$$ là số nằm giữa $$x$$ và $$z$$. Còn về làm sao phân tích được, xin dành lại cho bạn đọc như một bài tập rèn luyện.

Qua hai ví dụ minh họa ở trên, hẳn bạn sẽ có chút khó chịu vì không có điểm chung giữa hai bài toán trên?

---

## 4. Phương pháp S.O.S, một tiêu chuẩn chung

Trong phần này ta sẽ nói khái quát về phương pháp S.O.S. Có thể xem là một tiêu chuẩn "chung" cho việc phân tích các bất đẳng thức về dạng tổng các bình phương.

### 4.1. Dạng chính tắc và một vài tiêu chuẩn của phương pháp S.O.S

#### 4.1.1. Dạng chính tắc

Về cơ bản khi đứng trước một bất đẳng thức bất kì của ba biến $$a, b, c$$ ta sẽ tìm cách đưa chúng về dạng tổng của các bình phương $$(a - b)^2, (b - c)^2, (c - a)^2$$ kí hiệu:

$$S_c(a - b)^2 + S_a(b - c)^2 + S_b(c - a)^2 \geqslant 0.$$

Phần đưa về dạng chính tắc trên là bước đầu tiên trong cách sử dụng phương pháp S.O.S. Nếu may mắn có được $$S_a, S_b$$ và $$S_c$$ đều dương thì bài toán được chứng minh. Tuy nhiên không phải lúc nào ta cũng may mắn như thế.

#### 4.1.2. Định lý S.O.S

Xét biểu thức:

$$S = f(a, b, c) = S_a(b - c)^2 + S_b(c - a)^2 + S_c(a - b)^2,$$

trong đó $$S_a, S_b, S_c$$ là các hàm số của $$a, b, c$$, khi đó:

1. Nếu $$S_a, S_b, S_c \geqslant 0$$ thì $$S \geqslant 0$$.
2. Nếu $$a \geqslant b \geqslant c$$ và $$S_b, S_b + S_c, S_b + S_a \geqslant 0$$ thì $$S \geqslant 0$$.
3. Nếu $$a \geqslant b \geqslant c$$ và $$S_a, S_c, S_a + 2S_b, S_c + 2S_b \geqslant 0$$ thì $$S \geqslant 0$$.
4. Nếu $$a \geqslant b \geqslant c$$ và $$S_b, S_c \geqslant 0, a^2 S_b + b^2 S_a \geqslant 0$$ thì $$S \geqslant 0$$.
5. Nếu $$S_a + S_b + S_c \geqslant 0$$ và $$S_a S_b + S_b S_c + S_c S_a \geqslant 0$$ thì $$S \geqslant 0$$.

---

### 4.2. Một vài bài toán minh họa

Tiếp theo, tác giả xin giới thiệu một số bài toán khá thú vị, có kết hợp dùng chương trình `hsos` mà tác giả đã tự xây dựng trên nền Maple để giải quyết. Ý tưởng thực hiện và cách vận hành của nó sẽ giới thiệu ở mục sau.

**Bài toán 1.** Cho các số thực $$a, b, c$$ không âm sao cho $$ab + bc + ca > 0$$. Chứng minh rằng:

$$\sqrt{\frac{a^2 + bc}{b^2 + bc + c^2}} + \sqrt{\frac{b^2 + ca}{c^2 + ca + a^2}} + \sqrt{\frac{c^2 + ab}{a^2 + ab + b^2}} \geqslant \sqrt{6}.$$

*Lời giải.* Đặt:

$$A = \sqrt{\frac{a^2 + bc}{b^2 + bc + c^2}} + \sqrt{\frac{b^2 + ca}{c^2 + ca + a^2}} + \sqrt{\frac{c^2 + ab}{a^2 + ab + b^2}},$$

$$B = (a^2 + bc)^2(b^2 + bc + c^2)(2a + b + c)^3 + (b^2 + ca)^2(c^2 + ca + a^2)(2b + c + a)^3 + (c^2 + ab)^2(a^2 + ab + b^2)(2c + a + b)^3.$$

Áp dụng bất đẳng thức Holder ta có:

$$A^2 B \geqslant \left[(a^2 + bc)(2a + b + c) + (b^2 + ca)(2b + c + a) + (c^2 + ab)(2c + a + b)\right]^3.$$

Do đó ta chỉ cần chứng minh:

$$\left[\sum (a^2 + bc)(2a + b + c)\right]^3 \geqslant 6 \sum (a^2 + bc)^2 (b^2 + bc + c^2)(2a + b + c)^3.$$

Đến đây bậc của bất đẳng thức khá cao và khá khó xử lí, và một lần nữa máy tính lại chứng tỏ được sức mạnh. Sử dụng chương trình `hsos`, ta có thể phân tích bất đẳng thức trên thành dạng S.O.S như sau:

$$S_c(a - b)^2 + S_b(c - a)^2 + S_a(b - c)^2 \geqslant 0$$

trong đó:

$$\begin{aligned}
S_c &= 2(a^7 + b^7) + 9c(a^6 + b^6) + 7ab(a^5 + b^5) + 36abc(a^4 + b^4) + (9a^2 b^2 + 27abc^2)(a^3 + b^3) \\
&\quad + 60a^2 b^2 c(a^2 + b^2) + (3a^3 b^3 + 72a^2 b^2 c^2)(a + b) + 72a^3 b^3 c + 6a^2 b^2 c^3.
\end{aligned}$$

Tương tự với $$S_a, S_b$$.

Máy tính đưa ra phân tích này trong 1.484s[^2], mặt khác dễ thấy $$S_a, S_b, S_c \geqslant 0$$ do $$a, b, c \geqslant 0$$. Chứng minh hoàn tất. Đẳng thức xảy ra khi $$a = b = c$$.

[^2]: Tất cả các tính toán có liên quan đến thời gian đều được thực hiện trên cùng một máy tính sử dụng bộ xử lý Intel(R) Core(TM) i7-4510U 2.00GHz, bộ nhớ Ram 8Gb.

**Bài toán 2.** Cho các số thực dương $$a, b, c$$ hãy chứng minh bất đẳng thức sau luôn đúng:

$$f(a, b, c) = a^3 + b^3 + c^3 + 3abc - ab(a + b) - bc(b + c) - ca(c + a) \geqslant 0.$$

*Lời giải.* Sử dụng phần mềm `hsos` được viết trên nền Maple ta thu được phân tích như sau:

$$f(a, b, c) = (a + b - c)(a - b)^2 + (b + c - a)(b - c)^2 + (c + a - b)(c - a)^2.$$

Máy tính đưa ra phân tích này trong 0.188s, mặt khác không phải $$S_a, S_b, S_c$$ luôn dương. Không mất tính tổng quát giả sử $$a \geqslant b \geqslant c$$, ta có:

$$S_b = a + c - b \geqslant 0 \quad \text{và} \quad S_b + S_c = 2a \geqslant 0 \quad \text{và} \quad S_b + S_a = 2c \geqslant 0$$

nên bất đẳng thức này đúng theo tiêu chuẩn 2.

Đẳng thức xảy ra khi $$a = b = c$$ hoặc $$a = b, c = 0$$ cùng các hoán vị tương ứng.

---

### 4.3. Vài dòng về chương trình `hsos`

#### 4.3.1. Giới thiệu khái quát về chương trình `hsos`

Chương trình `hsos` được viết bằng ngôn ngữ lập trình Maple bởi tác giả và một số "đồng nghiệp" người Trung Quốc vào năm 2009. Phiên bản 1.0 của chương trình chỉ hoạt động đối với các bất đẳng thức dạng đa thức, đến phiên bản 2.0 mới hoạt động được với các bất đẳng thức dạng phân thức. Phiên bản hoàn chỉnh 3.0 hoàn chỉnh vào năm 2011. Hiện chương trình vẫn còn trong giai đoạn phát triển, phiên bản tiếp theo tập trung vào việc phát triển thuật toán cho các bài toán dạng căn. Tuy nhiên, vẫn còn trong giai đoạn kiểm thử nên tác giả chưa thể công bố rộng rãi.

#### 4.3.2. Thuật toán

- **Bước một:** Kiểm tra điều kiện cần và đủ của $$f(a, b, c)$$:
  - Điều kiện cần: $$f(a, a, a) = 0$$.
  - Điều kiện đủ: $$f(a, b, c)$$ là đa thức đồng bậc và đối xứng (hoặc hoán vị vòng quanh).  
  Nếu thỏa mãn cả hai điều kiện ta đi đến bước hai. Nếu không kết thúc.
- **Bước hai:** Khai sinh đa thức có bậc $$n - 2$$, với $$n$$ là bậc của đa thức $$f(a, b, c)$$ cần phân tích gắn kèm với hệ số tự do.
- **Bước ba:** Giải hệ tự do, sau đó đưa ra kết quả nếu hệ tự do có nghiệm.

#### 4.3.3. Ví dụ minh họa

**Ví dụ.** Hãy thực hiện phép phân tích S.O.S cho các đa thức sau đây:

1. $$a^3 + b^3 + c^3 - (a^2 b + b^2 c + c^2 b)$$
2. $$a^2 + b^3 + c^4 - ab - a^2 b - a^3 c$$
3. $$a^3 + b^3 + c^3 - a^2 b - b^2 c - c^2 a$$

*Phân tích.*

1. Bước một: Đa thức không có dạng hoán vị vòng quanh. Phân tích kết thúc.
2. Bước một: Đa thức không có dạng hoán vị vòng quanh. Phân tích kết thúc.
3. Bước một: Đa thức này thỏa mãn cả điều kiện cần và đủ, nên ta sẽ thực hiện phân tích S.O.S cho nó:
   - Bước hai: Sinh đa thức tự do $$f(a, b, c)$$ có bậc $$n = 3 - 2 = 1$$ là:

     $$f_1(a, b, c) = m_1 a + m_2 b + m_3 c.$$

     Từ đây ta có dạng S.O.S cần tìm là:

     $$f_{\text{sos}} = (am_1 + bm_2 + cm_3)(a - b)^2 + (am_3 + bm_1 + cm_2)(b - c)^2 + (am_2 + bm_3 + cm_1)(c - a)^2.$$

   - Giải phương trình $$f(a, b, c) = f_{\text{sos}}$$ ta có nghiệm $$(m_1, m_2, m_3) = (2, 1, 0)$$.

   Vậy ta được:

   $$a^3 + b^3 + c^3 - a^2 b - b^2 c - c^2 a = (2a + b)(a - b)^2 + (2b + c)(b - c)^2 + (2c + a)(c - a)^2.$$

---

## 5. Lại vẫn là các phép phân tích bình phương?

Bạn cảm thấy có chút chán nản về các phép phân tích bình phương này? Chúng đều mơ hồ và rất khó để nắm bắt, thậm chí với phương pháp S.O.S ta vẫn phải chứng minh những bất đẳng thức trung gian cực kỳ phức tạp dù đã giảm đi hai bậc so với ban đầu. Nhưng vẫn không thể phủ nhận sự hấp dẫn của phép phân tích bình phương trong chứng minh bất đẳng thức. Đẹp, hoàn hảo, trong sáng và dễ hiểu. Bài toán phân tích về các dạng tổng bình phương là bài toán thứ 17 trong số 23 bài toán của Hilbert:

> Cho một đa thức nhiều biến luôn nhận giá trị không âm trên trường số thực, liệu nó có thể được biểu diễn dưới dạng tổng các bình phương của các hàm hữu tỉ?

Lời giải khẳng định đã được chứng minh năm 1927 bởi Emil Artin. Sau đó Charles Delzell đã tìm ra một thuật toán cho bài toán này. Tuy nhiên lời giải lại sử dụng các kiến thức về toán cao cấp, không tiện trình bày trong bài báo này. Bù lại ta sẽ nghiên cứu một "giải thuật" khác đơn giản hơn nhưng đều hiệu quả. Phần này của bài báo xin trình bày sơ lược về công trình nghiên cứu của giáo sư SUI Zhen-lin[^3] cho việc phân tích một đa thức bất kì về dạng tổng các bình phương dựa trên thuật toán "sinh đa thức tổ hợp".

[^3]: Hiện đang giảng dạy tại Cao đẳng dầu mỏ nâng cao Shengli, Đông Dinh, Sơn Đông.

### 5.1. Vài dòng về `lpsos` và `sosany`

Chương trình `lpsos` do giáo sư SUI Zhen-lin tự xây dựng thuật toán và viết trên nền ngôn ngữ lập trình Maple, còn `sosany` do tác giả xây dựng lại dựa trên thuật toán của giáo sư SUI Zhen-lin cung cấp. Tuy hai chương trình đều được viết trên nền ngôn ngữ lập trình Maple tuy nhiên hiệu năng tính toán và độ hiệu quả của hai chương trình là khác nhau do "trình độ" và kỹ năng "lập trình" của hai tác giả là khác nhau.

---

### 5.2. Một vài bài toán minh họa

**Bài toán 1.** Cho các số thực $$x, y, z$$ chứng minh rằng:

$$(x - y)^4 + (y - z)^4 + (z - x)^4 + \frac{9}{2} yz(y - z)^2 \geqslant 0.$$

*Lời giải.* Ta có phân tích sau:

$$\sum (x - y)^4 + \frac{9}{2} yz(y - z)^2 = \frac{9}{8}(y - z)^2(y + z)^2 + \frac{3}{4}(y - z)^2(2x - y - z)^2 + \frac{1}{8}(2x - y - z)^4 \geqslant 0.$$

Chương trình `lpsos` cho ra kết quả sau 3.812s.  
Chương trình `sosany` cho ra kết quả sau 6.12s.

**Bài toán 2.** Cho các số thực dương $$a, b, c$$ chứng minh rằng:

$$\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + 1 \geqslant \sqrt{\frac{11(a^2 + b^2 + c^2)}{ab + bc + ca} + 5}.$$

*Lời giải.* Ta có phân tích như sau:

$$\begin{aligned}
\left(\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + 1\right)^2 - \frac{11(a^2 + b^2 + c^2)}{ab + ca + bc} - 5 &= \frac{1}{4}\left[\frac{a(12ac + 3b^2 + 4bc)(b - c)^2}{bc^2(ab + ac + bc)} + \frac{b(12ab + 4ac + 3c^2)(c - a)^2}{ca^2(ab + ac + bc)} + \frac{c(3a^2 + 4ab + 12bc)(a - b)^2}{ab^2(ab + ac + bc)}\right] \\
&\quad + \frac{1}{4}\left[\frac{a(2ac - b^2 - bc)^2}{bc^2(ab + ac + bc)} + \frac{b(2ab - ac - c^2)^2}{ca^2(ab + ac + bc)} + \frac{c(-a^2 - ab + 2bc)^2}{ab^2(ab + ac + bc)}\right] \geqslant 0.
\end{aligned}$$

Chương trình `lpsos` cho ra kết quả sau 4.344s.  
Chương trình `sosany` cho ra kết quả sau 12.364s.

**Bài toán 3.** Cho các số thực dương $$x, y, z$$, chứng minh rằng:

$$(x^2 + 2z + 1)(y^2 + 2x + 1)(z^2 + 2y + 1) \geqslant \frac{64}{9}(x + y + z)(xy + zx + yz).$$

*Lời giải.* Ta có phân tích như sau:

$$\begin{aligned}
(x^2 + 2z + 1)(y^2 + 2x + 1)(z^2 + 2y + 1) - \frac{64}{9}(x + y + z)(xy + zx + yz) &= 2x(z^2 + 1)(x - 1)^2 + 2y(x^2 + 1)(y - 1)^2 + 2z(y^2 + 1)(z - 1)^2 \\
&\quad + \frac{4}{9}z(9y + 2)(x - y)^2 + \frac{4}{9}x(9z + 2)(y - z)^2 + \frac{4}{9}y(9x + 2)(z - x)^2 \\
&\quad + (xyz - 1)^2 + 3(xy + xz + yz - x - y - z)^2 \\
&\quad + (x - 1)^2(y - z)^2 + (y - 1)^2(z - x)^2 + (z - 1)^2(x - y)^2 \geqslant 0.
\end{aligned}$$

Chương trình `lpsos` cho ra kết quả sau 0.75s.  
Chương trình `sosany` cho ra kết quả sau 2.422s.

**Bài toán 4.** Cho các số thực dương $$a, b, c$$ thỏa mãn $$a + b + c = 3$$. Chứng minh rằng:

$$\sqrt{\frac{a}{2 + b}} + \sqrt{\frac{b}{2 + c}} + \sqrt{\frac{c}{2 + a}} \leqslant \sqrt{3}.$$

*Lời giải.* Sử dụng bất đẳng thức Cauchy-Schwarz ta có:

$$\left(\sum \sqrt{\frac{a}{2 + b}}\right)^2 \leqslant \sum \frac{a}{1 + a} \cdot \sum \frac{1 + a}{2 + b}.$$

Từ đây ta sẽ cố gắng chứng minh:

$$\sum \frac{a}{1 + a} \cdot \sum \frac{1 + a}{2 + b} \leqslant 3.$$

Thật vậy ta có:

$$3 - \sum \frac{a}{1 + a} \cdot \sum \frac{1 + a}{2 + b} = \frac{\sum \left[a(7c^2 + 3c + 2)(ab - 1)^2 + (bc + 2a + 4)(a - 1)^2(b - c)^2\right]}{\prod(1 + a) \cdot \prod(2 + a)} \geqslant 0.$$

Chương trình `lpsos` cho ra kết quả sau 2.01s.  
Chương trình `sosany` cho ra kết quả sau 3.12s.

**Bài toán 5.** Cho các số thực $$x, y, z > 0$$. Chứng minh rằng:

$$\sum \frac{(z + x)(x + y)}{(y + z)(3x^2 + 4yz)} \geqslant \frac{18}{7(x + y + z)}.$$

*Lời giải.* Ta có phân tích sau:

$$\begin{aligned}
\sum \frac{(z + x)(x + y)}{(y + z)(3x^2 + 4yz)} - \frac{18}{7(x + y + z)} &= \frac{1}{126} \cdot \frac{\sum z(1008x^3 y + 1191x^2 y^2 + 19x^2 yz + 1008xy^3 + 19xy^2 z + 420xyz^2 + 66z^4)(x - y)^4}{(x + y + z)^2 \prod(x + y) \cdot \prod(3x^2 + 4yz)} \\
&\quad + \frac{1}{63} \cdot \frac{\sum z(420x^2 z^2 + 254xz^3 + 19y^4)(x - y)^2(x - 2z)^2}{(x + y + z)^2 \prod(x + y) \cdot \prod(3x^2 + 4yz)} \\
&\quad + \frac{1}{63} \cdot \frac{\sum z(19x^4 + 420y^2 z^2 + 254yz^3)(x - y)^2(y - 2z)^2}{(x + y + z)^2 \prod(x + y) \cdot \prod(3x^2 + 4yz)} \geqslant 0.
\end{aligned}$$

Chương trình `lpsos` cho ra kết quả sau 8s.  
Chương trình `sosany` cho ra kết quả sau 842.12s.

Trước khi chuyển qua phần tiếp theo của bài viết là phân tích kỹ hơn về cách xử lý đằng sau các dòng biến đổi ở trên, liệu bạn có chút ấn tượng gì với các bài toán và lời giải trình bày ở trên?

---

### 5.3. Thuật toán SUI

Về cơ bản mà nói thuật toán của SUI gồm có 5 bước cơ bản:

1. **Bước 1:** Phỏng đoán đa thức.
2. **Bước 2:** Khai sinh tập biến.
3. **Bước 3:** Tạo nhân tử.
4. **Bước 4:** Tổ hợp nhân tử và gắn hệ số.
5. **Bước 5:** Giải hệ và đưa ra kết quả.

Khác với thuật toán của `hsos` vốn chỉ áp dụng cho các đa thức đối xứng thuần nhất, thuật toán SUI áp dụng cho một đa thức bất kì nên không cần điều kiện cần và đủ như `hsos`.

---

### 5.4. Áp dụng vào bài toán phân tích bình phương

Để cho dễ hiểu ta sẽ thao tác trực tiếp trên một bài toán cụ thể, xét đa thức:

$$f(x, y, z) = (x - y)^4 + (y - z)^4 + (z - x)^4 + \frac{9}{2} yz(y - z)^2.$$

- **Bước 1:** Đây là một đa thức bậc 4 nếu muốn phân tích bài toán này về dạng tổng các bình phương không âm ta có thể dễ dàng phỏng đoán được dạng của phân tích mà ta cần hướng đến có dạng:

  $$\sum_{n=1}^{\infty} (f_n(x, y, z))^4 + \sum_{n=1}^{\infty} (i_n(x, y, z))^2 (k_n(x, y, z))^2.$$

- **Bước 2: Khai sinh tập biến:**  
  Như đã thu được ở bước 1, tổng bình phương của đa thức này là tích của các đại lượng bậc một tạo nên, cho nên tập biến của chúng ta sẽ đơn giản chỉ gồm:

  $$x, y, z.$$

- **Bước 3:** Dễ thấy đẳng thức xảy ra khi và chỉ khi $$x = y = z$$. Ta ước lượng nhân tử của phép phân tích có khả năng sẽ chứa các đại lượng sau:

  $$x, y, z, x - y, y - z, z - x.$$

- **Bước 4:** Tổ hợp và tạo các nhân tử, với sự trợ giúp của Maple ta có tổ hợp sau đây:

  ```maple
  tohop := [x, y, z, -x, -y, -z, -2*x+y, -2*x+z, -x-y, -x+y, -x-z, x-y, x+y,
  x-z, x+z, 2*x-y, 2*x-z, -2*y+x, -2*y+z, -y-z, -y+z, y-z, y+z, 2*y-x, 2*y-z,
  -2*z+x, -2*z+y, z-x, 2*z-x, 2*z-y, -2*x+y+z, -x-y+z, -x+y-z, -x+2*y-z,
  x-2*y+z, x-y+z, x+y-z, 2*x-y-z, -y+x-z, -y+2*z-x, y-2*z+x, y+z-x]
  ```

  Với vài dòng code đơn giản Maple cho ta một đa thức được tạo nên từ `tohop` như sau:

  $$\begin{aligned}
  &M_{55}(y + z - x)^2(x + y)^2 + M_{56}(y + z - x)^2(x - z)^2 + M_{57}(y + z - x)^2(x + z)^2 \\
  &+ M_{58}(y + z - x)^2(2x - y)^2 + M_{59}(y + z - x)^2(2x - z)^2 + \cdots \\
  &+ M_{79}(-y + x - z)^2(-y + 2z - x)^2 + M_{80}(-y + x - z)^2(y - 2z + x)^2 \\
  &+ M_{81}(-y + x - z)^2(y + z - x)^2 + \cdots \\
  &+ M_{10}(y)^2(-2x + z)^2 + M_{11}(y)^2(-x - y)^2.
  \end{aligned}$$

- **Bước 5:** Bằng việc giải hệ trên và chọn kết quả phù hợp ta đưa ra được kết quả như sau:

  $$\sum (x - y)^4 + \frac{9}{2} yz(y - z)^2 = \frac{9}{8}(y - z)^2(y + z)^2 + \frac{3}{4}(y - z)^2(2x - y - z)^2 + \frac{1}{8}(2x - y - z)^4 \geqslant 0.$$

Như các bạn đã thấy ở trên đa thức được tạo ra có $$(42^2 - 42)/2 = 861$$ phần tử khác nhau, nói nôm na ta phải giải một hệ có $$861$$ biến số khác nhau. Một con số khủng khiếp, tuy nhiên nói đi thì cũng phải nói lại, biến số tuy nhiều nhưng chỉ là hệ bậc nhất thuần nhất — "một mảnh đất" đã được khai thác triệt để.

---

## 6. Nhận xét

### 6.1. Lợi thế đến từ máy tính và phần mềm

Sử dụng một ít kiến thức Toán học cơ bản và tận dụng lợi thế số một của máy tính là khả năng tính toán nhanh và chính xác, ta đã có thể giải quyết được một bài toán khó, đó là phân tích một đa thức không âm trên trường thực về các dạng tổng bình phương không âm.

Ngoài máy tính thì các phần mềm toán học cũng đóng vai trò cực kì quan trọng. Kể từ sau khi các thế hệ máy tính cá nhân ra đời, rồi đến hệ thống World Wide Web thì việc ra đời của bộ phần mềm: Maple, Mathematica, Matlab và các phần mềm tính toán tương tự đã ảnh hưởng không hề nhỏ đến việc học và làm toán trên toàn thế giới. Với thư viện các hàm toán học phong phú và không ngừng phát triển qua từng năm, các phần mềm nói trên ngày càng hoàn thiện hơn không chỉ ứng dụng trong toán học mà còn là công cụ đắc lực cho các nhà khoa học thuộc nhiều lĩnh vực khác nhau như vật lý, hóa học, điện...

Với chúng, ta có thể tiết kiệm rất nhiều thời gian vì không phải viết các hàm riêng cho mình nữa mà có thể áp dụng trực tiếp thuật toán theo ý của mình. Tất nhiên, nó vẫn đòi hỏi phải có một kiến thức tương đối về lập trình.

### 6.2. Những hạn chế

Dù có tốc độ tính toán nhanh và chính xác, tuy nhiên nếu "thuật toán" không tối ưu vẫn không thể tận dụng được hết sức mạnh của máy tính. Mặt khác, các phần mềm toán học đều được phát triển dựa trên một ngôn ngữ lập trình trung gian như Java, nên tốc độ thực thi vẫn còn chậm.

Khi bài toán này được giải quyết thì một bài toán khác lại ra đời, giờ ta có thể viết được một đa thức không âm trên trường thực về các dạng tổng bình phương, nhưng làm sao ta biết được liệu đa thức đó có luôn dương trên trường thực để mà viết? Thật may mắn, bài toán này đã được giải quyết hoàn toàn bởi Wen-Tsun Wu và các đồng nghiệp. Giáo sư Yang Lu và các đồng nghiệp của mình đã dựa trên "giải thuật" của Wu và viết nên chương trình `bottema2009` cũng là phần mềm hoạt động trên nền Maple. Tuy nhiên do viết trên nền Maple cũ chương trình không tương thích trên các phiên bản Maple mới hiện nay do có sự thay đổi về cú pháp lập trình ở các phiên bản. Đến năm 2014 thì được chính tác giả viết lại toàn bộ mã nguồn và hoạt động trên tất cả các phiên bản của Maple[^4]. Tuy nhiên do khuôn khổ bài báo có hạn, tác giả sẽ trình bày về chương trình này trong một bài báo khác.

[^4]: Phiên bản Maple mới nhất cho đến khi bài báo được viết là 2016.1.

Một trong những hạn chế khác nữa chính là **Bùng nổ tổ hợp**[^5] như đã thấy ở trên một đa thức bậc bốn ta đã phải làm việc với 861 biến tự do. Bài toán số 5 có bậc 9 ngốn của máy tính tận 14p30 mới cho ra kết quả. Rõ ràng trong tương lai ta cần cải thiện thuật toán nhiều hơn nữa. Tổng hợp các khuyết điểm ở trên ta thấy chương trình có sự chậm trễ đến từ ba nguồn khác nhau:

$$\text{Độ trễ} = \text{Time}(\text{Thuật toán chưa tối ưu}) + \text{Time}(\text{Ngôn ngữ trung gian}) + \text{Time}(\text{Bùng nổ tổ hợp})$$

Nếu khắc phục được những lỗi này trong tương lai chương trình sẽ hiệu quả và hoạt động nhanh hơn rất nhiều.

Mặt khác xuyên suốt bài báo ta chỉ làm việc với các bất đẳng thức dạng đa thức và phân thức, chỉ có một ví dụ dạng căn, nhưng chúng ta đã xử lý theo hướng bình phương để phá căn. Việc phát triển thuật toán cho bất đẳng thức dạng căn là vô cùng phức tạp, tuy nhiên trong tương lai sẽ có những thuật toán cho vấn đề này.

[^5]: Bùng nổ tổ hợp là thuật ngữ dùng để mô tả sự tăng nhanh và đột biến của một hàm số do phải tính toán hết các trường hợp tổ hợp khác nhau.

---

## 7. Giới thiệu một chương trình cùng loại

Vì lý do đã nêu ở trên nên tác giả chưa thể giới thiệu mã nguồn của chương trình `hsos`. Thay vào đó, tác giả xin giới thiệu mã nguồn của chương trình cùng loại (cũng viết trên nền Maple) do tác giả xây dựng để giải quyết các bài về các bất đẳng thức đa thức bậc bốn ba biến:

```maple
print("==================================================");
print("prove4");
print("Chuong trinh duoc viet boi Nguyen Quoc Anh");
print("Day la mot chuong trinh ma nguon mo. (Open source code.)");
print("bdtilove@live.com");
print("[[[[3.0]]]]");
print("Copyright(C) 2013-2016");
print("[xprove4,yprove4]");
print("==================================================");
#################################################################
sgm:=proc(expr)
local rap,ex2,ex3,ex:
rap:={a=b,b=c,c=a}:
ex2:=subs(rap,expr):
ex3:=subs(rap,ex2):
ex:=expr+ex2+ex3:
RETURN(ex)
end:
#################################################################
pro:=proc(expr)
local rap,ex2,ex3,ex:
rap:={a=b,b=c,c=a}:
ex2:=subs(rap,expr):
ex3:=subs(rap,ex2):
ex:=expr*ex2*ex3:
RETURN(ex)
end:
#################################################################
prove4:=proc(ineq)
local exp,i,sj,ff,tt,ff1,g,f:
if whattype(ineq)= ‘=‘ then print("This is not an inequality!")
else
g:=rhs(ineq)-lhs(ineq):f:=convert(g,‘+‘):sj:=time():exp:={}:tt:=0:
ff1:=unapply(f,a,b,c):
for i from 2 to nops([op(expand(numer(f)))]) do
if degree([op(expand(numer(f)))][i]/subs(a=1,b=1,c=1,
[op(expand(numer(f)))][i]))<>degree([op(expand(numer(f)))][1]
/subs(a=1,b=1,c=1,[op(expand(numer(f)))][1])) then tt:=tt+1:fi:od:
if tt>0 then print("ERROR, this polynomial is not homonegeous!"):
elif tt=0 and nops(expand({ff1(a,b,c),ff1(a,c,b),
ff1(b,c,a),ff1(c,a,b),ff1(c,b,a),ff1(b,a,c)}))>2 then
print("ERROR,This form is not circle symmetric!")
elif tt=0 and nops(expand({ff1(a,b,c),ff1(b,c,a),ff1(c,a,b)}))=1 then if
type(f,symmfunc(a,b,c)) then print("This is a symmetric
polynomial!"):check1(ineq):else print("This is a cyclic
symmetric polynomial!"):check2(ineq):fi:fi:fi:
end:
################################################################
solve01:=proc(ff1)
local m,n,p,g,gg:
m:=coeff(subs({a=a,b=1,c=1},ff1),a^4);
n:=coeff(subs({a=a,b=1,c=0},ff1),a^2);
p:=coeff(subs({a=a,b=1,c=0},ff1),a^3);
g:=coeff(subs({a=a,b=0,c=1},ff1),a^3);
if subs({a=a,b=a,c=a},ff1)=0 and 3*m*(m+n)-p^2-p*g-g^2>=0 and m>0
and p^2+p*g+g^2<>0 then
gg:=sgm((3*m*(a^2-b^2)+(p-g)*a*b-(2*p+g)*b*c+(p+2*g)*c*a)^2/(18*m))
+sgm((3*m*(m+n)-p^2-p*g-g^2)*((p-g)*a*b-(2*p+g)*b*c
+(p+2*g)*c*a)^2/(18*m*(p^2+p*g+g^2))):
else print("Cant give a solution."):fi;
end:
################################################################
solve02:=proc(ff1)
local k,l,o,ff7,ff6,Mm,i,j,gg:
ff7:=sgm((k*a+l*b+o*c)^4);
Mm:=solve(subs(a=1,b=1,c=1,
{op(collect(ff1-ff7,[a,b,c],distributed))}),{k,l,o});
gg:=remove(hastype, {Mm}, {And(complexcons, Not(realcons)),
specfunc(anything, RootOf)});
if gg<>{} then subs(gg[1], ff7) else print("Cant give a
solution."):fi
end:
################################################################
solve03:=proc(ff2)
local m1,m2,m3,m4,m5,deg2,g,amu4,amu3b,amu3c,amu2bmu2,amu2bc,gg:
m1 := simplify(coeff(subs({a = a, b = 1, c = 1}, ff2), a^4));
m2 := simplify(coeff(subs({a = a, b = 1, c = 0}, ff2), a^2));
m3 := simplify(coeff(subs({a = a, b = 1, c = 0}, ff2), a^3));
m4 := simplify(coeff(subs({a = a, b = 0, c = 1}, ff2), a^3));
m5 := simplify(coeff(subs({a = a, b = 1, c = 1}, ff2), a^2)-2*m2);
amu4 :=(x^2+y^2+z^2);
amu3b :=2*(x*m+z*p+y*n);
amu3c :=2*(x*p+z*n+y*m);
amu2bmu2 :=(2*x*y+2*y*z+2*z*x+m^2+n^2+p^2);
amu2bc := 2*(x*n+m*p+z*m+n*p+y*p+m*n);
g := sgm((x*a^2+y*b^2+z*c^2+m*a*b+n*b*c+p*c*a)^2);
deg2 := solve({x=1,amu2bc = m5, amu3b = m3, amu3c = m4, amu4 = m1,
amu2bmu2 = m2}, {m, n, p, x, y, z});
gg:=remove(hastype, {deg2}, {And(complexcons, Not(realcons)),
specfunc(anything, RootOf)});
if gg<>{} then subs(gg[1], g) else print("Cant give a
solution."):fi:
end:
################################################################
solve04:=proc(ff)
local k,l,ff7,ff5,Mm,gg:
ff7:=k*(sgm(a^2)-l*sgm(a*b))^2;
Mm:=solve(subs(a=1,b=1,c=1,
{op(collect(ff-ff7,[a,b,c],distributed))}),{k,l});
gg:=remove(hastype, {Mm}, {And(complexcons, Not(realcons)),
specfunc(anything, RootOf)});
if gg<>{} then subs(gg[1], ff7) else print("Cant give a
solution."):fi:
end:
#################################################################
check1:=proc(ineq)
local ff1;
ff1:=convert(rhs(ineq)-lhs(ineq),‘+‘);
if solve(subs(b=1,c=1,ff1)>=0,a)=a and
solve(subs(b=0,c=0,ff1)>=0,a)=a then print("This inequality is
true! Try to solving:
"):solve01(ff1),solve02(ff1),solve03(ff1),solve04(ff1);
else print("This inequality is false!"):fi:
end:
################################################################
check2:=proc(ineq)
local m,r,p,q,s,ff2,ff1:
ff1:=convert(rhs(ineq)-lhs(ineq),‘+‘);
m:=coeff(subs({a=a,b=1,c=1},ff1),a^4);
ff2:=expand(ff1/m);
r:=coeff(subs({a=a,b=1,c=0},ff2),a^2);
p:=-coeff(subs({a=a,b=1,c=0},ff2),a^3);
q:=-coeff(subs({a=a,b=0,c=1},ff2),a^3);
s := simplify(coeff(subs({a = a, b = 1, c = 1}, ff2), a^2)-2*r);
if s>=p+q-r-1 and s<=2*(r+1)+p+q-p^2-p*q-q^2 then print("This
inequality is true! Try to solving:
"):solve01(ff1),solve02(ff1),solve03(ff1),solve04(ff1);
else print("This inequality is false!"):fi:
end:
```

---

## 8. Lời cảm ơn

Cuối cùng tác giả xin gửi lời cảm ơn sâu sắc đến giáo sư SUI-Zhen Lin vì đã cung cấp thuật giải để tác giả viết bài báo này. Cám ơn em Lê Hoàng Long, THPT Võ Nguyên Giáp, Quảng Bình vì đã chỉnh sửa LaTeX cho bài báo này. Cám ơn anh Hoàng Ngọc Thế và anh Nguyễn Ngọc Giang cùng các anh, em ở Diễn đàn Toán học VMF đã dành thời gian đọc và góp ý cho bài báo hoàn thiện hơn.

---

## Tài liệu

1. Yang Lu, *Recent advances in automated theorem proving on inequalities*, Journal of Computer Science and Technology, September 1999, Volume 14, Issue 5, pp. 434–446.
2. SHUI-Zhen Lin, *Squares polynomial decomposition*, Shengli Oilfield Advanced Training College, Dongying, Shandong, 257000, P.R. China.
3. http://diendantoanhoc.net/topic/157829-ch%E1%BB%A9ng-minh-c%C3%A1c-b%C4%91t-%C4%91a-th%E1%BB%A9c-b%E1%BA%ADc-4-ba-bi%E1%BA%BFn-th%E1%BB%B1c-tr%C3%AAn-m%C3%A1y-t%C3%ADnh
4. Trang web http://mathlinks.ro.
