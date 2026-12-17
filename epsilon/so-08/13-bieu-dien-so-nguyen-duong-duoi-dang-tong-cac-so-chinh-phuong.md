---
layout: epsilon_article
issue_slug: "so-08"
slug: "13-bieu-dien-so-nguyen-duong-duoi-dang-tong-cac-so-chinh-phuong"
section: "Toán sơ cấp"
title: "Biểu diễn số nguyên dương dưới dạng tổng các số chính phương"
author: "Hoàng Cao Phong"
pages: "125–132"
year: 2016
lang: vi
permalink: /epsilon/so-08/bieu-dien-so-nguyen-duong-duoi-dang-tong-cac-so-chinh-phuong/
---

*Hoàng Cao Phong*

Chuyên đề nghiên cứu bài toán Waring trong trường hợp $$k = 2$$, chứng minh $$g(2) = 4$$ (mọi số nguyên dương đều biểu diễn được dưới dạng tổng của không quá 4 số chính phương) và trả lời trọn vẹn câu hỏi: *Những số nguyên dương nào biểu diễn được dưới dạng tổng của 2 hoặc 3 số chính phương?*

## 1. Giới thiệu

Năm 1632, Albert Girard nêu nhận định rằng mọi số nguyên tố lẻ đồng dư $$1 \pmod 4$$ đều là tổng của hai số chính phương (công bố năm 1634). Pierre de Fermat gửi khẳng định này cho Marin Mersenne năm 1640, và lời giải đầu tiên được Leonhard Euler công bố năm 1747. Từ đó nảy sinh câu hỏi tự nhiên: tìm số nguyên dương $$n$$ nhỏ nhất sao cho mọi số nguyên dương đều biểu diễn được thành tổng của không quá $$n$$ số chính phương — đây chính là trường hợp $$k = 2$$ của bài toán Waring.

## 2. Tổng của hai số chính phương

**Bổ đề 2.1.** *Cho $$p$$ là số nguyên tố thỏa mãn $$p \equiv 3 \pmod 4$$. Nếu $$x^2 + y^2 \vdots p$$ thì $$x \vdots p$$ và $$y \vdots p$$.*

**Chứng minh.** Giả sử ngược lại $$\gcd(x, p) = \gcd(y, p) = 1$$. Từ $$x^2 \equiv -y^2 \pmod p$$, nâng lên lũy thừa $$\frac{p-1}{2}$$ và dùng định lý Fermat nhỏ:

$$1 \equiv x^{p-1} \equiv (-1)^{\frac{p-1}{2}} y^{p-1} \equiv -1 \pmod p,$$

vô lý vì $$p > 2$$. Vậy $$x \vdots p$$ và $$y \vdots p$$. $$\blacksquare$$

**Định lý 2.1 (Định lý Fermat về tổng hai số chính phương).** *Số nguyên tố $$p$$ biểu diễn được dưới dạng tổng hai số chính phương khi và chỉ khi $$p \not\equiv 3 \pmod 4$$.*

**Chứng minh.**
- Nếu $$p \equiv 3 \pmod 4$$ mà $$p = x^2 + y^2$$ thì theo Bổ đề 2.1, $$p \mid x$$ và $$p \mid y$$, suy ra $$p^2 \mid p$$, vô lý.
- Nếu $$p = 2$$ thì $$2 = 1^2 + 1^2$$.
- Nếu $$p \equiv 1 \pmod 4$$ thì $$-1$$ là số chính phương modulo $$p$$, tức tồn tại $$a \in \mathbb{N}$$ sao cho $$a^2 \equiv -1 \pmod p$$. Đặt $$q = \lfloor \sqrt{p} \rfloor$$ và xét $$(q+1)^2 > p$$ số có dạng $$x + ay$$ với $$0 \le x, y \le q$$. Theo nguyên lý Dirichlet, tồn tại hai cặp $$(x_1, y_1) \neq (x_2, y_2)$$ sao cho $$x_1 + ay_1 \equiv x_2 + ay_2 \pmod p$$, suy ra:

$$(x_1 - x_2)^2 \equiv -a^2(y_1 - y_2)^2 \cdot (-1) \text{?}$$

Chính xác: $$x_1 - x_2 \equiv -a(y_1 - y_2) \pmod p \implies (x_1 - x_2)^2 + (y_1 - y_2)^2 \equiv (a^2 + 1)(y_1 - y_2)^2 \equiv 0 \pmod p$$. Vì $$0 < (x_1 - x_2)^2 + (y_1 - y_2)^2 \le 2q^2 < 2p$$, nên tổng này chỉ có thể bằng $$p$$. $$\blacksquare$$

**Bổ đề 2.2 (Đồng nhất thức Brahmagupta–Fibonacci).** *Tích của hai số là tổng hai số chính phương cũng là tổng hai số chính phương:*

$$(a^2 + b^2)(c^2 + d^2) = (ac + bd)^2 + (ad - bc)^2.$$

**Định lý 2.2.** *Cho $$n = 2^r \prod p_i^{s_i} \prod q_i^{t_i}$$ với $$p_i \equiv 1 \pmod 4$$ và $$q_i \equiv 3 \pmod 4$$ là các số nguyên tố phân biệt. Khi đó $$n$$ biểu diễn được dưới dạng tổng hai số chính phương khi và chỉ khi $$t_i$$ chẵn với mọi $$i$$.*

**Chứng minh.**
- *Chiều thuận:* Nếu $$n = x^2 + y^2$$ và tồn tại $$t_i$$ lẻ, xét $$q = q_i$$ và viết $$n = q^t b$$ với $$\gcd(b, q) = 1$$. Áp dụng liên tiếp Bổ đề 2.1, ta chia cả $$x, y$$ cho $$q$$ được $$\frac{t-1}{2}$$ lần cho đến khi thu được $$q(x_k^2 + y_k^2) = b$$, mâu thuẫn với $$\gcd(b, q) = 1$$.
- *Chiều đảo:* Nếu mọi $$t_i$$ chẵn, đặt $$m = 2^r \prod p_i^{s_i}$$ và $$h = \prod q_i^{t_i / 2}$$. Do $$2$$ và mọi $$p_i$$ đều là tổng hai số chính phương, theo Bổ đề 2.2 ta có $$m = x^2 + y^2$$. Khi đó $$n = m h^2 = (xh)^2 + (yh)^2$$. $$\blacksquare$$

## 3. Tổng của bốn số chính phương

**Bổ đề 3.1 (Đồng nhất thức bốn số chính phương của Euler).** *Đặt $$D = \{n \in \mathbb{N} \mid n = x^2 + y^2 + z^2 + t^2,\; x, y, z, t \in \mathbb{N}\}$$. Nếu $$m, n \in D$$ thì $$mn \in D$$:*

$$(a^2+b^2+c^2+d^2)(e^2+f^2+g^2+h^2) = (ae+bf+cg+dh)^2 + (af-be+ch-dg)^2 + (ag-bh-ce+df)^2 + (ah+bg-cf-de)^2.$$

**Bổ đề 3.2.** *Với mọi số nguyên tố lẻ $$p$$, tồn tại $$1 \le k < p$$ sao cho $$kp \in D$$.*

**Chứng minh.** Xét hai tập $$A = \{x^2 \bmod p \mid 0 \le x \le \frac{p-1}{2}\}$$ và $$B = \{(-y^2 - 1) \bmod p \mid 0 \le y \le \frac{p-1}{2}\}$$. Mỗi tập có $$\frac{p+1}{2}$$ phần tử phân biệt theo modulo $$p$$. Vì $$\lvert A \rvert + \lvert B \rvert = p + 1 > p$$, tồn tại $$x, y \in \{0, 1, \dots, \frac{p-1}{2}\}$$ sao cho $$x^2 \equiv -y^2 - 1 \pmod p$$, tức $$kp = x^2 + y^2 + 1^2 + 0^2 \in D$$. Hơn nữa $$kp \le \frac{(p-1)^2}{2} + 1 < p^2$$, nên $$1 \le k < p$$. $$\blacksquare$$

**Định lý 3.1.** *Mọi số nguyên tố $$p$$ đều thuộc $$D$$.*

**Chứng minh.** Với $$p = 2 = 1^2 + 1^2 + 0^2 + 0^2 \in D$$. Với $$p$$ lẻ, tập $$M = \{1 \le k < p \mid kp \in D\}$$ khác rỗng theo Bổ đề 3.2. Gọi $$m = \min M$$, ta chứng minh $$m = 1$$ bằng phản chứng (giả sử $$1 < m < p$$ và $$mp = x^2 + y^2 + z^2 + t^2$$):
- *Nếu $$m$$ chẵn:* Tổng $$x^2 + y^2 + z^2 + t^2$$ chẵn nên trong $$x, y, z, t$$ hoặc cùng tính chẵn lẻ, hoặc có 2 số chẵn và 2 số lẻ (không mất tính tổng quát giả sử $$x, y$$ cùng tính chẵn lẻ và $$z, t$$ cùng tính chẵn lẻ). Khi đó $$\frac{x+y}{2}, \frac{x-y}{2}, \frac{z+t}{2}, \frac{z-t}{2} \in \mathbb{Z}$$ và:

$$\left(\frac{x+y}{2}\right)^2 + \left(\frac{x-y}{2}\right)^2 + \left(\frac{z+t}{2}\right)^2 + \left(\frac{z-t}{2}\right)^2 = \frac{m}{2}p \implies \frac{m}{2} \in M,$$

mâu thuẫn với tính nhỏ nhất của $$m$$.
- *Nếu $$m$$ lẻ:* Chọn $$a, b, c, d \in \left\{0, \pm 1, \dots, \pm \frac{m-1}{2}\right\}$$ sao cho $$x \equiv a, y \equiv b, z \equiv c, t \equiv d \pmod m$$. Khi đó $$a^2 + b^2 + c^2 + d^2 = km$$ với $$0 \le k < m$$ (do $$a^2 + b^2 + c^2 + d^2 \le 4\left(\frac{m-1}{2}\right)^2 < m^2$$).
  - Nếu $$k = 0$$ thì $$a = b = c = d = 0 \implies m \mid x, y, z, t \implies m^2 \mid mp \implies m \mid p$$, vô lý vì $$1 < m < p$$.
  - Nếu $$1 \le k < m$$, theo Bổ đề 3.1 ta có $$mp \cdot km = X^2 + Y^2 + Z^2 + T^2$$ với $$X = ax + by + cz + dt \equiv a^2 + b^2 + c^2 + d^2 \equiv 0 \pmod m$$, và tương tự $$Y, Z, T \equiv 0 \pmod m$$. Chia hai vế cho $$m^2$$ thu được $$kp \in D \implies k \in M$$, mâu thuẫn với $$k < m = \min M$$.

Vậy $$m = 1$$, tức $$p \in D$$. $$\blacksquare$$

**Định lý 3.2 (Định lý Lagrange về bốn số chính phương).** *Mọi số tự nhiên đều biểu diễn được dưới dạng tổng của bốn số chính phương (suy ra $$g(2) \le 4$$).*

**Chứng minh.** Suy trực tiếp từ Bổ đề 3.1 và Định lý 3.1 (kết hợp $$0, 1 \in D$$). $$\blacksquare$$

## 4. Tổng của ba số chính phương

Mặc dù định lý Legendre về tổng ba số chính phương không có chứng minh hoàn toàn sơ cấp, ta có thể chứng minh đẹp đẽ nhờ **Định lý Minkowski**: *Mọi tập lồi trong $$\mathbb{R}^n$$ đối xứng qua gốc tọa độ và có thể tích lớn hơn $$2^n d(L)$$ đều chứa ít nhất một điểm khác $$0$$ của mạng lưới $$L$$.* (Dưới đây là chứng minh theo N. C. Ankeny, 1957.)

**Định lý 4.1 (Định lý Legendre).** *Số tự nhiên $$m$$ biểu diễn được dưới dạng tổng của ba số chính phương khi và chỉ khi $$m$$ không có dạng $$4^a(8n + 7)$$ (với $$a, n \in \mathbb{N}$$).*

**Chứng minh.**
- *Chiều thuận:* Một số chính phương chỉ đồng dư $$0, 1, 4 \pmod 8$$, nên tổng ba số chính phương không thể đồng dư $$7 \pmod 8$$. Nếu $$4^a(8n+7) = x^2 + y^2 + z^2$$ với $$a > 0$$ thì $$x^2 + y^2 + z^2 \equiv 0 \pmod 4 \implies x, y, z$$ đều chẵn; chia đôi liên tiếp $$a$$ lần dẫn đến tổng ba số chính phương bằng $$8n + 7$$, vô lý. Vậy $$g(2) = 4$$.
- *Chiều đảo:* Không mất tính tổng quát giả sử $$m$$ không chia hết cho số chính phương nào lớn hơn $$1$$ (*square-free*).
  - **Trường hợp 1:** $$m \equiv 3 \pmod 8$$. Theo định lý Dirichlet về cấp số cộng, tồn tại số nguyên tố $$q$$ sao cho $$-2q \equiv 1 \pmod m$$ và $$q \equiv 1 \pmod 4$$. Dùng ký hiệu Jacobi và luật thuận nghịch bình phương:

$$\left(\frac{-m}{q}\right) = \left(\frac{-1}{q}\right)\left(\frac{m}{q}\right) = \left(\frac{m}{q}\right) = \left(\frac{q}{m}\right) = \left(\frac{-2}{m}\right)\left(\frac{q}{m}\right) = \left(\frac{-2q}{m}\right) = 1.$$

Do đó tồn tại $$b \in \mathbb{Z}$$ sao cho $$b^2 \equiv -m \pmod{4q}$$ (vì $$b$$ có thể chọn cùng tính chẵn lẻ với $$m$$ nên $$b^2 + m$$ chia hết cho $$4$$). Xét mạng lưới nguyên:

$$L = \{(x, y, z) \in \mathbb{Z}^3 \mid x \equiv y \pmod m,\; y \equiv bz \pmod{2q}\}$$

có thể tích cơ sở $$d(L) = 2mq$$. Mọi $$(x, y, z) \in L$$ thỏa $$2qx^2 + y^2 + mz^2 \equiv 0 \pmod{2qm}$$. Khối ellipsoid $$E : 2qX^2 + Y^2 + mZ^2 < 4mq$$ có thể tích $$\frac{4\pi}{3} \cdot \frac{(4mq)^{3/2}}{\sqrt{2qm}} = \frac{16\pi}{3} mq > 8 \cdot (2mq) = 2^3 d(L)$$. Theo định lý Minkowski, tồn tại $$(x, y, z) \in L \cap E \setminus \{0\}$$, suy ra $$2qx^2 + y^2 + mz^2 = 2qm$$.

Bây giờ ta chứng minh $$\frac{y^2 + mz^2}{2q} = m - x^2$$ biểu diễn được thành tổng hai số chính phương nhờ Định lý 2.2: xét mọi ước nguyên tố lẻ $$p$$ có số mũ lẻ trong $$y^2 + mz^2$$.
  - Nếu $$p \nmid m$$: $$y^2 \equiv -mz^2 \pmod p$$, suy ra $$-m$$ là số chính phương $$\bmod p$$; mặt khác $$m - x^2 = \frac{y^2 + mz^2}{2q} \equiv 0 \pmod p \implies x^2 \equiv m \pmod p$$, nên $$m$$ cũng là số chính phương $$\bmod p$$. Suy ra $$\left(\frac{-1}{p}\right) = 1 \implies p \equiv 1 \pmod 4$$.
  - Nếu $$p \mid m$$: từ $$p \mid (y^2 + mz^2)$$ suy ra $$p \mid y$$ và $$p \mid x$$, nên $$mz^2 \equiv 2qm \pmod{p^2}$$. Vì $$m$$ square-free nên $$z^2 \equiv 2q \pmod p$$, và kết hợp $$-2q \equiv 1 \pmod m \implies -2q \equiv 1 \pmod p$$ suy ra $$\left(\frac{-1}{p}\right) = 1 \implies p \equiv 1 \pmod 4$$.

Vậy $$m - x^2 = u^2 + v^2 \implies m = x^2 + u^2 + v^2$$.
  - **Trường hợp 2:** $$m \not\equiv 3 \pmod 8$$ (tức $$m \equiv 1, 2, 5, 6 \pmod 8$$). Chọn số nguyên tố $$q \equiv -1 \pmod m$$ sao cho $$q \equiv 1 \pmod 4$$ khi $$m \equiv 1, 5 \pmod 8$$; $$q \equiv 1 \pmod 8$$ khi $$m \equiv 2 \pmod 8$$; $$q \equiv 5 \pmod 8$$ khi $$m \equiv 6 \pmod 8$$. Chứng minh tương tự với mạng lưới $$L = \{(x, y, z) \in \mathbb{Z}^3 \mid x \equiv y \pmod m,\; y \equiv bz \pmod q\}$$ và ellipsoid $$qX^2 + Y^2 + mZ^2 < 2mq$$, ta thu được $$qx^2 + y^2 + mz^2 = qm$$ và suy ra $$m = x^2 + u^2 + v^2$$. $$\blacksquare$$

## 5. Bài toán Waring

Vào thế kỷ XVIII, Edward Waring nêu giả thuyết: với mỗi số nguyên dương $$k$$, tồn tại $$m$$ phụ thuộc $$k$$ sao cho mọi số nguyên dương đều là tổng của không quá $$m$$ lũy thừa bậc $$k$$. Năm 1909, David Hilbert chứng minh thành công giả thuyết này. Gọi $$g(k)$$ là giá trị $$m$$ nhỏ nhất như vậy; ta đã chứng minh $$g(2) = 4$$. Người ta cũng đã biết $$g(3) = 9$$, $$g(4) = 19$$, $$g(5) = 37$$, và với $$k \le 471{,}600{,}000$$ thì $$g(k) = \lfloor (3/2)^k \rfloor + 2^k - 2$$.

## Tài liệu tham khảo

1. Wikipedia, *Albert Girard*, [https://en.wikipedia.org/wiki/Albert_Girard](https://en.wikipedia.org/wiki/Albert_Girard).
2. Wikipedia, *Pierre de Fermat*, [https://en.wikipedia.org/wiki/Pierre_de_Fermat](https://en.wikipedia.org/wiki/Pierre_de_Fermat).
3. Pete L. Clark, *Dirichlet's Theorem on Primes in Arithmetic Progressions*, University of Georgia.
4. H. Davenport, *The geometry of numbers*, Mathematical Gazette, Vol. 31 (1947), 206–210.
5. Titu Andreescu & Dorin Andrica, *Number Theory: Structures, Examples, and Problems*, 2009, 179–188.
6. Titu Andreescu & Gabriel Dospinescu, *Problems from the Book*, 2008, 49–67.
7. Michael Wong, *Representing integers as sum of squares*, University of Chicago.
8. N. C. Ankeny, *Sums of three squares*, Proceedings of the AMS, 8 (1957), 316–319.
9. G. H. Hardy & E. M. Wright, *An Introduction to the Theory of Numbers*, Oxford, 1954.
10. Phan Huy Khải, *Các bài toán cơ bản của số học*, 2004, 255–282.
