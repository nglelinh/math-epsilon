---
layout: epsilon_article
issue_slug: "so-10"
slug: "16-su-dung-modulo-trong-phuong-trinh-nghiem-nguyen-va-bai-toan-chia-het"
section: "Toán sơ cấp"
title: "Sử dụng Modulo trong phương trình nghiệm nguyên và bài toán chia hết"
author: "Lê Anh Dũng"
pages: "156–173"
year: 2016
lang: vi
permalink: /epsilon/so-10/su-dung-modulo-trong-phuong-trinh-nghiem-nguyen-va-bai-toan-chia-het/
---

**Tác giả:** Lê Anh Dũng (Trường THPT chuyên Huỳnh Mẫn Đạt - Kiên Giang)

Lựa chọn modulo là một trong các kĩ năng hay dùng trong việc giải phương trình nghiệm nguyên và bài toán chia hết. Chọn modulo nào, cơ sở nào để chọn modulo? Bài viết cung cấp một số cơ sở lý thuyết và các kĩ năng nhỏ trong việc suy luận tìm modulo.

---

## 1. Các kiến thức cơ sở sử dụng

### 1.1. Hàm Carmichael

Theo định lý Euler thì $$a^{\varphi(n)} \equiv 1 \pmod n$$ với mọi số nguyên dương $$a$$ nguyên tố cùng nhau với $$n$$. Tuy nhiên, $$\varphi(n)$$ không phải là số nguyên dương nhỏ nhất thỏa $$a^t \equiv 1 \pmod n$$.

**Định nghĩa 1.** Cho số nguyên dương $$n$$ ($$n \geqslant 2$$). $$\lambda(n)$$ là số nguyên dương nhỏ nhất thỏa mãn $$a^{\lambda(n)} \equiv 1 \pmod n$$ với mọi số nguyên dương $$a$$ mà $$(a, n) = 1$$. Hàm $$\lambda(n)$$ gọi là hàm Carmichael theo $$n$$.

**Định lý 1 (Tính chất của hàm Carmichael).**

i) Với mọi số nguyên dương $$a, b$$ nguyên tố cùng nhau, ta có $$\lambda(a \cdot b) = [\lambda(a), \lambda(b)]$$.

ii) $$\lambda(2) = 1$$; $$\lambda(4) = 2$$; $$\lambda(2^k) = 2^{k-2}$$ với mọi $$k \geqslant 3$$.  
$$\lambda(p^k) = p^{k-1}(p - 1)$$ với mọi số nguyên tố $$p, p \geqslant 3$$.  
Nếu $$n = p_1^{s_1} \cdot p_2^{s_2} \cdots p_m^{s_m}$$ thì $$\lambda(n) = [\lambda(p_1^{s_1}), \lambda(p_2^{s_2}), \dots, \lambda(p_m^{s_m})]$$.

*Nhận xét.* Trong giải toán ta thường dùng các nhận xét sau:

- Nếu $$a^2 \equiv 1 \pmod{p^s}$$ thì hoặc $$a \equiv 1 \pmod{p^s}$$ hoặc $$a \equiv -1 \pmod{p^s}$$ với $$p$$ là số nguyên tố lớn hơn $$2$$.
- Nếu $$a^2 \equiv 1 \pmod{2p^s}$$ thì hoặc $$a \equiv 1 \pmod{2p^s}$$ hoặc $$a \equiv -1 \pmod{2p^s}$$ với $$p$$ là số nguyên tố lớn hơn $$2$$.

Từ nhận xét trên, ta có các modulo hay dùng $$p^s, 2p^s, 4p^s$$.

---

### 1.2. Số mũ đúng

**Định nghĩa 2.** Cho $$p$$ là số nguyên tố, $$a$$ là số tự nhiên. $$\alpha$$ là số mũ đúng của $$a$$ theo $$p$$, kí hiệu là $$v_p(a)$$ nếu và chỉ nếu $$p^\alpha \mid a$$ và $$p^{\alpha+1}$$ không là ước của $$a$$.

**Định lý 2.** Ta có các tính chất sau:

1. $$v_p(ab) = v_p(a) + v_p(b)$$.
2. $$v_p(a^n) = n v_p(a)$$.
3. $$v_p(a + b) \geqslant \min\{v_p(a), v_p(b)\}$$, đẳng thức xảy ra khi $$v_p(a) \neq v_p(b)$$.
4. Với số nguyên dương $$n$$, số nguyên tố $$p$$ thì:
   - Nếu $$p \neq 2$$ và $$p \mid (x - y)$$ thì:

     $$v_p(x^n - y^n) = v_p(x - y) + v_p(n).$$

   - Nếu $$p = 2$$ và $$4 \mid (x - y)$$ thì:

     $$v_2(x^n - y^n) = v_2(x - y) + v_2(n).$$

   - Nếu $$p = 2$$ và $$2 \mid (x - y)$$, $$n$$ là số chẵn thì:

     $$v_2(x^n - y^n) = v_2(x^2 - y^2) + v_2(n) - 1.$$

   - Nếu $$p \mid (x + y)$$ và $$n$$ là số nguyên dương lẻ thì:

     $$v_p(x^n + y^n) = v_p(x + y) + v_p(n).$$

---

### 1.3. Cấp của phần tử

**Định nghĩa 3.** Cho số nguyên dương $$n > 1$$ và số nguyên $$a$$ nguyên tố cùng nhau với $$n$$, số $$k$$ được gọi là cấp của $$a$$ modulo $$n$$ (kí hiệu là $$\operatorname{ord}_n a$$) nếu $$k$$ là số nguyên dương nhỏ nhất để $$a^k \equiv 1 \pmod n$$.

**Định lý 3.** Ta có các tính chất sau:

i) $$\operatorname{ord}_n a \mid \lambda(n)$$.

ii) Nếu $$a^h \equiv 1 \pmod n$$ thì $$\operatorname{ord}_n a \mid h$$.

iii) $$a^x \equiv a^y \pmod n \iff \operatorname{ord}_n a \mid (x - y)$$ hay $$x = t \cdot \operatorname{ord}_n a + y$$ với $$(a, n) = 1$$.

iv) $$\operatorname{ord}_n a^s = \frac{\operatorname{ord}_n a}{(\operatorname{ord}_n a, s)}$$.

v) Nếu $$x \equiv 3 \pmod 8$$ hoặc $$x \equiv 5 \pmod 8$$ thì $$\operatorname{ord}_{2^k} x = 2^{k-2}$$ với mọi $$k \geqslant 3$$.

vi) Cho $$k$$ là số nguyên dương, và $$p$$ là một số nguyên tố lẻ. Xét tập $$S = \{a^k \mid a \neq 0\} \subset \mathbb{Z}_p$$. Khi đó $$\lvert S \rvert = \frac{p - 1}{(k, p - 1)}$$.

vii) Cho $$p$$ là số nguyên tố và $$d \mid (p - 1)$$. Khi đó phương trình $$x^d \equiv 1 \pmod p$$ có đúng $$\varphi(d)$$ nghiệm trong $$\mathbb{Z}_p$$.

---

### 1.4. Thặng dư bình phương

**Định nghĩa 4.** Giả sử $$m$$ là số nguyên dương và $$a$$ là số nguyên thỏa $$(a, m) = 1$$. Nếu phương trình đồng dư $$x^2 \equiv a \pmod m$$ có nghiệm thì ta nói $$a$$ là thặng dư bình phương của $$m$$. Ngược lại, ta nói $$a$$ là không thặng dư bình phương của $$m$$.

Nếu $$p$$ là số nguyên tố lẻ thì trong dãy $$1, 2, \dots, p - 1$$ có đúng $$\frac{p - 1}{2}$$ thặng dư bình phương.

Ta thường sử dụng kí hiệu Legendre như sau:

Cho $$p$$ là số nguyên tố lẻ và số nguyên $$a$$ không chia hết cho $$p$$. Ta kí hiệu:

$$\left(\frac{a}{p}\right) = \begin{cases} 1 & \text{nếu } a \text{ là thặng dư bình phương} \\ -1 & \text{nếu ngược lại} \end{cases}$$

**Định lý 4.** Ta có các tính chất sau:

i) *(Tiêu chuẩn Euler)* Giả sử $$p$$ là số nguyên tố lẻ và không là ước của số nguyên $$a$$. Khi đó:

$$\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p.$$

ii) Nếu $$p$$ là số nguyên tố lẻ và $$a$$ và $$b$$ không chia hết cho $$p$$ thì:

- $$a \equiv b \pmod p \Rightarrow \left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$$
- $$\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$$
- $$\left(\frac{a^2}{p}\right) = 1$$
- Nếu $$p$$ là số nguyên tố lẻ thì $$\left(\frac{-1}{p}\right) = \begin{cases} 1 & \text{khi } p \equiv 1 \pmod 4 \\ -1 & \text{khi } p \not\equiv 1 \pmod 4 \end{cases}$$
- Nếu $$p$$ là số nguyên tố lẻ thì $$\left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}}$$
- $$\left(\frac{2}{p}\right) = 1$$, nếu $$p \equiv \pm 1 \pmod 8$$; $$\left(\frac{2}{p}\right) = -1$$, nếu $$p \equiv \pm 3 \pmod 8$$

iii) *(Luật thuận nghịch bình phương)* Nếu $$p, q$$ là các số nguyên tố lẻ khác nhau thì:

$$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.$$

Do đó, $$\left(\frac{q}{p}\right) = \left(\frac{p}{q}\right)$$, nếu $$p \equiv 1 \lor q \equiv 1 \pmod 4$$ và $$\left(\frac{q}{p}\right) = -\left(\frac{p}{q}\right)$$, nếu $$p \equiv q \equiv 3 \pmod 4$$.

---

## 2. Một số bài toán áp dụng

**Bài toán 1 (IMO Shortlist 2002).** Tìm số nguyên dương $$t$$ nhỏ nhất sao cho tồn tại các số nguyên $$x_1, x_2, \dots, x_t$$ thỏa:

$$x_1^3 + x_2^3 + \dots + x_t^3 = 2002^{2002}.$$

*Phân tích và lời giải.* Ta thấy:

$$3 = \frac{1}{2} \cdot 6 = \frac{1}{2}\lambda(7) = \frac{1}{2}\lambda(9) = \frac{1}{2}\lambda(14) = \frac{1}{2}\lambda(18),$$

đó là các modulo đầu tiên ta xét tới.

Theo nhận xét trên, trước hết ta khảo sát các modulo $$9$$ của $$x^3, 2002^{2002}$$.

- Nếu $$3 \mid x$$ thì $$x^3 \equiv 0 \pmod 9$$.
- Nếu $$(x, 3) = 1$$ thì $$x^3$$ đồng dư $$1$$ hoặc $$-1$$ modulo $$9$$.

Như vậy, $$x_1^3 + x_2^3 + \dots + x_t^3$$ đồng dư từ $$-t$$ đến $$t$$ modulo $$9$$.

$$2002^{2002} \equiv 4^{2002} \equiv 4^{6 \cdot 333} \cdot 4^4 \equiv 4^4 \equiv 4 \pmod 9.$$

Như vậy, nếu $$t \leqslant 3$$ thì $$x_1^3 + x_2^3 + \dots + x_t^3$$ không đồng dư $$4$$ modulo $$9$$ nên đẳng thức sau:

$$x_1^3 + x_2^3 + \dots + x_t^3 = 2002^{2002}$$

không xảy ra.

Với $$t = 4$$, ta thử tìm $$1$$ nghiệm của phương trình:

$$x_1^3 + x_2^3 + x_3^3 + x_4^3 = 2002^{2002}.$$

Để ý $$2002^{2002} = \left(2002^{667}\right)^3 \cdot 2002$$, như vậy ta chỉ cần thử xây dựng các nghiệm dạng $$x_i = m_i 2002^{667}$$, với:

$$m_1^3 + m_2^3 + m_3^3 + m_4^3 = 2002.$$

Ta chọn $$m_1 = m_2 = 10; m_3 = m_4 = 1$$ thỏa yêu cầu này.

---

**Bài toán 2 (USAMO).** Xác định tất cả nghiệm không âm $$(x_1, x_2, \dots, x_{14})$$ của phương trình:

$$x_1^4 + x_2^4 + \dots + x_{14}^4 = 15999.$$

*Phân tích và giải.* Lũy thừa $$4$$ gợi cho ta xét modulo nào? $$\lambda(n) = 4 = 2^2 \Rightarrow n = 16$$.

Ta có $$x^4$$ đồng dư $$0$$ hoặc $$1$$ modulo $$16$$.

Do đó $$x_1^4 + x_2^4 + \dots + x_{14}^4$$ đồng dư $$0, 1, 2, \dots, 14$$ modulo $$16$$.

Mà $$15999 \equiv 15 \pmod{16}$$ (mâu thuẫn).

Vậy phương trình trên vô nghiệm.

---

**Bài toán 3 (USAMO 2005).** Chứng minh rằng hệ phương trình:

$$\begin{cases}
x^6 + x^3 + x^3 y + y = 147^{157} \\
x^3 + x^3 y + y^2 + y + z^9 = 157^{147}
\end{cases}$$

không có nghiệm nguyên $$x, y, z$$.

*Phân tích và lời giải.* Cộng hai phương trình ta được:

$$(x^3 + y + 1)^2 + z^9 = 147^{157} + 157^{147} + 1.$$

Đối với lũy thừa $$9$$, ta xét modulo nào? Để ý:

$$9 = \frac{1}{2} \cdot 18 = \frac{1}{2}\lambda(19) = \frac{1}{2}\lambda(27) = \frac{1}{2}\lambda(54),$$

nên ta có thể xét theo các modulo này trước tiên.

Lũy thừa $$2$$, ta xét các modulo $$3, 4, 5, 8$$; sử dụng thặng dư bình phương để kiểm tra nghiệm.

Ta bắt đầu với modulo $$p = 19$$. Ta có:

$$z^9 \equiv 0, \pm 1 \pmod{19}$$

$$147^{157} \equiv (-5)^{18 \cdot 8 + 13} \equiv -5^{13} \equiv 2 \pmod{19}$$

$$157^{147} \equiv 5^{18 \cdot 8 + 3} \equiv 5^3 \equiv 11 \pmod{19}.$$

Suy ra:

$$(x^3 + y + 1)^2 = 147^{157} + 157^{147} + 1 - z^9 \equiv 13, 14, 15 \pmod{19}.$$

Áp dụng tính chất ta tính được:

$$\left(\frac{13}{19}\right) = -1, \qquad \left(\frac{14}{19}\right) = -1, \qquad \left(\frac{15}{19}\right) = -1$$

nên điều này không xảy ra.

---

**Bài toán 4 (USAJMO 2013).** Tìm tất cả các số nguyên $$a, b$$ sao cho $$a^5 b + 3$$ và $$ab^5 + 3$$ đều là lập phương của một số nguyên.

*Phân tích và lời giải.* Giả sử:

$$\begin{cases}
a^5 b + 3 = x^3 \\
ab^5 + 3 = y^3
\end{cases}$$

với $$x, y \in \mathbb{Z}$$. Suy ra:

$$(ab)^6 = (a^5 b)(ab^5) = (x^3 - 3)(y^3 - 3). \qquad (*)$$

Lũy thừa $$6, 3$$ gợi ý cho ta xét các modulo $$9$$ và $$18$$. $$\lambda(9) = 6$$ nên $$(ab)^6 \equiv 0, 1 \pmod 9$$.

$$x^3, y^3 \equiv 0, \pm 1 \pmod 9$$. Kết hợp $$(*)$$ ta có:

$$\begin{cases}
x^3 \equiv 0 \pmod 9 \\
y^3 \equiv 0 \pmod 9 \\
(ab)^6 \equiv 0 \pmod 9
\end{cases} \Rightarrow \begin{cases}
3 \mid x \\
3 \mid y \\
3 \mid ab
\end{cases}$$

- Nếu $$3 \mid a$$ thì từ $$a^5 b + 3 = x^3$$ ta được điều vô lý vì $$27 \mid x^3$$, $$27 \mid a^5 b$$ (mà $$3 \not\vdots 27$$).
- Nếu $$3 \mid b$$ thì từ $$ab^5 + 3 = y^3$$ ta được điều vô lý vì $$27 \mid y^3$$, $$27 \mid ab^5$$.

Vậy không tồn tại các số nguyên $$a, b$$ thỏa điều kiện bài toán.

---

**Bài toán 5 (MOP 2002).** Chứng minh rằng phương trình $$x^6 = y^5 + 24$$ không có nghiệm nguyên.

*Phân tích và lời giải.* Ta tìm một modulo chung cho hai lũy thừa $$5, 6$$. Với mong muốn số đồng dư hai vế là tối thiểu. Như vậy, $$5 \cdot 6 \mid (p - 1)$$, $$p = 31$$ là trường hợp đầu tiên ta xét.

$$x^6$$ có $$1 + \frac{30}{(6, 30)} = 6$$ đồng dư; $$y^5$$ có $$1 + \frac{30}{(5, 30)} = 7$$ đồng dư, như vậy khả năng các đồng dư của hai vế không bằng nhau.

$$y^5$$ có các đồng dư $$0, 1, 5, 6, 25, 26, 30$$ theo modulo $$31$$.

Suy ra $$y^5 + 24$$ có các đồng dư $$24, 25, 29, 30, 18, 19, 23$$ theo modulo $$31$$.

$$x^6$$ có các đồng dư $$0, 1, 2, 4, 8, 16$$ theo modulo $$31$$.

Vậy phương trình trên không có nghiệm nguyên.

Tiếp theo, ta phân tích một số kĩ năng chọn modulo với các phương trình dạng lũy thừa chứa biến trên mũ.

---

**Bài toán 6.** Tìm các nghiệm nguyên dương của phương trình:

$$2^x + 3^y = 5^z.$$

*Phân tích và lời giải.*

- Dự đoán nghiệm phương trình $$(x; y; z) = (1; 1; 1), (4; 2; 2)$$.
- Đối với lũy thừa có cơ số đã xác định, thường phương án đầu tiên ta thử phân tích nhân tử về dạng $$A \cdot B = a^x$$, xét ước chung của $$A, B$$ để đưa về hệ. Để phân tích nhân tử, thường ta quan tâm đến các hằng đẳng thức cùng số mũ.
- Các modulo thường dùng trước hết để xét lũy thừa là $$a^{n+1}$$ với $$n$$ là nghiệm lớn nhất của phương trình, các modulo có đồng dư $$1$$.
- Để ý $$5 \equiv 1 \pmod{2^2}$$; $$3 \equiv -1 \pmod{2^2}$$, $$3^2 \equiv 1 \pmod{2^3}$$. Do đó, ta có thể xét các modulo $$4, 8$$. Để xét các modulo này ta chia thành các trường hợp.

**TH1:** $$x = 1$$, phương trình trở thành:

$$2 + 3^y = 5^z.$$

Phương trình có nghiệm $$(1; 1; 1)$$.

Xét $$z \geqslant 2$$, suy ra $$3^y \equiv 5^z - 2 \equiv -2 \pmod{25}$$.

| $$r$$ | $$3^r \pmod{25}$$ | $$r$$ | $$3^r \pmod{25}$$ |
|---|---|---|---|
| $$1$$ | $$3$$ | $$9$$ | $$18$$ |
| $$2$$ | $$9$$ | $$10$$ | $$4$$ |
| $$3$$ | $$2$$ | $$11$$ | $$12$$ |
| $$4$$ | $$6$$ | $$12$$ | $$11$$ |
| $$5$$ | $$18$$ | $$13$$ | $$-2$$ |
| $$6$$ | $$4$$ | $$14$$ | $$-6$$ |
| $$7$$ | $$12$$ | $$15$$ | $$7$$ |
| $$8$$ | $$11$$ | $$16$$ | $$21$$ |

$$\lambda(25) = 20$$ do đó $$\operatorname{ord}_{25} 3 \mid 20$$, suy ra $$\operatorname{ord}_{25} 3 = 20$$.

$$3^y \equiv -2 \equiv 3^{13} \pmod{25}$$, theo tính chất cấp phần tử suy ra $$y = 13 + 20k$$.

$$3^y = 3^{13 + 20k} = 3^{13} \cdot (3^{20})^k$$ ta xét modulo nào? Modulo $$11$$ là modulo xét trước để cố định số đồng dư của $$3^y$$.

$$5^z \equiv 2 + (3^{10})^{1+2k} \cdot 3^3 \equiv 7 \pmod{11}.$$

| $$z$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ |
|---|---|---|---|---|---|
| $$5^z \pmod{11}$$ | $$5$$ | $$3$$ | $$4$$ | $$9$$ | $$1$$ |

Do đó không có giá trị nào của $$z$$ để $$5^z \equiv 7 \pmod{11}$$.

**TH2:** $$x = 2$$, phương trình trở thành:

$$4 + 3^y = 5^z,$$

suy ra $$z \geqslant 2$$. Suy ra:

$$3^y \equiv 5^z - 4 \equiv 21 \equiv 3^{16} \pmod{25} \Rightarrow y = 16 + 20k.$$

Khi đó:

$$5^z \equiv 4 + (3^{10})^{1+2k} \cdot 3^6 \equiv 7 \pmod{11} \quad \text{(vô lí)}.$$

**TH3:** $$x \geqslant 3$$. Khi đó:

$$(-1)^y \equiv 5^z - 2^x \equiv 1^z - 0 \pmod 4 \Rightarrow y = 2n.$$

Nên:

$$5^z \equiv 3^y + 2^x \equiv 9^n \equiv 1 \pmod 8,$$

mà $$\operatorname{ord}_8 5 = 2$$ suy ra $$z = 2m$$. Suy ra:

$$2^x = 5^{2m} - 3^{2n} = (5^m + 3^n)(5^m - 3^n).$$

Suy ra:

$$\begin{cases} 5^m - 3^n = 2^s \\ 5^m + 3^n = 2^r \end{cases}$$

với $$r > s, r + s = x$$. Nên $$s = 1$$, ta có:

$$\begin{cases} 2 \cdot 5^m = 2^r + 2^s \\ 2 \cdot 3^n = 2^r - 2^s \end{cases} \quad \text{hay} \quad \begin{cases} 5^m = 2^{r-1} + 1 \\ 3^n = 2^{r-1} - 1 \end{cases}$$

và $$5^m - 3^n = 2$$.

Phương trình có nghiệm $$m = n = 1$$ (tức $$x = 4, y = 2, z = 2$$).

Vậy phương trình đã cho chỉ có $$2$$ nghiệm $$(x; y; z)$$ là $$(1; 1; 1)$$ và $$(4; 2; 2)$$.

---

**Bài toán 7.** Tìm nghiệm nguyên dương của phương trình:

$$2^x + 3 = 11^y.$$

*Phân tích và lời giải.* Phương trình có nghiệm $$(x; y) = (3; 1)$$.

Trong phương trình modulo đầu tiên ta có thể sử dụng là modulo $$11$$.

Vì $$2^5 \equiv 32 \equiv -1 \pmod{11}$$ nên $$\operatorname{ord}_{11} 2 = 10$$.

$$2^3 \equiv -3 \pmod{11}$$ nên $$2^x \equiv -3 \equiv 2^3 \pmod{11}$$. Suy ra $$x = 3 + 10n$$.

Điều này chưa sử dụng được.

Với $$x \geqslant 4$$:

$$11^y \equiv 2^x + 3 \equiv 3 \pmod{2^x},$$

và $$11 \equiv 3 \pmod 8$$ nên $$\operatorname{ord}_{2^4} 11 = 2^2 = 4$$; $$11^3 \equiv 3 \pmod{2^4}$$ do đó $$y = 4k + 3$$, dạng modulo này nhỏ sẽ dễ "trùng lặp đồng dư".

Ta tăng modulo lên $$2^5$$.

Ta chứng minh phương trình không có nghiệm $$x \geqslant 5$$ bằng cách lựa chọn modulo theo sơ đồ như bài trên.

**Bước 1:** Sử dụng modulo $$2^5$$ tìm dạng của $$y$$:

$$11^y \equiv 2^x + 3 \equiv 3 \pmod{32}.$$

Từ $$\operatorname{ord}_{2^5} 11 = 2^{5-2} = 8$$; $$11^7 \equiv 3 \pmod{32}$$; $$11^y \equiv 11^7 \pmod{32}$$ suy ra $$y = 8k + 7$$.

Phương trình trở thành:

$$2^x = 11^{8k+7} - 3 = (11^8)^k \cdot 11^7 - 3.$$

**Bước 2:** Tìm số nguyên tố $$p$$ sao cho hai vế không cùng đồng dư, muốn vậy cách dễ nhất là chọn modulo $$p$$ sao cho $$11^8 \equiv \pm 1 \pmod p$$ và $$\operatorname{ord}_p 2$$ là nhỏ.

Chú ý $$8 = \frac{1}{2}(17 - 1)$$ và $$2^4 = 16 \equiv -1 \pmod{17}$$, ta xét mod $$17$$.

$$2^x$$ có $$4 \cdot 2 = 8$$ đồng dư; vế phải có $$2$$ đồng dư, vậy khả năng không trùng là lớn.

$$11^2 \equiv (-6)^2 \equiv 2 \pmod{17}, \quad 11^4 \equiv 4 \pmod{17}, \quad 11^8 \equiv -1 \pmod{17}, \quad 11^7 \equiv 3 \pmod{17}.$$

Suy ra $$2^x \equiv (11^8)^k \cdot 11^7 - 3 \equiv 0 \pmod{17}$$ hoặc $$2^x \equiv (11^8)^k \cdot 11^7 - 3 \equiv -6 \pmod{17}$$.

Ta khảo sát các đồng dư modulo $$17$$ của $$2^x$$ với $$x = 3 + 10n$$ (suy ra $$x$$ lẻ).

| $$x \pmod 8$$ | $$1$$ | $$3$$ | $$5$$ | $$7$$ |
|---|---|---|---|---|
| $$2^x \pmod{17}$$ | $$2$$ | $$8$$ | $$-2$$ | $$-8$$ |

Vậy hai vế không cùng đồng dư với modulo $$17$$.

---

**Bài toán 8 (Ấn Độ).** Tìm nghiệm nguyên dương của phương trình:

$$7^x = 3^y + 4.$$

*Phân tích và lời giải.* Phương trình có nghiệm $$(1; 1)$$ và $$y = 2$$ không thỏa phương trình.

Ta có $$3^y \equiv 7^x - 4 \equiv 3 \pmod 7$$ mà $$3^3 \equiv -1 \pmod 7$$, $$\operatorname{ord}_7 3 = 6$$ nên $$y = 1 + 6t$$.

Ta chứng minh $$y \geqslant 3$$ không thỏa.

**Bước 1:** Từ phương trình suy ra:

$$7^x \equiv 3^y + 4 \equiv 4 \pmod{3^3}.$$

Trước hết ta xác định $$\operatorname{ord}_{3^n} 7$$. Đặt $$\operatorname{ord}_{3^n} 7 = 3^i \cdot k$$ với $$(k, 3) = 1, i \leqslant n - 1$$.

Ta có:

$$v_3\left(7^{3^i \cdot k} - 1\right) = v_3(7 - 1) + v_3(3^i \cdot k) = i + 1 \geqslant n.$$

Suy ra $$i \geqslant n - 1$$ nên $$i = n - 1$$.

Vậy $$\operatorname{ord}_{3^n} 7 = 3^{n-1}$$, do đó $$\operatorname{ord}_{3^3} 7 = 9$$.

Lại có $$7^8 \equiv 4 \equiv 7^x \pmod{27}$$, suy ra $$x = 9q + 8$$.

Phương trình trở thành:

$$(7^9)^q \cdot 7^8 - 4 = 3^y.$$

**Bước 2:** Tìm số nguyên tố $$p$$ sao cho $$7^9 \equiv \pm 1 \pmod p$$ và $$\operatorname{ord}_p 3$$ là nhỏ. Vì:

$$7^9 - 1 = (7^3 - 1)(7^6 + 7^3 + 1) = (7^3 - 1) \cdot 3 \cdot 37 \cdot 1063$$

nên ta chọn $$p = 37$$.

Ta có:

$$7^2 \equiv 12 \pmod{37}, \quad 7^4 \equiv 12^2 \equiv -4 \pmod{37}, \quad 7^8 \equiv 16 \pmod{37}.$$

Vậy $$(7^9)^q \cdot 7^8 - 4 \equiv 12 \pmod{37}$$.

Ta khảo sát các đồng dư modulo $$37$$ của $$3^y$$ với $$y = 1 + 6t$$:

| $$y \pmod{18}$$ | $$1$$ | $$7$$ | $$13$$ | $$19$$ | $$25$$ | $$31$$ |
|---|---|---|---|---|---|---|
| $$3^y \pmod{37}$$ | $$3$$ | $$4$$ | $$30$$ | $$25$$ | $$21$$ | $$28$$ |

Vậy hai vế không cùng đồng dư với modulo $$37$$.

Đối với các phương trình lũy thừa có biểu thức $$a^u \pm 1$$ thì các bổ đề LTE và kiến thức về cấp là thực sự hữu dụng. Ta xét các ví dụ sau đây.

---

**Bài toán 9 (1995 Czech – Slovak Match).** Giải phương trình nghiệm nguyên dương $$p^x - y^p = 1$$ với $$p$$ là số nguyên tố lẻ.

*Phân tích và lời giải.* Phương trình được viết lại $$p^x = y^p + 1$$, suy ra $$p \mid (y + 1)$$.

Áp dụng bổ đề LTE ta có:

$$x = v_p(y^p + 1) = v_p(y + 1) + v_p(p) = 1 + v_p(y + 1).$$

Suy ra $$y + 1 = p^{x-1}$$ và:

$$\frac{y^p + 1}{y + 1} = p.$$

Ta có:

$$(y + 1)^2 = y^2 + 2y + 1 < y^3 + 1$$

hay:

$$y^3 - y^2 - 2y = y(y^2 - y - 2) > 0 \quad \forall y \geqslant 3.$$

Suy ra với mọi $$y \geqslant 3$$:

$$p = \frac{y^p + 1}{y + 1} \geqslant \frac{y^3 + 1}{y + 1} > y + 1,$$

vô lí vì $$y + 1 = p^{x-1}$$ (nếu $$x = 1$$ thì $$y = 0$$).

Vậy ta phải có $$y = 2$$, suy ra $$p^{x-1} = 3 \Rightarrow \begin{cases} x = 2 \\ p = 3 \end{cases}$$.

Vậy phương trình có nghiệm $$x = 2, y = 2, p = 3$$.

---

**Bài toán 10 (IMO lần 31).** Giải phương trình nghiệm nguyên dương:

$$2^x + 1 = x^2 y.$$

*Phân tích và lời giải.* Phương trình có nghiệm $$(x; y) = (1; 3), (3; 1)$$.

Xét $$x \geqslant 3$$, từ phương trình suy ra $$x, y$$ là các số lẻ.

Phương trình có lũy thừa có $$a^u \pm 1$$ có thể sử dụng cấp để xét. Một trong các modulo hay dùng là ước nguyên tố của nhân tử.

Ta thử xét theo modulo $$p$$, với $$p$$ là ước của $$x$$. $$2^x = x^2 y - 1 \equiv -1 \pmod p$$ nên $$2^{2x} \equiv 1 \pmod p$$.

Đặt $$u = \operatorname{ord}_p 2 > 1$$, ta có $$u \mid (p - 1)$$. Suy ra $$u \mid 2x$$.

Vậy $$p$$ chọn như thế nào?

- Nếu $$p = 3$$ thì hai điều này là như nhau. Vậy ta phải xét tới số mũ chính xác của $$3$$ trong $$x$$ là bao nhiêu?
- Nếu $$p > 3$$, thì chọn $$p$$ như thế nào trong số các ước của $$x$$, để các ước không trùng nhau, ta sẽ chọn $$p$$ là ước nguyên tố nhỏ nhất khác $$3$$ của $$x$$.

$$v_3(x^2 y) = v_3(2^x + 1^x) = v_3(2 + 1) + v_3(x).$$

Suy ra $$2v_3(x) + v_3(y) = 1 + v_3(x)$$ từ đây ta được $$v_3(x) + v_3(y) = 1$$.

Đặt $$x = 3^k \cdot d$$ với $$k = 0$$ hoặc $$1$$; $$(d, 3) = 1$$. Ta sẽ chứng minh $$d = 1$$.

Vì $$2^x = x^2 y - 1 \equiv -1 \pmod x$$, gợi ta có thể sử dụng định lý về cấp của $$2$$.

Nếu $$d > 1$$, gọi $$p$$ là ước nguyên tố nhỏ nhất của $$d$$, cũng là ước nguyên tố khác $$3$$ nhỏ nhất của $$x$$. Do $$(d, 3) = 1$$ nên $$p \geqslant 5$$.

Đặt $$u = \operatorname{ord}_p 2 > 1, u \mid (p - 1)$$. $$2^x = x^2 y - 1 = 3^{2k} d^2 y - 1 \equiv -1 \pmod p$$ nên $$2^{2x} \equiv 1 \pmod p$$. Suy ra $$u \mid 2x$$.

Vì $$p$$ là ước nguyên tố khác $$3$$ nhỏ nhất của $$x$$ và $$(x, p - 1) \in \{1, 3\}$$ nên $$u \in \{2, 3, 6\}$$.

Mà $$p \mid 2^u - 1$$ nên $$p = 7$$.

Suy ra $$2^x + 1 \equiv 0 \pmod 7$$ điều này mâu thuẫn vì bảng đồng dư sau:

| $$x \pmod 3$$ | $$1$$ | $$2$$ | $$3$$ |
|---|---|---|---|
| $$2^x \pmod 7$$ | $$2$$ | $$4$$ | $$1$$ |

---

**Bài toán 11 (Trung Quốc 2009).** Tìm tất cả các cặp số nguyên tố $$p, q$$ thỏa:

$$pq \mid 5^p + 5^q.$$

*Phân tích và lời giải.* Các lũy thừa cùng cơ số có thể tạo dạng $$a^u \pm 1$$:

$$a^m \pm a^n = a^n (a^{m-n} \pm 1).$$

- Nếu $$p = q$$, ta được $$p^2 \mid 2 \cdot 5^p$$, suy ra $$p = q = 5$$.
- Nếu trong hai số $$p, q$$ có $$1$$ số bằng $$5$$, giả sử $$p = 5 \neq q$$, suy ra $$q \mid 5^5 + 5^q$$. Theo Fermat $$5^q \equiv 5 \pmod q$$, suy ra $$0 \equiv 5^5 + 5^q \equiv 5^5 + 5 \pmod q$$, suy ra $$q \mid 5^5 + 5$$ nên $$q = 2$$ hoặc $$313$$.
- Nếu trong hai số $$p, q$$ có $$1$$ số bằng $$2$$, giả sử $$p = 2 \neq q$$, suy ra $$q \mid 5^2 + 5^q$$. Theo Fermat $$5^q \equiv 5 \pmod q$$, suy ra $$0 \equiv 5^2 + 5^q \equiv 5^2 + 5 \pmod q$$, suy ra $$q \mid 5^2 + 5$$ nên $$q = 3$$ hoặc $$5$$.
- Nếu $$p \neq q$$ và $$p, q$$ khác $$5$$, khác $$2$$. Ta có $$0 \equiv 5^p + 5^q \equiv 5 + 5^q \pmod p$$, suy ra $$5^{q-1} \equiv -1 \pmod p$$. Tương tự $$5^{p-1} \equiv -1 \pmod q$$. Suy ra:

  $$\begin{cases} 5^{2p-2} \equiv 1 \pmod q \\ 5^{2q-2} \equiv 1 \pmod p \end{cases} \Rightarrow \begin{cases} \operatorname{ord}_q 5 \mid 2p - 2 \\ \operatorname{ord}_p 5 \mid 2q - 2 \end{cases}$$

  Mặt khác $$5^{p-1} \equiv -1 \not\equiv 1 \pmod q$$ nên $$\operatorname{ord}_q 5$$ không là ước của $$p - 1$$.

  Suy ra $$v_2(\operatorname{ord}_q 5) = v_2(2p - 2) = 1 + v_2(p - 1)$$.

  Tương tự $$v_2(\operatorname{ord}_p 5) = v_2(2q - 2) = 1 + v_2(q - 1)$$.

  Mặt khác từ $$\begin{cases} \operatorname{ord}_q 5 \mid q - 1 \\ \operatorname{ord}_p 5 \mid p - 1 \end{cases}$$ suy ra $$\begin{cases} v_2(\operatorname{ord}_q 5) \leqslant v_2(q - 1) \\ v_2(\operatorname{ord}_p 5) \leqslant v_2(p - 1) \end{cases}$$.

  Kết hợp điều trên suy ra:

  $$\begin{cases} 1 + v_2(p - 1) \leqslant v_2(q - 1) \\ 1 + v_2(q - 1) \leqslant v_2(p - 1) \end{cases} \quad \text{(vô lý)}.$$

---

**Bài toán 12 (Bulgaria).** Tìm tất cả các số nguyên tố $$p, q$$ thỏa mãn:

$$pq \mid (5^p - 2^p)(5^q - 2^q).$$

*Phân tích và lời giải.* Ta tạo dạng $$a^u \pm 1$$ như thế nào? Hai lũy thừa cùng số mũ, thường ta nhân phần tử nghịch đảo.

$$5^p \equiv 2^p \pmod q$$, ta nhân vào hai vế phần tử nghịch đảo của $$2$$ sẽ tạo ra dạng $$a^u \pm 1$$. Rõ ràng, $$p, q \notin \{2, 5\}$$.

- Nếu $$p \mid 5^p - 2^p$$, theo Fermat ta có:

  $$5^p - 2^p \equiv 5 - 2 \equiv 3 \pmod p,$$

  suy ra $$p = 3$$. Lúc này:

  $$3q \mid (5^3 - 2^3)(5^q - 2^q) \quad \text{hay} \quad q \mid 39(5^q - 2^q),$$

  tương tự như trên suy ra $$q = 3$$ hoặc $$q = 13$$.
- Nếu $$q \mid 5^q - 2^q$$, ta cũng được $$q = 3$$ hoặc $$p = 13$$.
- Xét $$\begin{cases} q \mid 5^p - 2^p \\ p \mid 5^q - 2^q \end{cases}$$, $$p, q \neq 3$$.

  Do $$(2, q) = 1$$ nên tồn tại $$m, n$$ sao cho $$2m + nq = 1$$ hay $$2m \equiv 1 \pmod q$$.

  Suy ra $$(5 \cdot m)^p \equiv (2m)^p \equiv 1 \pmod q$$, do đó $$\operatorname{ord}_q(5m) \in \{1, p\}$$ và $$\operatorname{ord}_q(5m) \mid q - 1$$.

  Nếu $$\operatorname{ord}_q(5m) = 1$$, hay $$5m \equiv 1 \pmod q$$. Suy ra $$2 \equiv 2(5m) \equiv 5 \cdot 2m \equiv 5 \pmod q$$, do đó $$q = 3$$ (mâu thuẫn).

  Vậy $$\operatorname{ord}_q(5m) = p$$, suy ra $$p \mid q - 1 \quad (*)$$.

  Tương tự cũng từ $$5^q \equiv 2^q \pmod p$$, ta có $$q \mid p - 1$$ điều này mâu thuẫn với $$(*)$$.

Vậy $$(p; q) = (3; 3), (3; 13), (13; 3)$$.

---

**Bài toán 13 (USA TST 2003).** Tìm tất cả các số nguyên tố $$p, q, r$$ sao cho:

$$p \mid q^r + 1, \quad q \mid r^p + 1, \quad r \mid p^q + 1.$$

*Phân tích và lời giải.* Nếu $$p, q, r$$ đều khác $$2$$. Từ giả thiết suy ra:

$$\begin{cases} p \mid q^{2r} - 1 \\ q \mid r^{2p} - 1 \\ r \mid p^{2q} - 1 \end{cases}, \quad \text{do đó} \quad \begin{cases} \operatorname{ord}_p q \in \{1, 2, r, 2r\} \\ \operatorname{ord}_q r \in \{1, 2, p, 2p\} \\ \operatorname{ord}_r p \in \{1, 2, q, 2q\} \end{cases} \quad (*)$$

- Nếu $$\operatorname{ord}_p q, \operatorname{ord}_q r, \operatorname{ord}_r p \in \{1, 2\}$$ thì:

  $$\begin{cases} q^2 \equiv 1 \pmod p \\ p^2 \equiv 1 \pmod r \\ r^2 \equiv 1 \pmod q \end{cases} \Rightarrow \begin{cases} q \equiv \pm 1 \pmod p \\ p \equiv \pm 1 \pmod r \\ r \equiv \pm 1 \pmod q \end{cases}$$

  Suy ra $$\begin{cases} q \pm 1 \geqslant 2p \\ p \pm 1 \geqslant 2r \\ r \pm 1 \geqslant 2q \end{cases}$$, điều này vô lí vì $$p, q, r \geqslant 3$$.
- Vậy trong $$3$$ số $$\operatorname{ord}_p q, \operatorname{ord}_q r, \operatorname{ord}_r p$$ phải có ít nhất một số lớn hơn $$2$$, giả sử $$\operatorname{ord}_p q = 2r$$ (hoặc $$r$$; nếu bằng $$r$$ thì $$q^r \equiv 1 \not\equiv -1 \pmod p$$, vô lí). Suy ra $$2r \mid p - 1$$, do đó $$p \equiv 1 \pmod r$$, $$p^q + 1 \equiv 2 \pmod r$$ trái giả thiết.
- Vậy trong $$3$$ số $$p, q, r$$ phải có ít nhất một số bằng $$2$$. Giả sử $$p = 2$$. Suy ra $$q, r$$ là các số nguyên tố lẻ, do đó tương tự chứng minh trên ta cũng có $$\operatorname{ord}_r 2 \in \{2, 2q\}$$.
  - Nếu $$\operatorname{ord}_r 2 = 2$$ thì $$r = 3$$ và $$q \mid 3^2 + 1$$ nên $$q = 5$$.
  - Nếu $$\operatorname{ord}_r 2 = 2q$$ suy ra $$2q \mid r - 1$$, do đó $$r \equiv 1 \pmod q$$, vì vậy $$r^2 + 1 \equiv 2 \pmod q$$ (mâu thuẫn giả thiết).

Vậy $$(p; q; r) = (2; 3; 5)$$ và các hoán vị vòng quanh của nó.

Các bài tập sau ta phân tích một số kĩ năng chọn modulo "không có sẵn". Các modulo thường là các nhân tử nguyên tố nào đó.

---

**Bài toán 14.** Cho $$p \geqslant 5$$ là số nguyên tố, $$n$$ là số nguyên dương sao cho các số $$p - 1, pn, n + 1$$ đôi một không có chung ước lớn hơn $$2$$. Chứng minh rằng phương trình sau không có nghiệm nguyên dương $$x, y$$:

$$2 + x + x^2 + \dots + x^{p-1} = y^{n+1}.$$

*Phân tích và lời giải.* Giả sử tồn tại các số nguyên dương $$x, y$$ thỏa phương trình:

$$2 + x + x^2 + \dots + x^{p-1} = y^{n+1}. \qquad (1)$$

Viết lại $$(1)$$:

$$1 + x + x^2 + \dots + x^{p-1} = y^{n+1} - 1.$$

Nếu $$x = 1$$, ta có:

$$p = y^{n+1} - 1 = (y - 1)(y^n + y^{n-1} + \dots + y + 1),$$

suy ra $$y - 1 = 1$$ và $$p = 2^{n+1} - 1$$.

Đặt $$\operatorname{ord}_p 2 = u$$, $$u \geqslant 3$$, $$u \mid (p - 1)$$. Mà $$2^{n+1} \equiv 1 \pmod p$$ nên $$u \mid (n + 1)$$.

Vậy $$(n + 1, p - 1) \geqslant u > 2$$ mâu thuẫn giả thiết.

- Với $$x \geqslant 2$$, ta có:

  $$x^{p-1} + x^{p-2} + \dots + x + 1 = \frac{x^p - 1}{x - 1} = y^{n+1} - 1 = (y - 1)(y^n + y^{n-1} + \dots + y + 1).$$

  Ta khảo sát các ước nguyên tố của $$\frac{x^p - 1}{x - 1}$$.

  Xét $$q$$ là một ước nguyên tố bất kì của $$\frac{x^p - 1}{x - 1}$$.

  Nếu $$x \equiv 1 \pmod q$$ thì:

  $$0 \equiv \frac{x^p - 1}{x - 1} = 1 + x + x^2 + \dots + x^{p-1} \equiv p \pmod q$$

  suy ra $$p = q$$.

  Nếu $$x \not\equiv 1 \pmod q$$, từ $$x^p \equiv 1 \pmod q$$ và $$p$$ là số nguyên tố thì $$p = \operatorname{ord}_q x$$.

  Mặt khác $$x^{q-1} \equiv 1 \pmod q$$ suy ra $$p \mid (q - 1)$$.

  Vậy tất cả các ước nguyên tố $$q$$ của $$\frac{x^p - 1}{x - 1}$$ thì $$q = p$$ hoặc $$q \equiv 1 \pmod p$$.

  Dẫn tới hai số $$y - 1$$ và $$y^n + y^{n-1} + \dots + y + 1$$ hoặc chia hết cho $$p$$ hoặc có số dư là $$1$$ khi chia cho $$p$$. $$(*)$$

  - **TH1:** $$y - 1 \equiv 0 \pmod p \iff y \equiv 1 \pmod p$$, suy ra:

    $$y^n + y^{n-1} + \dots + y + 1 \equiv n + 1 \pmod p.$$

    Theo $$(*)$$ suy ra $$n + 1 \equiv 1 \pmod p$$ hoặc $$p \mid (n + 1)$$, điều này mâu thuẫn giả thiết các số $$p - 1, pn, n + 1$$ đôi một không có chung ước lớn hơn $$2$$.
  - **TH2:** $$y - 1 \equiv 1 \pmod p \iff y \equiv 2 \pmod p$$. Khi đó:

    $$y^n + y^{n-1} + \dots + y + 1 \equiv 2^{n+1} - 1 \pmod p.$$

    Theo $$(*)$$ suy ra hoặc:

    $$2^{n+1} - 1 \equiv 0 \pmod p \qquad (1)$$

    hoặc:

    $$2^{n+1} - 1 \equiv 1 \pmod p.$$

    Mà $$2^{n+1} - 1 \equiv 1 \pmod p$$ cho ta $$2^{n+1} - 2 \equiv 0 \pmod p$$, suy ra:

    $$2^n \equiv 1 \pmod p. \qquad (2)$$

    Đặt $$\operatorname{ord}_p 2 = u; u \geqslant 3, u \mid (p - 1)$$.

    Từ $$(1)$$ suy ra $$u \mid (n + 1), u \mid (p - 1)$$ mâu thuẫn giả thiết.

    Từ $$(2)$$ suy ra $$u \mid n, u \mid (p - 1)$$ mâu thuẫn giả thiết.

Tóm lại trong các trường hợp ta đều có điều giả sử ban đầu là sai. Bài toán được chứng minh.

---

**Bài toán 15 (Turkey TST 2013).** Kí hiệu $$\varphi(n)$$ là phi hàm Euler của $$n$$. Giải phương trình nghiệm nguyên dương ($$n \geqslant 2$$) sau:

$$2^n + (n - \varphi(n) - 1)! = n^m + 1.$$

*Phân tích và lời giải.* Ta có:

$$2^n - 1 = n^m - (n - \varphi(n) - 1)!.$$

Ta chọn số nguyên tố ước của $$n$$, để đảm bảo $$p \mid (n - \varphi(n) - 1)!$$ ta phải xét xem khi nào $$n - \varphi(n) - 1 \geqslant p$$.

Đặt $$n = p_1^{r_1} \cdots p_s^{r_s}$$, với $$p_1 < p_2 < \dots < p_s$$, xét $$p = p_1$$.

- Nếu $$s \geqslant 2$$ thì:

  $$n - \varphi(n) - 1 = p_1^{r_1} \cdots p_s^{r_s} - p_1^{r_1 - 1} \cdots p_s^{r_s - 1} [p_1 \cdots p_s - (p_1 - 1) \cdots (p_s - 1)] \dots$$

  *(Thực tế:)*

  $$n - \varphi(n) = p_1^{r_1 - 1} \cdots p_s^{r_s - 1} [p_1 \cdots p_s - (p_1 - 1) \cdots (p_s - 1)] > p_1 \cdots p_s - (p_1 - 1) \cdots (p_s - 1) > p_1 p_2 \cdots p_{s-1}(p_s - 1) > p_1,$$

  do đó $$n - \varphi(n) - 1 \geqslant p$$.
- Nếu $$s = 1$$, $$n - \varphi(n) - 1 = p^{r-1} - 1 < p$$ khi $$\left[\begin{array}{l} r = 1 \\ r = 2, p = 2 \end{array}\right.$$.

- **TH1:** $$n = p$$ là số nguyên tố, $$2^p + 1 = p^m + 1$$ suy ra $$p = 2, m = 2$$.
- **TH2:** $$n = 2^2$$, suy ra $$2^4 + 1 = 4^m + 1$$ suy ra $$m = 2$$.
- **TH3:** $$n$$ không phải là số nguyên tố và $$n > 4$$.

  Gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$, theo chứng minh trên ta được $$n - \varphi(n) - 1 \geqslant p$$, suy ra:

  $$p \mid (n - \varphi(n) - 1)!$$

  $$2^n = n^m + 1 - (n - \varphi(n) - 1)! \equiv 1 \pmod p.$$

  Đặt $$\operatorname{ord}_p 2 = u$$, $$u \geqslant 2$$, $$u \mid (p - 1)$$, mà $$2^n \equiv 1 \pmod p$$ nên $$u \mid n$$, điều này vô lý vì $$p$$ là ước nguyên tố nhỏ nhất của $$n$$.

Vậy phương trình có $$2$$ nghiệm $$(n, m) = (2; 2), (4; 2)$$.

---

**Bài toán 16 (IMO SL 2012).** Cho $$x, y$$ là các số nguyên dương. Chứng minh rằng nếu $$x^{2^n} - 1$$ chia hết cho $$2^n y + 1$$ với mọi số nguyên dương $$n$$ thì $$x = 1$$.

*Phân tích và lời giải.* Nếu $$x \neq 1$$ và $$p$$ là một ước nguyên tố của $$2^n y + 1$$ thì $$p \mid x^{2^n} - 1$$. Suy ra $$\operatorname{ord}_p x \mid \operatorname{UCLN}(2^n, p - 1)$$.

Mà $$\operatorname{UCLN}(2^n, p - 1)$$ xác định trong trường hợp đặc biệt $$p = 4h + 3$$ và $$\operatorname{UCLN}(2^n, p - 1) = 2$$.

Lúc này:

$$x^2 - 1 \equiv 0 \pmod p.$$

Như vậy, ta sẽ đi khảo sát các ước nguyên tố dạng $$4h + 3$$ của $$2^n y + 1$$. Khi $$n$$ thay đổi, liệu có vô số số $$p$$ dạng $$4h + 3$$ không?

Ta chứng minh với $$m$$ là số lẻ, có vô số số ước nguyên tố dạng $$4h + 3$$ của $$2^n m + 1$$ với $$n$$ nào đó.

Vì $$2m + 1 = 2(2s + 1) + 1 = 4s + 3$$ do đó $$2m + 1$$ có ước nguyên tố dạng $$4h + 3$$.

Giả sử chỉ có hữu hạn số nguyên tố $$p_1, p_2, \dots, p_k$$ dạng $$4h + 3$$ mà $$p_i \mid 2^n m + 1$$, trong đó $$p_1, p_2, \dots, p_s$$ là tất cả các ước nguyên tố dạng $$4h + 3$$ của $$2m + 1$$.

Đặt:

$$2m + 1 = p_1^{r_1} p_2^{r_2} \cdots p_s^{r_s} \cdot q_1^{\alpha_1} \cdots q_t^{\alpha_t}.$$

Từ các số $$2^n m + 1$$, ta có thể tạo dạng lũy thừa quen thuộc $$2^s - 1$$ bằng phép hiệu để đặt nhân tử chung:

$$2^n \cdot m + 1 - (2m + 1) = 2m(2^{n-1} - 1);$$

để chia hết số $$w$$, ta chỉ cần chọn $$n - 1 = \varphi(w)$$, vậy $$w$$ là số nào?

Ta có:

$$w \mid 2^n \cdot m + 1 - (2m + 1) \iff 2^n \cdot m + 1 \equiv 2m + 1 \pmod w,$$

như vậy trong $$w$$ nếu có nhân tử $$p_{s+1}, \dots, p_k$$ thì $$p_{s+1}, \dots, p_k$$ không là ước của $$2^n m + 1$$, do đó $$2^n m + 1$$ chỉ có các ước nguyên tố dạng $$4h + 1$$ và $$p_i, q_j$$ ($$1 \leqslant i \leqslant s$$). Vậy ta chọn:

$$w = (2m + 1) \cdot p_1 p_2 \cdots p_s \cdot p_{s+1} \cdots p_k \cdot q_1 q_2 \cdots q_t > 2m + 1.$$

Xét $$w = (2m + 1) \cdot p_{s+1} \cdots p_k$$ và $$n = \varphi(w) + 1$$. Suy ra:

$$2^n \cdot m + 1 \equiv 2m + 1 \pmod{(2m + 1) \cdot p_1 p_2 \cdots p_s \cdot p_{s+1} \cdots p_k \cdot q_1 q_2 \cdots q_t}. \qquad (*)$$

Suy ra $$p_{s+1}, \dots, p_k$$ không là ước của $$2^n m + 1$$, do đó $$2^n m + 1$$ chỉ có các nhân tử nguyên tố dạng $$4h + 1$$ và $$p_i, q_j$$ ($$1 \leqslant i \leqslant s$$).

Cũng từ $$(*)$$ suy ra $$2^n \cdot m + 1 = (2m + 1) M$$, trong đó $$M$$ chỉ gồm các nhân tử nguyên tố dạng $$4h + 1$$. Suy ra:

$$2^n m + 1 \equiv 2m + 1 \equiv 3 \pmod 4 \quad \text{(vô lý vì } n \geqslant 2 \text{ nên } 2^n m + 1 \equiv 1 \pmod 4\text{)}.$$

Vậy có vô số số nguyên tố $$p$$ dạng $$4h + 3$$ mà $$p$$ là ước của $$2^n m + 1$$ với $$n$$ nào đó.

Nếu $$y$$ chẵn ta cũng có được điều này bằng cách đặt $$y = 2^u \cdot m$$.

Vậy có vô số số nguyên tố $$p$$ để $$p \mid x^2 - 1$$, do đó $$x = 1$$.

---

**Bài toán 17.** Tìm tất cả các số nguyên dương $$n$$ sao cho với mọi số nguyên dương $$k$$ đều tồn tại một số nguyên dương $$a$$ sao cho $$a^3 + a - k$$ chia hết cho $$n$$.

*Phân tích và giải.* Với $$n = 1$$ hiển nhiên thỏa yêu cầu đề bài.

Nếu $$n > 1$$, gọi $$p$$ là một ước nguyên tố của $$n$$. Khi đó, cho $$k$$ chạy từ $$0$$ đến $$p - 1$$ ta được:

$$\{a^3 + a \mid 0 \leqslant a \leqslant p - 1\}$$

là hệ thặng dư đầy đủ modulo $$p$$ $$(*)$$.

Do $$a^3 + a$$ là số chẵn nên $$p > 2$$.

Nếu $$p = 3$$, thì $$a^3 + a \equiv a + a \equiv 2a \pmod 3$$ nên $$\{a^3 + a \mid 0 \leqslant a \leqslant 2\}$$ là hệ thặng dư đầy đủ modulo $$3$$.

Xét $$p > 3$$. Do $$(*)$$ nên phương trình:

$$a^3 + a \equiv 0^3 + 0 \pmod p$$

không có nghiệm $$a \not\equiv 0 \pmod p$$; hay phương trình $$x^2 \equiv -1 \pmod p$$ vô nghiệm. Vậy tập:

$$\left\{x^2 \;\middle|\; 1 \leqslant x \leqslant \frac{p - 1}{2}\right\}$$

không chứa $$-1$$ (và $$-1$$ là không thặng dư bậc hai modulo $$p$$).

Do $$(*)$$ nên phương trình:

$$a^3 + a \equiv (ka)^3 + ka \pmod p$$

vô nghiệm với mọi $$1 \leqslant a, k \leqslant p - 1$$ (với $$k \neq 1$$) hay phương trình:

$$a^2 (k^2 + k + 1) + 1 \equiv 0 \pmod p.$$

Vậy phương trình:

$$k^2 + k + 1 \equiv -c^2 \pmod p$$

vô nghiệm $$(k, c)$$ (do $$-1$$ không là thặng dư bậc hai modulo $$p$$, nên nếu $$k^2 + k + 1$$ là không thặng dư thì $$-(k^2 + k + 1)$$ là thặng dư bậc hai). Suy ra $$k^2 + k + 1$$ là thặng dư bậc hai với mọi $$k$$.

Xét tập:

$$A = \left\{f(x) \bmod p \;\middle|\; 0 \leqslant x \leqslant \frac{p - 1}{2}\right\} \qquad (1)$$

với $$f(x) = x^2 + x + 1$$.

Vì $$f(x) - f(y) = (x - y)(x + y + 1)$$, và $$x + y + 1 < p$$ với $$0 \leqslant x, y \leqslant \frac{p - 1}{2}, x \neq y$$ nên:

$$f(x) \bmod p \neq f(y) \bmod p.$$

Vậy $$\lvert A \rvert = \frac{p + 1}{2}$$, suy ra $$A$$ là tập tất cả thặng dư bậc hai modulo $$p$$ và $$0$$.

Với mỗi $$b = z^2 \in A$$, do $$p$$ lẻ nên tồn tại $$w$$ sao cho $$z \equiv 2w + 1 \pmod p$$. Vậy $$(2w+1)^2 \in A$$.

Ta có $$b + 3 = 4(w^2 + w + 1) = 2^2(w^2 + w + 1)$$ là thặng dư bình phương nên $$b + 3 \in A$$.

Vậy $$A$$ có tính chất:

$$\forall b, b \in A \Rightarrow b + 3 \in A.$$

Do $$0, 1 \in A$$ nên $$A = \mathbb{Z}_p$$, tức $$\lvert A \rvert = p > \frac{p + 1}{2}$$, vô lí.

Vậy $$p = 3$$, do đó $$n = 3^r$$.

Với $$n = 3^r$$, ta chứng minh $$\{a^3 + a \mid 0 \leqslant a \leqslant 3^r - 1\}$$ là hệ thặng dư đầy đủ modulo $$3^r$$.

Với $$0 \leqslant a, b \leqslant 3^r - 1, a \neq b$$ ta có:

$$(a^3 + a) - (b^3 + b) = (a - b)(a^2 + b^2 + ab + 1).$$

$$4(a^2 + ab + b^2 + 1) = (2a + b)^2 + 3b^2 + 4 \equiv (2a + b)^2 + 1 \not\equiv 0 \pmod 3.$$

Vậy:

$$(a^3 + a) - (b^3 + b) = (a - b)(a^2 + b^2 + ab + 1) \not\equiv 0 \pmod{3^r}.$$

Suy ra $$\{a^3 + a \mid 0 \leqslant a \leqslant 3^r - 1\}$$ là hệ thặng dư đầy đủ modulo $$3^r$$.

Vậy giá trị cần tìm $$n$$ là $$n = 3^r$$ ($$r \geqslant 0$$).

Cuối cùng chúng tôi đưa ra một số bài tập để bạn đọc luyện tập.

---

## Bài tập luyện tập

**Bài tập 1 (Bosnia TST 2015).** Chứng minh rằng có vô số số nguyên dương $$n$$, $$n$$ không là số nguyên tố sao cho:

$$n \mid 3^{n-1} - 2^{n-1}.$$

**Bài tập 2 (Bosnia TST 2014).** Tìm tất cả các số nguyên không âm $$x, y$$ sao cho $$7^x - 2 \cdot 5^y = -1$$.

**Bài tập 3 (Pháp TST 2012).** Cho $$p$$ là số nguyên tố. Tìm tất cả các số nguyên dương $$a, b, c$$ thỏa:

$$a^p + b^p = p^c.$$

**Bài tập 4 (Đức TST 2010).** Tìm tất cả các số nguyên dương $$m, n$$ thỏa:

$$3^m - 7^n = 2.$$

**Bài tập 5 (Iran TST 2012).** Tìm tất cả các số nguyên dương $$a, b, c$$ sao cho $$a^2 + b^2 + c^2$$ chia hết cho $$2013(ab + bc + ca)$$.

**Bài tập 6 (Romanian Master in Mathematics 2012).** Chứng minh rằng tồn tại vô số số nguyên dương $$n$$ sao cho $$2^{2^n + 1} + 1$$ chia hết cho $$n$$, nhưng $$2^n + 1$$ không chia hết cho $$n$$.

---

## Tài liệu

1. *Olympiad Number Theory*, Justin Stevens.
2. http://www.artofproblemsolving.com
