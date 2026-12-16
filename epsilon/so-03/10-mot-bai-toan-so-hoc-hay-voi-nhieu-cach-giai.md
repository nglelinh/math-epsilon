---
layout: epsilon_article
issue_slug: "so-03"
slug: "10-mot-bai-toan-so-hoc-hay-voi-nhieu-cach-giai"
section: "Olympic & Toán sơ cấp"
title: "Một bài toán số học hay với nhiều cách giải"
author: "Nguyễn Duy Liên"
pages: "175–180"
year: 2015
lang: vi
permalink: /epsilon/so-03/mot-bai-toan-so-hoc-hay-voi-nhieu-cach-giai/
---

*Nguyễn Duy Liên (THPT Chuyên Vĩnh Phúc)*

## Lời giới thiệu

Giải được bài toán Số học hay và khó, ta đã cảm thấy thích thú rồi. Nhưng nếu một bài toán Số học hay và khó mà giải được bằng nhiều cách, mà từ đó ta có thể giải được hay tạo ra một số bài toán cùng lớp bài toán đó, thì niềm vui còn nhân lên nhiều lần. Bài viết này, tôi xin giới thiệu với các bạn 5 cách giải cho bài toán số 6 về Số học khá hay và khó trong kỳ thi Olympic Toán học Quốc tế (IMO) lần thứ 42 tại Hoa Kỳ.

Chúng ta cùng bắt đầu với bài toán đó nhé.

**Bài toán.** Cho các số nguyên dương $$a, b, c, d$$ với $$a > b > c > d > 0$$. Giả sử

$$ac + bd = (b + d + a - c)(b + d - a + c).$$

Chứng minh rằng $$ab + cd$$ không phải là số nguyên tố.

---

**Lời giải 1.** Giả sử rằng $$ab + cd$$ là số nguyên tố. Ta có

$$ab + cd = (a + d)c + (b - c)a = m \cdot \gcd(a + d, b - c) \qquad (*)$$

(với $$m$$ là số nguyên dương và $$\gcd(a + d, b - c)$$ là ước số chung lớn nhất của $$a + d$$ và $$b - c$$).

Từ $$(*)$$ suy ra $$m = 1$$ hoặc $$\gcd(a + d, b - c) = 1$$.

- **Trường hợp 1:** $$m = 1$$ thì

$$\gcd(a + d, b - c) = ab + cd > ab + cd - (a - b + c + d) = (a + d)(c - 1) + (b - c)(a + 1) \ge \gcd(a + d, b - c),$$

điều này dẫn tới vô lý.

- **Trường hợp 2:** $$\gcd(a + d, b - c) = 1$$. Ta có

$$ac + bd = (a + c)b - (b - c)a.$$

Kết hợp với đề bài $$ac + bd = (b + d + a - c)(b + d - a + c)$$, ta được:

$$(a + c)b - (b - c)a = (b + d + a - c)(b + d - a + c).$$

Suy ra

$$(a + d)(a - c - d) = (b - c)(b + c + d) \qquad (**).$$

Từ đẳng thức $$(**)$$ tồn tại số nguyên dương $$k$$ sao cho:

$$a - c - d = k(b - c) \quad \text{và} \quad b + c + d = k(a + d),$$

từ đó suy ra:

$$a + b = k(a + b - c + d) \iff k(c - d) = (k - 1)(a + b).$$

Kết hợp với $$a > b > c > d > 0$$ ta có:
- Nếu $$k = 1 \implies c = d$$, vô lý.
- Nếu $$k \ge 2$$ thì $$2 \ge \frac{k}{k - 1} = \frac{a + b}{c - d} > 2$$, vô lý.

Từ sự vô lý của các trường hợp 1 và 2, nên $$ab + cd$$ không phải là số nguyên tố.

---

**Lời giải 2.** Theo đề bài $$ac + bd = (b + d + a - c)(b + d - a + c)$$, biến đổi ta được

$$a^2 - ac + c^2 = b^2 + bd + d^2 \qquad (1).$$

Xét tứ giác $$ABCD$$ với $$AB = a, BC = d, CD = b, DA = c$$; $$\widehat{BAD} = 60^\circ$$; $$\widehat{BCD} = 120^\circ$$. Rõ ràng tứ giác $$ABCD$$ tồn tại (qua việc dựng hình).

Gọi $$\widehat{ABC} = \alpha \implies \widehat{ADC} = 180^\circ - \alpha$$.

Áp dụng định lý hàm số côsin trong hai tam giác $$BAD$$ và $$BCD$$, ta có

$$BD^2 = a^2 + c^2 - 2ac \cos \widehat{BAD} = b^2 + d^2 - 2bd \cos \widehat{BCD}.$$

Suy ra hằng đẳng thức $$(1)$$.

Áp dụng định lý hàm số côsin trong hai tam giác $$ABC$$ và $$ACD$$, ta có

$$AC^2 = a^2 + d^2 - 2ad \cos \alpha = b^2 + c^2 + 2bc \cos \alpha.$$

Suy ra

$$2\cos\alpha = \frac{a^2 + d^2 - b^2 - c^2}{ad + bc}$$

và

$$AC^2 = a^2 + d^2 - ad \cdot \frac{a^2 + d^2 - b^2 - c^2}{ad + bc} = \frac{(ab + cd)(ac + bd)}{ad + bc}.$$

Tứ giác $$ABCD$$ nội tiếp đường tròn, theo định lý Ptôlêmê ta có

$$(AC \cdot BD)^2 = (ab + cd)^2,$$

suy ra

$$(ac + bd)(a^2 - ac + c^2) = (ab + cd)(ad + bc) \qquad (2).$$

Từ $$a > b > c > d > 0$$, ta suy ra được

$$ab + cd > ac + bd > ad + bc \qquad (3).$$

Giả sử rằng $$ab + cd$$ là số nguyên tố. Từ $$(3)$$ ta thấy hai số $$ab + cd$$ và $$ac + bd$$ nguyên tố cùng nhau. Cho nên từ đẳng thức $$(2)$$ ta có $$ac + bd$$ chia hết $$ad + bc$$, theo $$(3)$$ điều này vô lý. Nên $$ab + cd$$ không phải là số nguyên tố.

---

**Lời giải 3.** Từ $$a > b > c > d > 0$$, ta suy ra

$$ab + cd > ac + bd > ad + bc \qquad (3).$$

Theo đầu bài $$ac + bd = (b + d + a - c)(b + d - a + c)$$ nên ta có

$$a^2 - ac + c^2 = b^2 + bd + d^2 \qquad (4).$$

Do vậy:

$$(ab + cd)(ad + bc) = ac(b^2 + bd + d^2) + bd(a^2 - ac + c^2) \qquad (5).$$

Từ $$(4)$$ và $$(5)$$, suy ra

$$(ab + cd)(ad + bc) = (ac + bd)(a^2 - ac + c^2) \qquad (6).$$

Giả sử rằng $$ab + cd$$ là số nguyên tố. Từ $$(3)$$ ta thấy hai số $$ab + cd$$ và $$ac + bd$$ nguyên tố cùng nhau. Cho nên từ đẳng thức $$(6)$$ ta có $$ac + bd$$ chia hết $$ad + bc$$, theo $$(3)$$ vô lý. Nên $$ab + cd$$ không phải là số nguyên tố.

---

**Lời giải 4.** Theo đề bài $$ac + bd = (b + d + a - c)(b + d - a + c)$$, biến đổi ta được

$$a^2 - ac + c^2 = b^2 + bd + d^2 \qquad (7).$$

Giả sử rằng $$ab + cd$$ là số nguyên tố, đặt $$ab + cd = p \implies ab \equiv -cd \pmod{p}$$. Kết hợp với $$(7)$$ ta có

$$0 = b^2(a^2 - ac + c^2) - b^2(b^2 + bd + d^2) \equiv c^2 d^2 + bc^2 d + b^2 c^2 - b^4 - b^3 d - b^2 d^2$$

(hay xét $$b^2(a^2 - ac + c^2) + \dots$$) và rút gọn ta được

$$(b^2 + c^2)(b^2 + bd + d^2) \equiv 0 \pmod{p} \qquad (8).$$

Từ $$(8)$$ suy ra $$b^2 + c^2 \equiv 0 \pmod{p}$$ hoặc $$b^2 + bd + d^2 \equiv 0 \pmod{p}$$.

- **Trường hợp 1.** $$b^2 + c^2 \equiv 0 \pmod{p}$$. Do $$0 < b^2 + c^2 < 2(ab + cd) = 2p \implies b^2 + c^2 = p$$, nên ta suy ra

$$b^2 + c^2 = ab + cd \iff b(a - b) = c(c - d),$$

dẫn tới

$$c(c - d) \equiv 0 \pmod{b} \qquad (9).$$

Theo giả thiết $$ab + cd$$ là số nguyên tố cho nên hai số $$(b, c) = 1$$, do đó từ $$(9)$$ suy ra $$c - d \equiv 0 \pmod{b}$$, vô lý vì $$0 < c - d < b$$.

- **Trường hợp 2.** $$b^2 + bd + d^2 \equiv 0 \pmod{p}$$. Điều này tương đương với $$a^2 - ac + c^2 \equiv 0 \pmod{p}$$, mà

$$0 < a^2 - ac + c^2 < 2(ab + cd) = 2p,$$

nên ta suy ra được $$a^2 - ac + c^2 = p = ab + cd$$. Do đó, ta có

$$\begin{cases} a^2 - ac + c^2 = ab + cd \\ b^2 + bd + d^2 = ab + cd \end{cases} \iff \begin{cases} c(c - d) = ab + ac - a^2 \\ d(c - d) = b^2 + bd - ab \end{cases} \implies \begin{cases} a \mid c(c - d) \\ b \mid d(c - d) \end{cases} \qquad (10).$$

Mà $$ab + cd$$ là số nguyên tố cho nên $$(a, c) = 1$$ và $$(b, d) = 1$$, nên từ $$(10)$$ suy ra

$$\begin{cases} a \mid c - d \\ b \mid c - d \end{cases}$$

điều này vô lý vì $$0 < c - d < b < a$$.

Từ sự vô lý của các trường hợp 1 và 2, nên $$ab + cd$$ không phải là số nguyên tố.

---

**Lời giải 5.** Theo đề bài $$ac + bd = (b + d + a - c)(b + d - a + c)$$ suy ra

$$a + b - c + d \mid ac + bd \implies a + b - c + d \mid ac + bd + a(a + b - c + d),$$

hay

$$a + b - c + d \mid a^2 + bd + ab + ad = (a + b)(a + d).$$

Giả sử $$(a + b - c + d, a + d) = 1 \implies a + b - c + d \mid a + b$$.

Đặt $$a + b = k(a + b - c + d)$$ $$(11)$$ với $$k$$ là số nguyên dương.

- Nếu $$k = 1$$, từ $$(11) \implies a + b = a + b - c + d \implies c = d$$, vô lý.
- Nếu $$k \ge 2$$, từ $$(11)$$ ta suy ra $$a + b = k(a + b - c + d) \ge 2(a + b - c + d) > a + b$$, điều này vô lý do $$a > b > c > d > 0$$.

Vậy $$(a + b - c + d, a + d) \ne 1$$.

Giả sử có số nguyên tố $$p$$ sao cho $$p \mid (a + b - c + d, a + d)$$. Ta có

$$\begin{cases} p \mid a + d \\ p \mid b - c \end{cases} \iff \begin{cases} a \equiv -d \pmod{p} \\ b \equiv c \pmod{p} \end{cases}$$

dẫn tới

$$ab \equiv -cd \pmod{p} \iff ab + cd \equiv 0 \pmod{p}.$$

Mà $$ab + cd > p$$ cho nên $$ab + cd$$ không phải là số nguyên tố, nó là hợp số.

---

Từ những cách giải trên các bạn vận dụng vào giải các bài toán tương tự sau đây nhé.

**Bài 1.** Chứng minh rằng nếu $$a^2 + ac - c^2 = b^2 + bd - d^2$$ với các số nguyên dương $$a > b > c > d > 0$$ thì $$ab + cd$$ không phải là số nguyên tố.

**Bài 2.** Cho các số nguyên dương $$a, b, c, d$$ với $$a > b > c > d > 0$$ thoả mãn điều kiện $$a + b - c + d \mid ac + bd$$. Chứng minh rằng $$a^n b^m + c^m d^n$$ không phải là số nguyên tố (trong đó $$m, n$$ là những số nguyên dương và $$n$$ là số lẻ).

**Bài 3.** Cho các số nguyên dương $$a, b, c, d$$ và số nguyên tố $$p$$ thoả mãn hệ thức $$\frac{1}{p} = \frac{a^p + b^p}{c^p + d^p}$$ (hoặc $$\frac{a^p + b^p}{c^p + d^p}$$ theo đề bài). Chứng minh rằng $$a + b + c + d$$ chia hết cho $$p^{p-1}$$.

Và các bài toán trên liệu có bao nhiêu cách giải, các bạn hãy tìm tòi và suy nghĩ cùng tôi.
