---
layout: epsilon_article
issue_slug: "so-13"
slug: "20-phan-tich-binh-phuong-bang-tam-thuc-bac-hai"
section: "Đại số"
title: "Phân tích bình phương bằng tam thức bậc hai"
author: "Nguyễn Văn Huyện"
pages: "250–262"
year: 2017
lang: vi
permalink: /epsilon/so-13/phan-tich-binh-phuong-bang-tam-thuc-bac-hai/
---

*Nguyễn Văn Huyện (Thành phố Hồ Chí Minh)*

## Giới thiệu

Bài viết giới thiệu một ứng dụng nhỏ của Maple trong việc biểu diễn các bất đẳng thức thành tổng các đại lượng không âm thông qua tam thức bậc hai.

Trong chương trình giáo khoa Toán 9 chúng ta đã được giới thiệu cách giải phương trình bậc hai một ẩn dạng tổng quát thông qua phân tích

$$ax^2 + bx + c = a\left(x + \frac{b}{2a}\right)^2 + \frac{4ca - b^2}{4a}. \qquad (1)$$

Ngoài công dụng để tìm nghiệm thì đẳng thức (1) còn có ứng dụng rất lớn trong chứng minh bất đẳng thức. Chẳng hạn như bài toán dưới đây.

**Bài toán 1.** Với $$a, b, c$$ là ba số thực dương. Chứng minh rằng

$$a^2b + b^2c + c^2a \geqslant 3abc. \qquad (2)$$

*Lời giải.* Sẽ là một bài toán đơn giản nếu áp dụng bất đẳng thức AM-GM. Ở đây với ý tưởng sử dụng tam thức bậc hai chúng ta sẽ có một lời giải khá lạ mắt sau.

Trước hết viết (2) lại dưới dạng

$$b \cdot a^2 + (c^2 - 3bc)a + b^2c \geqslant 0. \qquad (3)$$

Áp dụng (1) ta biến đổi (3) thành

$$b\left(a + \frac{c^2 - 3bc}{2b}\right)^2 + \frac{4b^3c - (c^2 - 3bc)^2}{4b} \geqslant 0.$$

Giả sử $$c = \min\{a, b, c\}$$ và chú ý

$$4b^3c - (c^2 - 3bc)^2 = c\left[b^2(4b - c) - 2bc(4b - c) + c^2(4b - c)\right] = c(4b - c)(b - c)^2 \geqslant 0.$$

Bất đẳng thức được chứng minh. $$\square$$

Như vậy nếu một bất đẳng thức có dạng tam thức bậc hai với hệ số $$a > 0$$ thì ta sẽ tìm cách chỉ ra $$4ca - b^2 \geqslant 0$$ bằng các đánh giá hoặc phân tích nó thành tổng của những đại lượng không âm. Tuy nhiên công việc này không phải lúc nào cũng có thể thực hiện dễ dàng, có những bài toán mà việc phân tích $$4ca - b^2$$ sẽ vô cùng phức tạp và vất vả, nhưng đối với máy tính thì lại khác, nó chỉ đơn giản là một lệnh `factor()`. Bằng ngôn ngữ lập trình Maple tác giả đã viết một hàm `qratic()` cho phép ta thực hiện công việc một cách nhanh chóng như sau:

```maple
qratic := proc(f, x)
  local a, b, c;
  a := coeff(collect(numer(f), x), x^2);
  b := coeff(collect(numer(f), x), x);
  c := numer(f) - a*x^2 - b*x;
  subs((factor(a*(x + b/(2*a))^2) + factor((4*a*c - b^2)/(4*a)))/denom(f));
end:
```

Có thể viết đoạn mã trên trực tiếp ở Worksheet Mode của Maple hoặc lưu lại vào notepad. Ở đây tác giả lưu ở ổ C và đặt tên là `qratic.txt`. Bây giờ hãy xem cách hàm này hoạt động (lệnh `read "C:/qratic.txt"` để đọc file `qratic.txt` đã lưu).

```maple
> read "C:/qratic.txt"
> qratic(x^2 - 5*x + 3, x)
> qratic(x^2 + 4*x + 4, x)
> qratic(-3*x^2 + 4*x - 8, x)
```

Kết quả Maple trả về lần lượt là:

$$\frac{1}{4}(2x - 5)^2 - \frac{13}{4}, \qquad (x + 2)^2, \qquad -\frac{1}{3}(3x - 2)^2 - \frac{20}{3}.$$

Áp dụng cho Bài toán 1 ở trên:

```maple
> read "C:/qratic.txt"
> f := a^2*b + b^2*c + c^2*a - 3*a*b*c
> qratic(f, a)
```

Kết quả thu được:

$$\frac{1}{4}\frac{(2ab - 3bc + c^2)^2}{b} + \frac{1}{4}\frac{c(4b - c)(b - c)^2}{b}.$$

---

**Bài toán 2.** Cho $$a, b, c$$ là ba số thực dương. Chứng minh rằng

$$\frac{27a^2}{c} + \frac{(b + c)^2}{a} \geqslant 12b.$$

*Lời giải.* Dễ thấy bài toán là một tam thức bậc hai theo $$b$$, điều này gợi ý ta biểu diễn nó thành tổng các biểu thức không âm khi phân tích theo $$b$$ (gọi tắt là biểu diễn theo $$b$$) như sau:

```maple
> read "C:/qratic.txt"
> f := 27*a^2/c + (b + c)^2/a - 12*b
> qratic(f, b)
```

Kết quả Maple trả về:

$$\frac{c(-b + 6a - c)^2 + 3a(3a - 2c)^2}{ca}.$$

Tức là

$$\frac{27a^2}{c} + \frac{(b + c)^2}{a} - 12b = \frac{c(6a - b - c)^2 + 3a(3a - 2c)^2}{ca} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$9a = 2b = 6c$$. Ta có điều phải chứng minh. $$\square$$

*Nhận xét.* Một điều lưu ý rằng đối với bài toán này và kể cả các bài toán minh họa tiếp theo dưới đây đều tồn tại các lời giải rất đẹp và sơ cấp, chẳng hạn với bài toán này áp dụng bất đẳng thức Cauchy-Schwarz và AM-GM, ta có

$$\frac{27a^2}{c} + \frac{(b + c)^2}{a} \geqslant \frac{(3a + b + c)^2}{\frac{c}{3} + a} = \frac{3\left[(3a + c) + b\right]^2}{3a + c} \geqslant 12b.$$

Những chứng minh và phân tích đôi khi khá cồng kềnh trong bài chỉ là một cách nhìn khác với bất đẳng thức bằng công cụ máy tính do đó hi vọng không làm mất đi vẻ đẹp của bất đẳng thức.

---

**Bài toán 3.** *(Liu Qian Bao)* Cho $$x, y, z$$ là các số thực không âm. Chứng minh rằng

$$(y + z)^3 + 4xyz + x^2(y + z) \geqslant 2x(y + z)^2 + 3yz(y + z).$$

*Lời giải.* Biểu diễn hiệu hai vế theo $$x$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (y + z)^3 - 3*y*z*(y + z) + 4*x*y*z - 2*x*(y + z)^2 + x^2*(y + z)
> qratic(f, x)
```

Kết quả Maple:

$$\frac{(xy + xz - y^2 - z^2)^2}{y + z} + \frac{yz(-z + y)^2}{y + z}.$$

Từ đó suy ra điều phải chứng minh. $$\square$$

---

**Bài toán 4.** *(Vasile Cîrtoaje)* Với $$a, b, c$$ là ba số thực dương. Chứng minh rằng

$$F = (a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) - 1 - \frac{24(a^2 + b^2 + c^2)}{(a + b + c)^2} \geqslant 0.$$

*Lời giải.* Viết bài toán về dạng chuẩn tắc của S.O.S như sau

$$\sum \frac{(a^2 + b^2 + c^2 - 6ab + 2bc + 2ca)(a - b)^2}{ab(a + b + c)^2} \geqslant 0. \qquad (4)$$

Chú ý rằng với mọi $$k$$ ta luôn có

$$\sum k(a - b)^2(b - c)(c - a) = 0.$$

Xét

$$(a^2 + b^2 + c^2 - 6ab + 2bc + 2ca) + k(b - c)(c - a).$$

Biểu diễn theo $$a$$ ta được:

```maple
> read "C:/qratic.txt"
> f := (a^2 - 6*a*b + 2*a*c + b^2 + 2*b*c + c^2) + k*(b - c)*(c - a)
> qratic(f, a)
```

Kết quả Maple:

$$\frac{1}{4}(-bk + ck + 2a - 6b + 2c)^2 - \frac{1}{4}(k + 8)(b - c)(bk - ck + 4b).$$

Chọn $$k = -8$$ thì

$$(a^2 + b^2 + c^2 - 6ab + 2bc + 2ca) - 8(b - c)(c - a) = (a + b - 3c)^2.$$

Từ đó có thể biến đổi (4) như sau

$$\sum \frac{\left[(a^2 + b^2 + c^2 - 6ab + 2bc + 2ca) - 8(b - c)(c - a)\right](a - b)^2 + 8(a - b)^2(b - c)(c - a)}{ab(a + b + c)^2} \geqslant 0,$$

tương đương với

$$\sum \frac{(a + b - 3c)^2(a - b)^2 + 8(a - b)^2(b - c)(c - a)}{ab(a + b + c)^2} \geqslant 0,$$

hoặc

$$\sum \frac{(a + b - 3c)^2(a - b)^2}{ab(a + b + c)^2} + \sum \frac{8(a - b)^2(b - c)(c - a)}{ab(a + b + c)^2} \geqslant 0. \qquad (5)$$

Mà

$$\sum \frac{8(a - b)^2(b - c)(c - a)}{ab(a + b + c)^2} = 0,$$

cho nên (5) tương đương với

$$\sum \frac{(a + b - 3c)^2(a - b)^2}{ab(a + b + c)^2} \geqslant 0,$$

tức là

$$F = \sum \frac{(a + b - 3c)^2(a - b)^2}{ab(a + b + c)^2} \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$a = b = c$$ hoặc $$a = 2b = 2c$$ cùng các hoán vị. $$\square$$

---

**Bài toán 5.** Cho $$a, b, c, d$$ là bốn số thực bất kỳ. Chứng minh rằng

$$(a - c)^2(b - d)^2 + 4(a - b)(b - c)(c - d)(d - a) \geqslant 0.$$

*Lời giải.* Biểu diễn vế trái theo $$a$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (a - c)^2*(b - d)^2 + 4*(a - b)*(b - c)*(c - d)*(d - a)
> qratic(f, a)
```

Kết quả Maple:

$$(ab - 2ac + ad + bc - 2bd + cd)^2.$$

Đẳng thức xảy ra khi và chỉ khi $$(a - b)(c - d) + (b - c)(d - a) = 0$$. Chứng minh hoàn tất. $$\square$$

Các bài toán tiếp theo chúng ta sẽ cần đến nhiều hơn một lần phân tích.

---

**Bài toán 6.** Với $$a, b, c$$ là ba số thực. Chứng minh rằng

$$F = (a^2 + 2)(b^2 + 2)(c^2 + 2) - 3(a + b + c)^2 \geqslant 0.$$

*Lời giải.* Biểu diễn $$F$$ theo $$a$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (a^2 + 2)*(b^2 + 2)*(c^2 + 2) - 3*(a + b + c)^2
> qratic(f, a)
```

Kết quả Maple:

$$\frac{(ab^2c^2 + 2ab^2 + 2ac^2 + a - 3b - 3c)^2}{b^2c^2 + 2b^2 + 2c^2 + 1} + \frac{(c^2 + 2)(b^2 + 2)(2b^2c^2 + b^2 - 6bc + c^2 + 2)}{b^2c^2 + 2b^2 + 2c^2 + 1}.$$

Chú ý rằng

$$2b^2c^2 + b^2 - 6bc + c^2 + 2 = (b - c)^2 + 2(bc - 1)^2,$$

do đó

$$F = \frac{\left[a(b^2c^2 + 2b^2 + 2c^2 + 1) - 3b - 3c\right]^2 + (c^2 + 2)(b^2 + 2)\left[(b - c)^2 + 2(bc - 1)^2\right]}{b^2c^2 + 2b^2 + 2c^2 + 1}.$$

Dễ thấy biểu thức này không âm nên ta có điều phải chứng minh. $$\square$$

*Nhận xét.* Ta còn một cách để chứng minh $$2b^2c^2 + b^2 - 6bc + c^2 + 2 \geqslant 0$$ bằng cách biểu diễn nó theo $$b$$ như sau:

```maple
> qratic(2*b^2*c^2 + b^2 - 6*b*c + c^2 + 2, b)
```

Kết quả Maple:

$$\frac{(2bc^2 + b - 3c)^2}{2c^2 + 1} + \frac{2(c - 1)^2(c + 1)^2}{2c^2 + 1}.$$

---

**Bài toán 7.** Cho bốn số thực $$a, b, c, d$$ thỏa mãn $$ab = c^2 + 4d^2 = 4$$. Chứng minh rằng

$$(a - c)^2 + (b - d)^2 \geqslant \frac{8}{5}.$$

*Lời giải.* Lời giải sau đây của Ji Chen (Đại học Ningbo, Trung Quốc) trên diễn đàn Art of Problem Solving:

$$(a - c)^2 + (b - d)^2 + \frac{7}{20}(c^2 + 4d^2) - \frac{7}{9}ab = \frac{(5b - 12d)^2}{60} + \frac{(20a - 27c)^2}{540} + \frac{7(2a - 3b)^2}{108} > 0.$$

Thoạt nhìn thì phân tích này trông rất ảo và không biết Ji Chen đã tìm ra nó như thế nào! Nhưng nếu để ý chúng ta sẽ thấy $$P$$ là những tam thức bậc hai theo $$a, b, c$$ hoặc $$d$$ và từ đó dự đoán được con đường mà Ji Chen đã tìm ra phân tích trên.

Xét biểu thức

$$P = (a - c)^2 + (b - d)^2 + \frac{7}{20}(c^2 + 4d^2) - \frac{7}{9}ab.$$

Trước hết biểu diễn $$P$$ theo $$d$$:

```maple
> read "C:/qratic.txt"
> f := (a - c)^2 + (b - d)^2 - 7/9*a*b + 7/20*(c^2 + 4*d^2)
> qratic(f, d)
```

Kết quả Maple:

$$\frac{1}{60}(-12d + 5b)^2 + a^2 - \frac{7}{9}ab - 2ca + \frac{7}{12}b^2 + \frac{27}{20}c^2.$$

Tiếp đến biểu diễn $$a^2 - \frac{7}{9}ab - 2ca + \frac{7}{12}b^2 + \frac{27}{20}c^2$$ theo $$b$$:

```maple
> qratic(a^2 - 7/9*a*b - 2*c*a + 7/12*b^2 + 27/20*c^2, b)
```

Kết quả Maple:

$$\frac{7}{108}(-3b + 2a)^2 + \frac{1}{540}(-27c + 20a)^2.$$

Như vậy

$$P = \frac{(5b - 12d)^2}{60} + \frac{(20a - 27c)^2}{540} + \frac{7(2a - 3b)^2}{108},$$

và đây chính là phân tích của Ji Chen. $$\square$$

*Nhận xét.* Tùy thuộc vào biến ban đầu được chọn để biểu diễn mà ta có những phân tích khác nhau, ví dụ như bài này vẫn còn nhiều phân tích khác như

$$P = \frac{1}{60}(5b - 12d)^2 + \frac{1}{324}(18a - 7b - 18c)^2 + \frac{7}{1620}(10b - 9c)^2,$$

hay

$$P = \frac{1}{324}(18a - 7b - 18c)^2 + \frac{1}{89100}(275b - 324d - 126c)^2 + \frac{21}{1100}(3c - 8d)^2,$$

và nhiều kết quả khác nữa.

---

**Bài toán 8.** *(Vasile Cîrtoaje)* Cho bốn số thực tùy ý $$a, b, c, d$$. Chứng minh rằng

$$F = 6(a^2 + b^2 + c^2 + d^2) + (a + b + c + d)^2 - 12(ab + bc + cd) \geqslant 0.$$

*Lời giải.* Thực hiện tương tự như bài toán trên, ta có:

```maple
> read "C:/qratic.txt"
> f := 6*(a^2 + b^2 + c^2 + d^2) + (a + b + c + d)^2 - 12*(a*b + b*c + c*d)
> qratic(f, a)
> qratic(24/7*b^2 - 60/7*b*c + 24/7*b*d + 48/7*c^2 - 72/7*c*d + 48/7*d^2, b)
```

Kết quả Maple:
- Lần 1: $$\frac{1}{7}(7a - 5b + c + d)^2 + \frac{24}{7}b^2 - \frac{60}{7}bc + \frac{24}{7}bd + \frac{48}{7}c^2 - \frac{72}{7}cd + \frac{48}{7}d^2$$.
- Lần 2: $$\frac{3}{14}(4b - 5c + 2d)^2 + \frac{3}{2}(c - 2d)^2$$.

Vậy

$$F = \frac{1}{7}(7a - 5b + c + d)^2 + \frac{3}{14}(4b - 5c + 2d)^2 + \frac{3}{2}(c - 2d)^2 \geqslant 0.$$

Đẳng thức xảy ra khi và chỉ khi $$2a = b = c = 2d$$. Bài toán được chứng minh. $$\square$$

*Nhận xét.* Một số phân tích khác:

$$F = \frac{1}{7}(7a - 5b + c + d)^2 + \frac{3}{28}(5b - 8c + 6d)^2 + \frac{3}{4}(b - 2d)^2,$$

hay

$$F = \frac{1}{7}(7a - 5b + c + d)^2 + \frac{3}{7}(b - 3c + 4d)^2 + 3(b - c)^2.$$

---

**Bài toán 9.** *(Ukraine MO 2001)* Cho sáu số thực $$a, b, c, x, y, z$$ thỏa mãn điều kiện $$xy + yz + zx \geqslant 0$$. Chứng minh rằng

$$\left[a(y + z) + b(z + x) + c(x + y)\right]^2 \geqslant 4(ab + bc + ca)(xy + yz + zx).$$

*Lời giải.* Biểu diễn hiệu hai vế theo $$a$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (a*(y + z) + b*(z + x) + c*(x + y))^2 - 4*(a*b + b*c + c*a)*(x*y + y*z + z*x)
> qratic(f, a)
```

Kết quả Maple:

$$\frac{(ay^2 + 2ayz + az^2 - bxy - bxz - byz - bz^2 - cxy - cxz + cy^2 - cyz)^2}{(y + z)^2} + \frac{4(bz - cy)^2(xy + xz + yz)}{(y + z)^2}.$$

Đẳng thức xảy ra khi và chỉ khi $$\frac{x}{a} = \frac{y}{b} = \frac{z}{c}$$. Bài toán được chứng minh. $$\square$$

---

**Bài toán 10.** *(Vasile Cîrtoaje)* Cho $$x, y, z$$ là các số không âm và $$a, b, c$$ là ba số thực bất kỳ. Chứng minh rằng

$$\left[a(y + z) + b(z + x) + c(x + y)\right]^2 \geqslant 4(x + y + z)(xbc + yca + zab).$$

*Lời giải.* Tương tự bài trên biểu diễn hiệu hai vế theo $$a$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (a*(y + z) + b*(z + x) + c*(x + y))^2 - 4*(x + y + z)*(x*b*c + y*c*a + z*a*b)
> qratic(f, a)
```

Kết quả Maple:

$$\frac{(ay^2 + 2ayz + az^2 + bxy - bxz - byz - bz^2 - cxy + cxz - cy^2 - cyz)^2}{(y + z)^2} + \frac{4xyz(b - c)^2(x + y + z)}{(y + z)^2}.$$

Từ đó suy ra điều phải chứng minh. $$\square$$

---

**Bài toán 11.** Cho $$x, y, z$$ là ba số thực dương. Chứng minh rằng

$$\sqrt{\frac{y^2 + z^2}{2x^2 + yz}} \geqslant \frac{\sqrt{6}(y^2 + z^2)}{2(x^2 + y^2 + z^2)}.$$

*Lời giải.* Bài này có một chút khác biệt so với các bài toán trước, ta không thể biểu diễn nó theo $$x, y$$ hay theo $$z$$ được mà phải biểu diễn theo $$x^2$$. Bình phương hai vế và giản ước cho $$y^2 + z^2 > 0$$ bất đẳng thức trở thành

$$2(x^2 + y^2 + z^2)^2 \geqslant 3(y^2 + z^2)(2x^2 + yz).$$

Ta có:

```maple
> read "C:/qratic.txt"
> f := 2*(x^2 + y^2 + z^2)^2 - 3*(y^2 + z^2)*(2*x^2 + y*z)
> qratic(f, x^2)
```

Kết quả Maple:

$$\frac{1}{2}(2x^2 - y^2 - z^2)^2 + \frac{3}{2}(y^2 + z^2)(y - z)^2.$$

Từ đó suy ra điều phải chứng minh. $$\square$$

*Nhận xét.* Từ bài này có thể suy ra

$$\sqrt{\frac{x^2 + y^2}{2z^2 + xy}} + \sqrt{\frac{y^2 + z^2}{2x^2 + yz}} + \sqrt{\frac{z^2 + x^2}{2y^2 + zx}} \geqslant \sqrt{6}.$$

---

**Bài toán 12.** *(Phạm Kim Hùng)* Cho $$a, b, c$$ là ba số thực không âm thỏa mãn $$a + b + c = 2$$. Chứng minh rằng

$$\frac{bc}{a^2 + 1} + \frac{ca}{b^2 + 1} + \frac{ab}{c^2 + 1} \leqslant 1.$$

*Lời giải.* Bài toán này ban đầu được anh Phạm Kim Hùng giới thiệu ở mục bất đẳng thức chưa có lời giải của diễn đàn toán học Mathlinks (hiện nay là [Art of Problem Solving](http://artofproblemsolving.com/community/c6h57558)) và nhận được một số lời giải rất *cơ bắp* của các thành viên trên diễn đàn khi đó. Năm 2009, trong quyển sách *“Bất đẳng thức và những lời giải hay”*, anh Võ Quốc Bá Cẩn đã đưa ra chứng minh đẹp mắt hơn khi chỉ ra đánh giá

$$\frac{bc}{a^2 + 1} \leqslant \frac{bc(b + c)}{ab(a + b) + bc(b + c) + ca(c + a)}, \qquad (6)$$

bằng cách sử dụng bất đẳng thức AM-GM kết hợp với việc chia trường hợp. Tuy nhiên nếu để ý chúng ta sẽ thấy (6) chính là một tam thức bậc hai theo $$a$$ và do đó ta có thể áp dụng hàm `qratic()` như sau.

Nếu $$bc = 0$$ thì bất đẳng thức trở thành đẳng thức. Xét $$bc > 0$$, thuần nhất hai vế đồng thời giản ước cho $$bc$$ bất đẳng thức (6) trở thành

$$\left[4a^2 + (a + b + c)^2\right](b + c) \geqslant 4\left[ab(a + b) + bc(b + c) + ca(c + a)\right].$$

Biểu diễn hiệu hai vế theo $$a$$, ta được:

```maple
> read "C:/qratic.txt"
> f := (4*a^2 + (a + b + c)^2)*(b + c) - 4*(a*b*(a + b) + b*c*(b + c) + c*a*(c + a))
> qratic(f, a)
```

Kết quả Maple:

$$\frac{(ab + ac - b^2 + 2bc - c^2)^2}{b + c} + \frac{4bc(b - c)^2}{b + c}.$$

Đẳng thức xảy ra khi và chỉ khi $$a = b = 1, c = 0$$ cùng các hoán vị. Chứng minh hoàn tất. $$\square$$

---

**Bài toán 13.** *(Nguyễn Hoàng Thuận)* Cho ba số thực $$a, b, c$$ thỏa mãn điều kiện $$a^2 + b^2 + c^2 > 0$$. Chứng minh rằng

$$F = \left(1 + \frac{2a^2 + bc}{b^2 + c^2}\right)\left(1 + \frac{2b^2 + ca}{c^2 + a^2}\right)\left(1 + \frac{2c^2 + ab}{a^2 + b^2}\right) - \frac{9}{2} \geqslant 0. \qquad (7)$$

*Lời giải.* Đặt $$p = a + b + c$$, $$q = ab + bc + ca$$ và $$r = abc$$ đồng thời viết (7) lại như sau

$$2\prod (2a^2 + b^2 + bc + c^2) \geqslant 9(a^2 + b^2)(b^2 + c^2)(c^2 + a^2),$$

hay là

$$2\left[8r^2 - p(p^2 + 2q)r + 2p^6 - 10p^4q + 17p^2q^2 - 9q^3\right] \geqslant 9\left[p^2q^2 - 2q^3 - 2p(p^2 - 2q)r - r^2\right],$$

hoặc

$$25r^2 + 8p(2p^2 - 5q)r + 4p^6 - 20p^4q + 25p^2q^2 \geqslant 0.$$

Biểu diễn vế trái theo $$r$$, ta được:

```maple
> read "C:/qratic.txt"
> f := 25*r^2 + 8*p*(2*p^2 - 5*q)*r + 4*p^6 - 20*p^4*q + 25*p^2*q^2
> qratic(f, r)
```

Kết quả Maple:

$$\frac{1}{25}(8p^3 - 20pq + 25r)^2 + \frac{9}{25}p^2(2p^2 - 5q)^2.$$

Bài toán được chứng minh. $$\square$$

*Nhận xét.* Từ lời giải trên thu được

$$F = \frac{\left(8\sum a^3 + 4\sum ab(a + b) + 13abc\right)^2 + 9(a + b + c)^2\left(2\sum a^2 - \sum bc\right)^2}{50(a^2 + b^2)(b^2 + c^2)(c^2 + a^2)}.$$

---

**Bài toán 14.** Cho ba số thực dương $$a, b, c$$ thỏa mãn điều kiện $$a^2 + b^2 + c^2 = 1$$. Tìm giá trị lớn nhất của biểu thức

$$ab + bc + 2ca.$$

*Lời giải.* Bản chất của bài toán là tìm hằng số $$k$$ lớn nhất để bất đẳng thức sau luôn đúng

$$a^2 + b^2 + c^2 \geqslant k(ab + bc + 2ca).$$

Ta có:

```maple
> read "C:/qratic.txt"
> f := a^2 + b^2 + c^2 - k*(a*b + b*c + 2*c*a)
> qratic(f, a)
> qratic(-b*c*k + b^2 + c^2 - 1/4*b^2*k^2 - b*c*k^2 - c^2*k^2, b)
```

Kết quả Maple:
- Lần 1: $$\frac{1}{4}(-bk - 2ck + 2a)^2 - bck + b^2 + c^2 - \frac{1}{4}b^2k^2 - bck^2 - c^2k^2$$.
- Lần 2: $$-\frac{1}{4}\frac{(bk^2 + 2ck^2 + 2ck - 4b)^2}{(k - 2)(k + 2)} + \frac{2c^2(k + 1)(k^2 + 2k - 2)}{(k - 2)(k + 2)}$$.

Như vậy ta cần chọn $$k$$ sao cho hệ sau thỏa mãn:

$$\begin{cases} k > 0 \\ k - 2 < 0 \\ k^2 + 2k - 2 = 0 \end{cases}$$

Tức $$k = \sqrt{3} - 1$$. Bây giờ kiểm tra lại:

```maple
> read "C:/qratic.txt"
> f := a^2 + b^2 + c^2 - (sqrt(3) - 1)*(a*b + b*c + 2*c*a)
> qratic(f, a)
```

Kết quả Maple:

$$\frac{1}{4}(\sqrt{3}b + 2\sqrt{3}c - 2a - b - 2c)^2 + \frac{1}{2}\sqrt{3}(\sqrt{3}c - b - c)^2.$$

Vậy

$$ab + bc + 2ca \leqslant \frac{1}{\sqrt{3} - 1}(a^2 + b^2 + c^2) = \frac{1 + \sqrt{3}}{2}(a^2 + b^2 + c^2).$$

Đẳng thức xảy ra khi $$c = a = \frac{1 + \sqrt{3}}{2}b$$. Cho $$a^2 + b^2 + c^2 = 1$$ ta thu được bài toán ban đầu. $$\square$$

---

**Bài toán 15.** Cho $$a, b, c, d$$ là bốn số thực không âm. Chứng minh rằng

$$(a + b + c)^2(b + c + d)^2 \geqslant 4(a + b)(b + c)^2(c + d).$$

*Lời giải.* Bài toán này có một chút khác biệt:

```maple
> read "C:/qratic.txt"
> f := (a + b + c)^2*(b + c + d)^2 - 4*(a + b)*(b + c)^2*(c + d)
> qratic(f, d)
> qratic(f, a)
```

Kết quả Maple:
- Theo $$d$$: $$\frac{(a^2b + a^2c + a^2d + 2abd + 2acd - b^3 - b^2c + b^2d + bc^2 + 2bcd + c^3 + c^2d)^2}{(a + b + c)^2} + \frac{4a(b + c)^2(a + b)(ab + b^2 - c^2)}{(a + b + c)^2}$$.
- Theo $$a$$: $$\frac{(ab^2 + 2abc + 2abd + ac^2 + 2acd + ad^2 + b^3 + b^2c - bc^2 + bd^2 - c^3 + cd^2)^2}{(b + c + d)^2} - \frac{4d(c + d)(b + c)^2(b^2 - c^2 - cd)}{(b + c + d)^2}$$.

Từ đây dễ thấy:
- Nếu $$b^2 \geqslant c^2$$ thì `qratic(f, d)` $$\geqslant 0$$.
- Nếu $$b^2 \leqslant c^2$$ thì `qratic(f, a)` $$\geqslant 0$$.

Tóm lại, trong mọi trường hợp bài toán đều được chứng minh. $$\square$$

---

## Bài tập rèn luyện

Để kết thúc bài viết xin giới thiệu một số bài tập để bạn đọc rèn luyện.

**Bài tập 1.** Với $$a, b, c$$ là ba số thực dương. Tìm giá trị nhỏ nhất của biểu thức *(13/2/2017 là ngày phát hành số báo cuối cùng của Epsilon)*

$$\frac{13a^2 + 2b^2 + 2017c^2}{ab + bc + ca}.$$

**Bài tập 2.** Cho $$a, b, c$$ là ba số thực không âm sao cho $$a + b + c > 0$$.
- a) *(Vasile Cîrtoaje)* Chứng minh rằng

$$\sqrt{\frac{a^3}{a^3 + (b + c)^3}} \geqslant \frac{a^2}{a^2 + b^2 + c^2}.$$

- b) *(Võ Quốc Bá Cẩn)* Chứng minh rằng

$$\frac{a^2}{3a^2 + (b + c)^2} \leqslant \frac{a}{a + b + c}.$$

- c) *(Nguyễn Văn Huyện)* Chứng minh rằng

$$\frac{a^2}{8a^2 + (b + c)^2} \leqslant \frac{a}{4(a + b + c)}.$$

**Bài tập 3.** *(Liu Qian Bao)* Cho $$x, y, z$$ là các số thực không âm. Chứng minh các bất đẳng thức sau đây:
- a) $$25x^2(y + z) + (y + z)^3 + 21yz(y + z) \geqslant 10x(y + z)^2 + 6xyz.$$
- b) $$(2x^2 + y^2 + z^2)(y + z) \geqslant 2x(y + z)^2 + \frac{1}{2}\sqrt{3(y - z)^2(2x^2 + y^2 + z^2)}.$$

**Bài tập 4.** Với $$a, b, c$$ là ba số thực bất kỳ. Hãy chứng minh

$$(a^2 + b^2 + c^2)^3 \geqslant 2(a - b)^2(b - c)^2(c - a)^2.$$

**Bài tập 5.** Với $$a, b, c$$ là ba số thực. Chứng minh rằng

$$(a^2 + 3)(b^2 + 3)(c^2 + 3) \geqslant 4(a + b + c + 1)^2.$$

**Bài tập 6.** Tìm hằng số dương $$k$$ lớn nhất để bất đẳng thức

$$a^2 + b^2 + c^2 + d^2 \geqslant k(ab + bc + cd)$$

luôn đúng với mọi số thực $$a, b, c, d$$ bất kỳ.

**Bài tập 7.** *(V. N. Murty)* Cho bốn số thực $$a, b, x, y$$ thỏa mãn điều kiện $$ay - bx = 1$$. Chứng minh rằng

$$a^2 + b^2 + x^2 + y^2 + ax + by \geqslant \sqrt{3}.$$

**Bài tập 8.** *(Liu Qian Bao)* Với $$a, b, c, d$$ là bốn số thực. Đặt $$a + b + c + d = 4u$$, $$abc + abd + acd + bcd = 4w^3$$, $$ab + ac + bc + ad + bd + cd = 6v^2$$ và $$abcd = t^4$$. Chứng minh rằng

$$3v^2 - 4uw^3 + t^4 \geqslant 0.$$

**Bài tập 9.** Với $$a, b, c, d, e$$ là các số thực bất kỳ. Chứng minh rằng

$$5(a^2 + b^2 + c^2 + d^2) + (a + b + c + d + e)^2 \geqslant (5 + \sqrt{5})(ab + bc + cd + de + ea).$$

*(Lưu ý: nguyên văn đề in nhầm một số hạng ở vế trái và vế phải; bản chuẩn đối xứng vòng 5 biến là $$5(a^2 + b^2 + c^2 + d^2 + e^2) + (a + b + c + d + e)^2 \geqslant (5 + \sqrt{5})(ab + bc + cd + de + ea)$$ hoặc dạng tương đương theo nguồn.)*

**Bài tập 10.** Cho sáu số thực $$a, b, c, x, y, z$$ bất kỳ. Chứng minh các bất đẳng thức sau:
- *(Titu Andreescu)* $$4(a^2 + x^2)(b^2 + y^2)(c^2 + z^2) \geqslant 3(xbc + zab + yca)^2.$$
- *(Vasile Cîrtoaje)* $$ax + by + cz + \sqrt{2(a^2 + b^2 + c^2)(x^2 + y^2 + z^2)} \geqslant \frac{2}{3}(a + b + c)(x + y + z).$$
