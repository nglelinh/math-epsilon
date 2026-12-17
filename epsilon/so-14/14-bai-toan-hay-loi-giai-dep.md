---
layout: epsilon_article
issue_slug: "so-14"
slug: "14-bai-toan-hay-loi-giai-dep"
section: "Bài toán hay - Lời giải đẹp"
title: "Bài toán hay - Lời giải đẹp"
author: "Nguyễn Duy Liên"
pages: "164–167"
year: 2018
lang: vi
permalink: /epsilon/so-14/bai-toan-hay-loi-giai-dep/
---

*Bài viết giới thiệu 4 cách giải cho bài toán Số học tại kỳ thi Olympic Toán học Hoa Kỳ năm 2005 (USAMO 2005).*

**Bài toán (USAMO 2005).** Chứng minh rằng hệ phương trình

$$\begin{cases} x^6 + x^3 + x^3 y + y = 147^{157} \\ x^3 + x^3 y + y^2 + y + z^9 = 157^{147} \end{cases}$$

không có nghiệm nguyên $$x, y, z$$.

### Lời giải 1 (Sử dụng modulo $$19$$)

Ta có $$152 = 8 \cdot 19$$, $$157 \equiv -147 \pmod{19}$$. Bảng giá trị của $$5^n$$ ($$n \in \mathbb{N}^*$$) theo $$\pmod{19}$$:

| $$n$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ | $$6$$ | $$7$$ | $$8$$ | $$9$$ | $$10$$ | $$11$$ | $$\dots$$ |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$5^n$$ | $$5$$ | $$6$$ | $$-8$$ | $$-2$$ | $$9$$ | $$7$$ | $$-3$$ | $$4$$ | $$1$$ | $$5$$ | $$6$$ | $$\dots$$ |

Do đó $$147^{157} \equiv (-5)^{13} \equiv -5^4 \equiv 2 \pmod{19}$$ và $$157^{147} \equiv 5^3 \equiv -8 \pmod{19}$$. Cộng tương ứng hai vế của hệ phương trình và thêm $$1$$ vào hai vế, ta được:

$$(x^3 + y + 1)^2 + z^9 = 147^{157} + 157^{147} + 1.$$

Lại thấy $$147^{157} + 157^{147} + 1 \equiv -5 \pmod{19}$$, từ đó suy ra:

$$(x^3 + y + 1)^2 + z^9 \equiv -5 \pmod{19}. \qquad (1)$$

Mặt khác, theo định lý Fermat nhỏ, $$z^{18} \equiv 0, 1 \pmod{19}$$, suy ra $$z^9 \equiv -1, 0, 1 \pmod{19}$$. Để (1) xảy ra thì $$(x^3 + y + 1)^2 \equiv -4, -5, -6 \pmod{19}$$, vô lý vì với mọi số nguyên $$a$$ thì:

$$a^2 \equiv -8, -3, -2, 0, 1, 4, 5, 6, 7, 9 \pmod{19}.$$

Vậy (1) không thể xảy ra, hay hệ phương trình không có nghiệm nguyên $$x, y, z$$.

### Lời giải 2 (Sử dụng modulo $$13$$)

Cộng vế theo vế hai phương trình như trên, ta có:

$$(x^3 + y + 1)^2 + z^9 = 147^{157} + 157^{147} + 1.$$

Theo định lý Fermat nhỏ, $$a^{12} \equiv 1 \pmod{13}$$ với mọi $$a \not\equiv 0 \pmod{13}$$, nên:

$$147^{157} \equiv 4^{157} \equiv 4^1 \pmod{13}, \quad 157^{147} \equiv 1^{147} \equiv 1 \pmod{13}.$$

Suy ra $$147^{157} + 157^{147} + 1 \equiv 6 \pmod{13}$$, tức là:

$$(x^3 + y + 1)^2 + z^9 \equiv 6 \pmod{13}. \qquad (2)$$

Mặt khác, với mọi số nguyên $$a$$ thì $$a^3 \equiv -5, -1, 0, 1, 5 \pmod{13}$$. Viết phương trình đầu tiên của hệ thành:

$$(x^3 + 1)(x^3 + y) = 147^{157} \equiv 4 \pmod{13},$$

suy ra $$x^3 \not\equiv -1 \pmod{13}$$, nên chỉ có thể $$x^3 \equiv 0, 1, 5, -5 \pmod{13}$$. Tương ứng ta có $$x^3 + y \equiv 4, 2, 5, -1 \pmod{13}$$, suy ra $$(x^3 + y + 1)^2 \equiv 12, 9, 10, 0 \pmod{13}$$.

Vậy để (2) xảy ra thì $$z^9 \equiv 7, 10, 9, 6 \pmod{13}$$, vô lý vì $$z^3 \equiv -5, -1, 0, 1, 5 \pmod{13}$$ kéo theo $$z^9 \equiv 5, 12, 0, 1, 8 \pmod{13}$$. Do đó hệ phương trình vô nghiệm nguyên.

### Lời giải 3 (Sử dụng modulo $$7$$, modulo $$8$$ và định lý Mihăilescu)

Viết lại hệ phương trình dưới dạng:

$$\begin{cases} (x^3 + y)(x^3 + 1) = 147^{157} & (1) \\ (x^3 + y)(y + 1) = 157^{147} - z^9 & (2) \end{cases}$$

Từ (1) suy ra $$(x^3 + y) \mid 147^{157}$$. Ta xét ba trường hợp:

- **Trường hợp 1:** $$x^3 + y = \pm 1$$. Từ (1) suy ra $$\pm (x^3 + 1) = 147^{157}$$, cho nên $$147^{157} - 1 = x^3$$ hoặc $$147^{157} + 1 = (-x)^3$$. Điều này vô lý vì $$x$$ chẵn nên $$x^3 \equiv (-x)^3 \equiv 0 \pmod{8}$$, trong khi $$147^{157} - 1 \equiv 2 \pmod{8}$$ và $$147^{157} + 1 \equiv 4 \pmod{8}$$.
- **Trường hợp 2:** $$7 \mid (x^3 + y)$$. Từ (2) suy ra $$7 \mid (157^{147} - z^9)$$, nên $$z^9 \equiv 157^{147} \pmod{7}$$, suy ra $$z^3 \equiv 3^{49} \equiv 3 \pmod{7}$$, vô lý vì $$z^3 \equiv -1, 0, 1 \pmod{7}$$ với mọi $$z \in \mathbb{Z}$$.
- **Trường hợp 3:** $$3 \mid (x^3 + y)$$. Từ (1) suy ra $$\pm 3^k(x^3 + 1) = 147^{157}$$ ($$k \in \mathbb{Z}$$), dẫn đến $$x^3 + 1 = \pm \frac{147^{157}}{3^k}$$, cho nên:

  $$3^{157-k}\cdot 7^{2\cdot 157} + 1 = (-x)^3 \quad \text{hoặc} \quad 3^{157-k}\cdot 7^{2\cdot 157} - 1 = x^3.$$

  Suy ra $$x$$ chẵn và $$x^3 \equiv (-x)^3 \equiv 0 \pmod{8}$$. Phương trình $$3^{157-k}\cdot 7^{2\cdot 157} + 1 = (-x)^3$$ không xảy ra vì vế trái đồng dư $$2$$ hoặc $$4 \pmod{8}$$. Phương trình $$3^{157-k}\cdot 7^{2\cdot 157} - 1 = x^3$$ muốn xảy ra thì $$157 - k = 2r$$ ($$r \in \mathbb{N}^*$$), khi đó trở thành:

  $$\left(3^r \cdot 7^{157}\right)^2 - x^3 = 1,$$

  vô lý theo định lý Mihăilescu (nghiệm nguyên dương duy nhất của $$x^a - y^b = 1$$ với $$a, b > 1$$ là $$x = 3, a = 2, y = 2, b = 3$$).

### Lời giải 4 (Sử dụng modulo $$9$$, modulo $$37$$ và bổ đề LTE)

Viết lại hệ phương trình:

$$\begin{cases} (x^3 + y)(x + 1)(x^2 - x + 1) = 7^{314} 3^{157} & (1) \\ (x^3 + y)(y + 1) = (157^{49} - z^3)(157^{98} + 157^{49} z^3 + z^6) & (2) \end{cases}$$

Ta có các nhận xét:
- $$x^2 - x + 1 = (x + 1)^2 - 3(x + 1) + 3$$, suy ra $$\gcd(x + 1, x^2 - x + 1) \le 3$$.
- $$(x + 1)(x^2 - x + 1) = x^3 + 1 = 7^a \cdot 3^b$$ với $$a, b \in \mathbb{N}$$.
- $$x^2 \ge 2x$$ khi $$\lvert x \rvert \ge 2$$, tương đương $$x^2 - x + 1 \ge x$$ khi $$\lvert x \rvert \ge 2$$.

**Nếu $$\lvert x \rvert < 2$$:**
- Nếu $$x = 1$$ hoặc $$x = -1$$ thì vế trái của (1) chẵn, suy ra $$147^{157} \equiv 0 \pmod{2}$$, vô lý.
- Nếu $$x = 0$$, thay vào (1) được $$y + 1 = 147^{157}$$, suy ra $$y = 147^{157} - 1$$. Thế vào (2) được:

  $$147^{157}(147^{157} + 1) = 157^{147} - z^9.$$

  Mà $$148 \mid (147^{157} + 1)$$ và $$148 = 4 \cdot 37$$, suy ra $$37 \mid (147^{157} + 1)$$, do đó $$37 \mid (157^{147} - z^9)$$, tương đương $$z^9 \equiv 157^{147} \equiv 9^{147} \pmod{37}$$. Suy ra:

  $$1 \equiv z^{36} \equiv (9^{147})^4 \equiv 26^4 \equiv 26 \pmod{37},$$

  vô lý.

**Nếu $$\lvert x \rvert \ge 2$$:** Từ (1), nếu $$x + 1 = \pm 3^k \cdot 7^j$$ với $$j, k \ge 1$$ thì $$\lvert x^2 - x + 1 \rvert \le 3$$, không thể xảy ra. Vậy chỉ có thể $$x + 1 = \pm 3^k$$ hoặc $$\pm 7^k$$ tương ứng với $$x^2 - x + 1 = 3 \cdot 7^m$$ hoặc $$3^m$$ ($$m, k \in \mathbb{N}^*$$).

- Nếu $$x + 1 = \pm 7^k$$ thì $$(x + 1)^2 - 3(x + 1) + 3 = 3^m$$, do đó $$7^{2k} \pm 3 \cdot 7^k + 3 = 3^m$$, suy ra $$7^{2k} \equiv 0 \pmod{3}$$, vô lý.
- Nếu $$x + 1 = \pm 3^k$$ thì $$(x + 1)^2 - 3(x + 1) + 3 = 3 \cdot 7^m$$, dẫn đến $$3^{2k-1} \pm 3^k + 1 = 7^m$$, hay $$3^k(3^{k-1} \pm 1) = 7^m - 1$$. Theo bổ đề LTE:

  $$v_3\left(3^k(3^{k-1} \pm 1)\right) = v_3(7^m - 1) \implies k = 2 + v_3(m) \le 2 + \log_3 m.$$

  Vì thế:

  $$7^m - 1 = 3^k(3^{k-1} \pm 1) \le 3^{2 + \log_3 m}(3^{1 + \log_3 m} \pm 1) = 9m(3m \pm 1). \qquad (3)$$

  Với $$m > 2$$ thì (3) vô lý vì $$7^m - 1 > 9m(3m \pm 1)$$ (chứng minh bằng quy nạp). Xét $$0 \le m \le 2$$:
  - Với $$m = 2$$: phương trình $$7^2 - 1 = 3^k(3^{k-1} \pm 1)$$ không có nghiệm nguyên $$k$$.
  - Với $$m = 1$$: phương trình $$7^1 - 1 = 3^k(3^{k-1} \pm 1)$$ suy ra $$k = 1, x = -4$$. Thế vào (1), (2) ta có $$3^{155} \mid (x^3 + y)$$, nên:

    $$3^{155} \mid (157^{49} - z^3)(157^{98} + 157^{49} z^3 + z^6). \qquad (4)$$

    Để (4) đúng thì $$9$$ phải chia hết ít nhất một trong hai thừa số vế phải. Nếu $$9 \mid (157^{49} - z^3)$$ thì $$z^3 \equiv 157^{49} \equiv 4^{49} \equiv 4 \pmod{9}$$, vô lý. Nếu $$9 \mid (157^{98} + 157^{49} z^3 + z^6)$$ thì:

    $$157^{98} + 157^{49} z^3 + z^6 \equiv 7 + 4z^3 + z^6 \equiv (z^3 + 2)^2 + 3 \not\equiv 0 \pmod{9},$$

    cũng vô lý.
  - Với $$m = 0$$: suy ra $$k = 1, x = 2$$, tương tự trường hợp $$m = 1$$ cũng không tồn tại nghiệm nguyên.

Vậy trong mọi trường hợp, hệ phương trình không có nghiệm nguyên.

## Lời kết

Bốn lời giải trên cho thấy vẻ đẹp đa dạng của Số học: từ việc chọn modulo khéo léo ($$19$$ và $$13$$) đến các phép biến đổi đại số kết hợp định lý Mihăilescu và bổ đề LTE.
