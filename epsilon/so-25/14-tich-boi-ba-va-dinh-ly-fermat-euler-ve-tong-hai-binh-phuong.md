---
layout: epsilon_article
issue_slug: "so-25"
slug: "14-tich-boi-ba-va-dinh-ly-fermat-euler-ve-tong-hai-binh-phuong"
section: "Toán học & Olympic"
title: "Tích bội ba và định lý Fermat-Euler về tổng hai bình phương"
author: "Trần Nam Dũng"
pages: "184–194"
year: 2025
lang: vi
permalink: /epsilon/so-25/tich-boi-ba-va-dinh-ly-fermat-euler-ve-tong-hai-binh-phuong/
---

*Trần Nam Dũng (Trường Đại học KHTN TP Hồ Chí Minh)*

> **Giới thiệu.** Định lý Fermat-Euler về tổng hai bình phương là một viên ngọc của toán học. Định lý khẳng định rằng nếu $$p$$ là một số nguyên tố dạng $$4k + 1$$ thì $$p$$ sẽ biểu diễn được dưới dạng tổng bình phương của hai số nguyên $$p = a^2 + b^2$$. Có nhiều cách chứng minh cho định lý này như cách chứng minh của Euler (sử dụng phương pháp xuống thang), cách chứng minh của Lagrange (sử dụng dạng toàn phương), cách chứng minh của Dedekind (sử dụng số nguyên Gauss), cách chứng minh của Minkowsky (sử dụng tính chất của tập lồi). Năm 1990, Zagier, dựa trên một chứng minh ngắn của Heath-Brown, đã đưa ra một phép "chứng minh một dòng". Gần đây nhất, năm 2016, Cristopher đã đưa ra một phép chứng minh dựa trên lý thuyết phân hoạch.
>
> Các phép chứng minh này đa số đều có dạng chứng minh không xây dựng, tức là chỉ chỉ ra sự tồn tại của $$a, b$$ mà không chỉ ra cách tìm $$a, b$$ thế nào, cũng không cho biết rõ có bao nhiêu nghiệm như vậy.
>
> Bài viết này sẽ đưa ra một cách chứng minh khác cho định lý Fermat-Euler về tổng hai bình phương, qua đó cho biết số nghiệm nguyên của phương trình $$n = a^2 + b^2$$ với mọi $$n$$, từ đó mà định lý Fermat-Euler chỉ là một trường hợp riêng.

## 1. Định lý về q-nhị thức

Chúng ta đều biết về định lý nhị thức và các hệ số nhị thức. Có một khái niệm tương tự như vậy, được gọi là $$q$$-nhị thức và hệ số $$q$$-nhị thức.

**Định nghĩa.** Đặt $$(q)_0 = 1$$ và $$(q)_n = \prod_{i=1}^{n} (1 - q^i)$$, $$\begin{bmatrix} n \\ k \end{bmatrix} = \frac{(q)_n}{(q)_k (q)_{n-k}}$$. Ta cũng đặt $$(q)_\infty = \lim_{n \to \infty} (q)_n$$.

Có thể nói hệ số $$q$$-nhị thức là mở rộng của các hệ số nhị thức, bởi vì

$$\lim_{q \to 1^-} \begin{bmatrix} n \\ k \end{bmatrix}_q = \binom{n}{k}.$$

Ta có thể dễ dàng chứng minh được các tính chất cơ bản sau đây của hệ số $$q$$-nhị thức:

$$\begin{bmatrix} n \\ k \end{bmatrix}_q = q^k \begin{bmatrix} n - 1 \\ k \end{bmatrix}_q + \begin{bmatrix} n - 1 \\ k - 1 \end{bmatrix}_q \qquad (1)$$

$$\begin{bmatrix} n \\ k \end{bmatrix}_q = \begin{bmatrix} n - 1 \\ k \end{bmatrix}_q + q^{n-k} \begin{bmatrix} n - 1 \\ k - 1 \end{bmatrix}_q \qquad (2)$$

Chú ý, khi cho $$q$$ dần đến $$1^-$$ thì $$(1), (2)$$ trở thành tính chất của hệ số nhị thức. Từ $$(1)$$ và $$(2)$$, bằng quy nạp dễ dàng chứng minh được

$$\begin{bmatrix} n \\ k \end{bmatrix}_q$$

là đa thức theo $$q$$.

Ta có định lý sau, được gọi là định lý $$q$$-nhị thức.

**Định lý 1.** Cho $$n$$ là số nguyên dương, $$x$$ và $$q$$ là các biến độc lập. Khi đó ta có

$$(1 + x)(1 + x q)\cdots(1 + x q^{n-1}) = \sum_{k=0}^{n} \begin{bmatrix} n \\ k \end{bmatrix}_q q^{k(k-1)/2} x^k \qquad (3)$$

*Lời giải (G. Polya, G.L. Alexanderson).* Đặt

$$f(x) = (1 + x)(1 + x q)\cdots(1 + x q^{n-1}).$$

Chú ý $$(1 + x) f(x q) = f(x)(1 + x q^n)$$. Bây giờ đặt

$$f(x) = \sum_{k=0}^{n} Q_k x^k,$$

trong đó $$Q_k$$ là hàm số theo $$q$$ thì

$$(1 + x) \sum_{k=0}^{n} Q_k q^k x^k = (1 + x q^n) \sum_{k=0}^{n} Q_k x^k.$$

So sánh hệ số của $$x^k$$ ở hai vế ta có

$$Q_k q^k + Q_{k-1} q^{k-1} = Q_k + q^n Q_{k-1}.$$

Từ đây suy ra

$$Q_k = q^{k-1} \cdot \frac{1 - q^{n-k+1}}{1 - q^k} \cdot Q_{k-1}.$$

Từ đây, chú ý $$Q_0 = 1$$, ta có

$$Q_k = q^{k-1} \cdot \frac{1 - q^{n-k+1}}{1 - q^k} \cdot q^{k-2} \frac{1 - q^{n-k+2}}{1 - q^{k-1}} \cdots q^0 \cdot \frac{1 - q^n}{1 - q} \cdot Q_0 = q^{k(k-1)/2} \begin{bmatrix} n \\ k \end{bmatrix}.$$

Đẳng thức $$(3)$$ được chứng minh. $$\square$$

## 2. Hai đồng nhất thức của Euler

Viết định lý $$(3)$$ lại dưới dạng

$$(1 + x)(1 + x q)\cdots(1 + x q^{n-1}) = \sum_{k=0}^{n} \frac{(q)_n}{(q)_{n-k} (q)_k} q^{k(k-1)/2} x^k.$$

Với $$\lvert q \rvert < 1$$ cho $$n$$ dần đến vô cùng, ta được

$$\prod_{k=1}^{\infty} (1 + x q^{k-1}) = \sum_{k=0}^{\infty} \frac{q^{k(k-1)/2}}{(q)_k} x^k. \qquad (1)$$

Đồng nhất thức này được tìm ra bởi Euler.

Tiếp theo, trong $$(3)$$ ta thay $$x = -1$$ thì được

$$0 = \sum_{k=0}^{n} \begin{bmatrix} n \\ k \end{bmatrix}_q (-1)^k q^{k(k-1)/2}$$

Nhân hai vế với $$\frac{(-1)^n}{(q)_n}$$, ta được

$$0 = \sum_{k=0}^{n} \frac{(-1)^{n-k}}{(q)_{n-k}} \cdot \frac{q^{k(k-1)/2}}{(q)_k}, \quad n \ge 1. \qquad (2)$$

Biểu thức ở vế phải có dạng

$$\sum_{k=0}^{n} a_{n-k} b_k$$

là hệ số của $$x^n$$ trong khai triển của $$A(x) \cdot B(x)$$ với

$$A(x) = \sum_{m=0}^{\infty} \frac{(-1)^m}{(q)_m} x^m, \quad B(x) = \sum_{m=0}^{\infty} \frac{q^{m(m-1)/2}}{(q)_m} x^m.$$

Từ $$(2)$$ ta suy ra $$A(x) \cdot B(x) = 1$$. Từ đây và từ $$(1)$$, ta suy ra

$$\sum_{m=0}^{\infty} \frac{(-1)^m}{(q)_m} x^m = \prod_{k=1}^{\infty} \frac{1}{(1 + x q^{k-1})} \qquad (3)$$

Và $$(3)$$ cũng được gọi là đồng nhất thức Euler.

## 3. Đồng nhất thức Jacobi về tích bội ba

Đồng nhất thức Jacobi về tích bội ba là một đồng nhất thức nổi tiếng có nhiều ứng dụng đẹp đẽ.

**Định lý 2 (Đồng nhất thức Jacobi về tích bội ba).** Cho $$q$$ và $$z$$ là các số phức với $$\lvert q \rvert < 1$$. Khi đó ta có

$$\sum_{j=-\infty}^{\infty} q^{j^2} z^j = \prod_{j=1}^{\infty} (1 + z q^{2j-1})(1 + z^{-1} q^{2j-1})(1 - q^{2j}). \qquad (1)$$

Có rất nhiều cách chứng minh cho đồng nhất thức này. Dưới đây chúng tôi trình bày cách chứng minh của Andrews. Thay $$q$$ bởi $$q^2$$ trong $$(1)$$, ta được

$$\prod_{k=1}^{\infty} (1 + x q^{2k-2}) = \sum_{k=0}^{\infty} \frac{q^{k(k-1)}}{(q^2)_k} x^k. \qquad (2)$$

Trong $$(2)$$, lại thay $$x$$ bởi $$x q$$, ta có

$$\prod_{k=1}^{\infty} (1 + x q^{2k-1}) = \sum_{k=0}^{\infty} \frac{q^{k^2}}{(q^2)_k} x^k. \qquad (3)$$

Chú ý là

$$\frac{1}{(q^2)_k} = \prod_{m=1}^{\infty} \frac{1 - q^{2m+2k}}{1 - q^{2m}}.$$

Ta có thể viết $$(3)$$ lại dưới dạng

$$\begin{aligned}
\prod_{k=1}^{\infty} (1 + x q^{2k-1}) &= \sum_{k=0}^{\infty} \prod_{m=1}^{\infty} \frac{1 - q^{2m+2k}}{1 - q^{2m}} q^{k^2} x^k \\
&= \prod_{m=1}^{\infty} \frac{1}{1 - q^{2m}} \sum_{k=0}^{\infty} (1 - q^{2m+2k}) q^{k^2} x^k \\
&= \prod_{m=1}^{\infty} \frac{1}{1 - q^{2m}} \sum_{k=0}^{\infty} \prod_{m=1}^{\infty} (1 - q^{2m+2k}) q^{k^2} x^k \\
&= \prod_{m=1}^{\infty} \frac{1}{1 - q^{2m}} \sum_{k=-\infty}^{\infty} \prod_{m=1}^{\infty} (1 - q^{2m+2k}) q^{k^2} x^k.
\end{aligned}$$

Ở đây, trong bước cuối cùng ta đã sử dụng sự kiện

$$\prod_{m=1}^{\infty} (1 - q^{2m+2k}) q^{k^2} x^k = 0.$$

với mọi $$k < 0$$. Từ đây suy ra

$$\prod_{k=1}^{\infty} (1 + x q^{2k-1})(1 - q^{2k}) = \sum_{k=-\infty}^{\infty} \prod_{m=1}^{\infty} (1 - q^{2m+2k}) q^{k^2} x^k \qquad (4)$$

Trong $$(2)$$, thay $$x$$ bởi $$-q^{2k+2}$$, ta có

$$\prod_{m=1}^{\infty} (1 - q^{2m+2k}) = \sum_{l=0}^{\infty} (-1)^l \frac{q^{l^2+l+2k l}}{(q^2)_l}.$$

Thay biểu thức này vào vế phải của $$(4)$$, ta được

$$\begin{aligned}
\prod_{k=1}^{\infty} (1 + x q^{2k-1})(1 - q^{2k}) &= \sum_{k=-\infty}^{\infty} q^{k^2} x^k \sum_{l=0}^{\infty} (-1)^l \frac{q^{l^2+l+2k l}}{(q^2)_l} \\
&= \sum_{k=-\infty}^{\infty} \sum_{l=0}^{\infty} \frac{(-q)^l q^{(k+l)^2}}{(q^2)_l} \\
&= \sum_{l=0}^{\infty} \left(\sum_{k=-\infty}^{\infty} q^{(k+l)^2} x^{k+l}\right) \frac{(-q/x)^l}{(q^2)_l} \qquad (5) \\
&= \left(\sum_{k=-\infty}^{\infty} q^{k^2} x^k\right) \prod_{m=1}^{\infty} \frac{1}{1 + x^{-1} q^{2m-1}}.
\end{aligned}$$

Ở bước cuối ta sử dụng $$(3)$$ để suy ra

$$\sum_{l=0}^{\infty} \frac{(-q/x)^l}{(q^2)_l} = \prod_{m=1}^{\infty} \frac{1}{1 + x^{-1} q^{2m-1}}.$$

Từ $$(4)$$ và $$(5)$$ ta suy ra đồng nhất thức Jacobi.

Trong đồng nhất thức Jacobi, xét các trường hợp đặc biệt:

- $$z = 1$$ thì ta được

$$\sum_{j=-\infty}^{\infty} q^{j^2} = \prod_{j=1}^{\infty} (1 + q^{2j-1})^2 (1 - q^{2j}). \qquad (6)$$

- $$z = q$$ thì ta được

$$\begin{aligned}
\sum_{j=-\infty}^{\infty} q^{j^2+j} &= \prod_{j=1}^{\infty} (1 + q^{2j})(1 + q^{2j-2})(1 - q^{2j}) \\
&= 2 \prod_{j=1}^{\infty} (1 + q^{2j})^2 (1 - q^{2j}). \qquad (7)
\end{aligned}$$

- $$z = -1$$ thì ta được

$$\sum_{j=-\infty}^{\infty} (-1)^j q^{j^2} = \prod_{j=1}^{\infty} (1 - q^{2j-1})^2 (1 - q^{2j}).$$

Chú ý

$$\prod_{j=1}^{\infty} (1 - q^{2j-1}) = \prod_{j=1}^{\infty} \frac{(1 - q^{2j-1})(1 - q^{2j})}{1 - q^{2j}} = \prod_{j=1}^{\infty} \frac{1 - q^j}{(1 - q^j)(1 + q^j)} = \prod_{j=1}^{\infty} \frac{1}{1 + q^j}. \qquad (8)$$

Thay vào ta được

$$\sum_{j=-\infty}^{\infty} (-1)^j q^{j^2} = \prod_{j=1}^{\infty} \frac{1 - q^j}{1 + q^j}. \qquad (9)$$

## 4. Số cách biểu diễn n dưới dạng tổng bình phương của hai số nguyên

Định lý Fermat-Euler về tổng hai bình phương là một trong những viên ngọc quý của Lý thuyết số. Định lý này khẳng định số nguyên tố lẻ $$p$$ biểu diễn được dưới dạng tổng bình phương của hai số nguyên khi và chỉ khi $$p \equiv 1 \pmod{4}$$. Có nhiều cách chứng minh cho định lý này như cách sử dụng phương pháp xuống thang của Euler, có cách sử dụng dạng bậc hai của Lagrange, cách sử dụng số nguyên Gauss của Dedekind, các sử dụng định lý Minkowsky về thể tích (thực chất là diện tích) hay cách chứng minh *"một dòng"* của Zagier chỉ dùng một phép biến đổi. Và còn một cách nữa, thông qua bổ đề Thue và thuật toán Euclid mở rộng, không những chứng minh sự tồn tại mà còn chỉ ra cách tìm $$a$$ và $$b$$ sao cho $$p = a^2 + b^2$$ với $$p$$ là số nguyên tố dạng $$4k + 1$$.

Từ định lý Fermat-Euler và hằng đẳng thức quen thuộc $$(a^2 + b^2)(c^2 + d^2) = (a c + b d)^2 + (a d - b c)^2$$ ta có thể mô tả được tất cả các số nguyên dương $$n$$ biểu diễn được dưới dạng tổng của hai bình phương: Đó sẽ là các số mà trong khai triển chính tắc của nó thành tích của các số nguyên tố, các ước số có dạng $$4k + 3$$ có số mũ chẵn.

Tất cả các kết quả đẹp đẽ này, tuy nhiên, chỉ là hệ quả khá hiển nhiên của định lý Jacobi về tổng của hai bình phương dưới đây:

**Định lý 3 (Định lý Jacobi về hai bình phương).** Với mỗi số nguyên dương $$n$$, gọi $$r_2(n)$$ là số cách biểu diễn $$n$$ thành tổng bình phương của hai số nguyên. Khi đó ta có

$$r_2(n) = 4 \left( \sum_{d \mid n, d \equiv 1 \pmod{4}} 1 - \sum_{d \mid n, d \equiv 3 \pmod{4}} 1 \right)$$

Dưới đây, chúng ta trình bày chứng minh của M.D. Hirschhorn cho kết quả đáng kinh ngạc này.

Trong $$(1)$$, thay $$z$$ bởi $$-x^2 q$$ ta suy ra

$$\prod_{j=1}^{\infty} (1 - x^2 q^{2j})(1 - x^{-2} q^{2j-2})(1 - q^{2j}) = \sum_{j=-\infty}^{\infty} (-1)^j q^{j^2+j} x^{2j}.$$

Lại thay $$q^2$$ bởi $$q$$ thì ta được

$$\prod_{j=1}^{\infty} (1 - x^2 q^j)(1 - x^{-2} q^{j-1})(1 - q^j) = \sum_{j=-\infty}^{\infty} (-1)^j q^{j(j+1)/2} x^{2j},$$

hay là

$$(1 - x^{-2}) \prod_{j=1}^{\infty} (1 - x^2 q^j)(1 - x^{-2} q^j)(1 - q^j) = \sum_{j=-\infty}^{\infty} (-1)^j q^{j(j+1)/2} x^{2j}.$$

Từ đó suy ra

$$(x - x^{-1}) \prod_{j=1}^{\infty} (1 - x^2 q^j)(1 - x^{-2} q^j)(1 - q^j) = \sum_{k=-\infty}^{\infty} (-1)^k x^{2k+1} q^{k(k+1)/2} \qquad (1)$$

Tách riêng tổng với $$j = 2n$$ và $$j = 2n - 1$$ ở vế phải của $$(1)$$, ta được

$$(x - x^{-1}) \prod_{j=1}^{\infty} (1 - x^2 q^j)(1 - x^{-2} q^j)(1 - q^j) = \sum_{n=-\infty}^{\infty} x^{4n+1} q^{2n^2+n} - \sum_{n=-\infty}^{\infty} x^{4n-1} q^{2n^2-n}.$$

Áp dụng đồng nhất thức Jacobi cho $$\sum_{n=-\infty}^{\infty} (x^4 q)^n (q^2)^{n^2}$$ ta được

$$\sum_{n=-\infty}^{\infty} x^{4n+1} q^{2n^2+n} = x \prod_{k=1}^{\infty} (1 + x^4 q^{4n-1})(1 + x^{-4} q^{4n-3})(1 - q^{4n}).$$

Tương tự

$$\sum_{n=-\infty}^{\infty} x^{4n-1} q^{2n^2-n} = x^{-1} \prod_{k=1}^{\infty} (1 + x^4 q^{4n-3})(1 + x^{-4} q^{4n-1})(1 - q^{4n}).$$

Từ đó

$$\begin{aligned}
(x - x^{-1}) \prod_{j=1}^{\infty} (1 - x^2 q^j)(1 - x^{-2} q^j)(1 - q^j) &= x \prod_{n=1}^{\infty} (1 + x^4 q^{4n-1})(1 + x^{-4} q^{4n-3})(1 - q^{4n}) \\
&\quad - x^{-1} \prod_{n=1}^{\infty} (1 + x^4 q^{4n-3})(1 + x^{-4} q^{4n-1})(1 - q^{4n}).
\end{aligned}$$

Lấy đạo hàm hai vế rồi thay $$x = 1$$ vào ta được

$$\prod_{n=1}^{\infty} (1 - q^n)^3 = \prod_{n=1}^{\infty} (1 + q^{4n-1})(1 + q^{4n-3})(1 - q^{4n}) \left(1 - 4\sum_{n=1}^{\infty} \left(\frac{q^{4n-3}}{1 + q^{4n-3}} - \frac{q^{4n-1}}{1 + q^{4n-1}}\right)\right). \qquad (2)$$

Chú ý

$$\prod_{n=1}^{\infty} (1 - q^n)^3 = \prod_{n=1}^{\infty} (1 - q^{2n})^3 (1 - q^{2n-1})^3 = \prod_{n=1}^{\infty} (1 - q^{2n})^3 (1 - q^{2n-1})^4 (1 + q^n).$$

(Vì do theo $$(8)$$ thì $$\prod_{k=1}^{\infty} (1 + q^n)(1 - q^{2n-1}) = 1$$).

Và

$$\prod_{n=1}^{\infty} (1 + q^{4n-1})(1 + q^{4n-3})(1 - q^{4n}) = \prod_{n=1}^{\infty} (1 + q^{2n-1})(1 - q^{2n})(1 + q^{2n}) = \prod_{n=1}^{\infty} (1 - q^{2n})(1 + q^n),$$

nên đẳng thức $$(2)$$ có thể viết lại thành

$$\prod_{n=1}^{\infty} \left[(1 - q^{2n})(1 - q^{2n-1})^2\right]^2 = 1 - 4\sum_{n=1}^{\infty} \left(\frac{q^{4n-3}}{1 + q^{4n-3}} - \frac{q^{4n-1}}{1 + q^{4n-1}}\right). \qquad (3)$$

Thay $$q$$ bởi $$-q$$ ta được

$$\prod_{n=1}^{\infty} \left((1 - q^{2n})(1 + q^{2n-1})^2\right)^2 = 1 + 4\sum_{n=1}^{\infty} \left(\frac{q^{4n-3}}{1 - q^{4n-3}} - \frac{q^{4n-1}}{1 - q^{4n-1}}\right). \qquad (4)$$

Theo hệ quả $$(6)$$ của đồng nhất thức Jacobi thì vế trái của $$(4)$$ chính là $$\left(\sum_{k=-\infty}^{\infty} q^{k^2}\right)^2$$ và như vậy bằng $$\sum_{n=0}^{\infty} r_2(n) q^n$$. So sánh hệ số của $$q^n$$ trong đẳng thức

$$\sum_{n=0}^{\infty} r_2(n) q^n = 1 + 4\sum_{n=1}^{\infty} \left(\frac{q^{4n-3}}{1 - q^{4n-3}} - \frac{q^{4n-1}}{1 - q^{4n-1}}\right),$$

ta suy ra kết quả của định lý.

## 5. Định lý Jacobi về tổng của bốn bình phương

Tương tự như trường hợp định lý Fermat-Euler về tổng hai bình phương, định lý Lagrange về tổng của 4 bình phương (định lý khẳng định rằng một số tự nhiên bất kỳ luôn biểu diễn được dưới dạng tổng của bốn bình phương) cũng có nhiều cách chứng minh khác nhau. Đó là cách cổ điển của Lagrange (sử dụng phương pháp xuống thang) hay cách dùng số nguyên Hurwitz. Định lý Jacobi về bốn bình phương cho chúng ta số cách biểu diễn như vậy. Cụ thể là:

**Định lý 4.** Với mỗi số nguyên dương $$n$$, gọi $$r_4(n)$$ là số cách biểu diễn $$n$$ thành tổng bình phương của bốn số nguyên. Khi đó ta có

$$r_4(n) = 8 \left( \sum_{d \mid n, d \not\equiv 0 \pmod{4}} d \right).$$

Cách chứng minh dưới đây cũng thuộc về M.D. Hirschhorn, được đưa ra vào năm 1987. Xuất phát từ $$(1)$$, lấy đạo hàm theo $$x$$ hai vế rồi cho $$x = 1$$, ta được

$$\prod_{k=1}^{\infty} (1 - q^k)^3 = \frac{1}{2} \sum_{k=-\infty}^{\infty} (-1)^k (2k + 1) q^{k(k+1)/2}.$$

Bình phương hai vế ta thu được

$$\prod_{k=1}^{\infty} (1 - q^k)^6 = \frac{1}{4} \sum_{m, n = -\infty}^{\infty} (-1)^{m+n} (2m + 1)(2n + 1) q^{(m^2+n^2+m+n)/2}.$$

Tách tổng vế phải thành tổng với $$m + n \equiv 0 \pmod{2}$$ và $$m + n \equiv 1 \pmod{2}$$ ta được

$$\prod_{k=1}^{\infty} (1 - q^k)^6 = \frac{1}{4} \left( \sum_{\substack{m, n = -\infty \\ m+n \equiv 0 \pmod{2}}}^{\infty} (2m + 1)(2n + 1) q^{(m^2+n^2+m+n)/2} - \sum_{\substack{m, n = -\infty \\ m+n \equiv 1 \pmod{2}}}^{\infty} (2m + 1)(2n + 1) q^{(m^2+n^2+m+n)/2} \right).$$

Trong tổng thứ nhất đặt

$$r = \frac{1}{2}(m + n), \quad s = \frac{1}{2}(m - n),$$

và trong tổng thứ hai đặt

$$r = \frac{1}{2}(m - n - 1), \quad s = \frac{1}{2}(m + n + 1),$$

thì hai tổng nói trên lại hợp lại thành

$$\prod_{k=1}^{\infty} (1 - q^k)^6 = \frac{1}{2} \sum_{r, s = -\infty}^{\infty} ((2r + 1)^2 - (2s)^2) q^{r^2+s^2+r}.$$

Tiếp tục tách tổng vế phải

$$\begin{aligned}
\prod_{k=1}^{\infty} (1 - q^k)^6 &= \frac{1}{2} \left( \sum_{s=-\infty}^{\infty} q^{s^2} \sum_{r=-\infty}^{\infty} (2r + 1)^2 q^{r^2+r} - \sum_{r=-\infty}^{\infty} q^{r^2+r} \sum_{s=-\infty}^{\infty} (2s)^2 q^{s^2} \right) \\
&= \frac{1}{2} \left( \sum_{s=-\infty}^{\infty} q^{s^2} \times \left(1 + 4q \frac{d}{d q}\right) \sum_{r=-\infty}^{\infty} q^{r^2+r} - \sum_{r=-\infty}^{\infty} q^{r^2+r} \times \left(4 \frac{d}{d q}\right) \sum_{s=-\infty}^{\infty} q^{s^2} \right).
\end{aligned}$$

Áp dụng các hệ quả $$(6), (7)$$ của đồng nhất thức Jacobi ta có

$$\begin{aligned}
\prod_{k=1}^{\infty} (1 - q^k)^6 &= \frac{1}{2} \prod_{k=1}^{\infty} (1 + q^{2k-1})^2 (1 - q^{2k}) \times \left(1 + 4q \frac{d}{d q}\right) 2 \prod_{k=1}^{\infty} (1 + q^{2k})^2 (1 - q^{2k}) \\
&\quad - \frac{1}{2} \cdot 2 \prod_{k=1}^{\infty} (1 + q^{2k})^2 (1 - q^{2k}) \times \left(4q \frac{d}{d q}\right) \prod_{k=1}^{\infty} (1 + q^{2k-1})^2 (1 - q^{2k}).
\end{aligned}$$

Sử dụng công thức tính đạo hàm của tích, ta được

$$\begin{aligned}
\prod_{k=1}^{\infty} (1 - q^k)^6 &= \prod_{k=1}^{\infty} (1 + q^{2k-1})^2 (1 - q^{2k})(1 + q^{2k})^2 (1 - q^{2k}) \left(1 + 8\sum_{k=1}^{\infty} \frac{2k q^{2k}}{1 + q^{2k}} - 4\sum_{k=1}^{\infty} \frac{2k q^{2k}}{1 - q^{2k}}\right) \\
&\quad - \prod_{k=1}^{\infty} (1 + q^{2k})^2 (1 - q^{2k})(1 + q^{2k-1})^2 (1 - q^{2k}) \left(8\sum_{k=1}^{\infty} \frac{(2k - 1) q^{2k-1}}{1 + q^{2k-1}} - 4\sum_{k=1}^{\infty} \frac{2k q^{2k}}{1 - q^{2k}}\right).
\end{aligned}$$

Hay là

$$\prod_{k=1}^{\infty} (1 - q^k)^6 = \prod_{k=1}^{\infty} (1 + q^{2k-1})^2 (1 - q^{2k})^2 (1 + q^{2k})^2 \left(1 - 8\sum_{k=1}^{\infty} \left(\frac{(2k - 1) q^{2k-1}}{1 + q^{2k-1}} - \frac{2k q^{2k}}{1 + q^{2k}}\right)\right).$$

Chia hai vế của đẳng thức cho

$$\prod_{k=1}^{\infty} (1 - q^k)^2 (1 + q^k)^4 = \prod_{k=1}^{\infty} (1 + q^{2k-1})^2 (1 + q^{2k})^2 (1 - q^{2k})^2.$$

Ta được

$$\prod_{k=1}^{\infty} \left(\frac{1 - q^k}{1 + q^k}\right)^4 = 1 - 8\sum_{k=1}^{\infty} \left(\frac{(2k - 1) q^{2k-1}}{1 + q^{2k-1}} - \frac{2k q^{2k}}{1 + q^{2k}}\right).$$

Áp dụng hệ quả $$(9)$$, ta được

$$\left(\sum_{j=-\infty}^{\infty} (-1)^j q^{j^2}\right)^4 = 1 - 8\sum_{k=1}^{\infty} \left(\frac{(2k - 1) q^{2k-1}}{1 + q^{2k-1}} - \frac{2k q^{2k}}{1 + q^{2k}}\right).$$

Thay $$q$$ bởi $$-q$$ thì ta được

$$\begin{aligned}
\left(\sum_{j=-\infty}^{\infty} q^{j^2}\right)^4 &= 1 + 8\sum_{k=1}^{\infty} \frac{(2k - 1) q^{2k-1}}{1 - q^{2k-1}} + 8\sum_{k=1}^{\infty} \frac{2k q^{2k}}{1 + q^{2k}} \\
&= 1 + 8\sum_{k=1}^{\infty} \frac{(2k - 1) q^{2k-1}}{1 - q^{2k-1}} + 8\sum_{k=1}^{\infty} \frac{2k q^{2k}}{1 - q^{2k}} - 8\sum_{k=1}^{\infty} \left(\frac{2k q^{2k}}{1 - q^{2k}} - \frac{2k q^{2k}}{1 + q^{2k}}\right) \\
&= 1 + 8\sum_{k=1}^{\infty} \frac{k q^k}{1 - q^k} - 8\sum_{k=1}^{\infty} \frac{4k q^{4k}}{1 - q^{4k}}.
\end{aligned}$$

Hay

$$\left(\sum_{j=-\infty}^{\infty} q^{j^2}\right)^4 = 1 + 8\sum_{k \not\equiv 0 \pmod{4}} \frac{k q^k}{1 - q^k}.$$

Từ đây định lý được chứng minh. $$\square$$

## Tài liệu

[1] *Euler's identities and Jacobi Triple Product Identity*: `https://cpb-us-w2.wpmucdn.com/blog.nus.edu.sg/dist/2/3912/files/2014/10/Chapter9-20ycqjr.pdf`

[2] M.D. Hirschhorn, *A simple proof of Jacobi four squares theorem*, The American Mathematical Monthly, March 1987.
