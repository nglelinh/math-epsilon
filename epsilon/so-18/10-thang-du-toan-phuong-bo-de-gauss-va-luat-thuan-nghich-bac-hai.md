---
layout: epsilon_article
issue_slug: "so-18"
slug: "10-thang-du-toan-phuong-bo-de-gauss-va-luat-thuan-nghich-bac-hai"
section: "Toán học & Olympic"
title: "Thặng dư toàn phương, bổ đề Gauss và luật thuận nghịch bậc hai"
author: "Nguyễn Thái Vũ"
pages: "72–85"
year: 2020
lang: vi
permalink: /epsilon/so-18/thang-du-toan-phuong-bo-de-gauss-va-luat-thuan-nghich-bac-hai/
---

*Nguyễn Thái Vũ (Hà Nội)*

## Giới thiệu

Năm 1801 đánh dấu một mốc quan trọng trong lịch sử phát triển của toán học khi Gauss trình làng cuốn *Disquisitiones Arithmeticae*, đánh dấu sự ra đời của số học hiện đại. Phần lớn trong *Disquisitiones Arithmeticae* tập trung vào thặng dư toàn phương và các vấn đề xoay quanh nó. Các nghiên cứu này đã dẫn đến những ý tưởng chủ chốt xuất hiện khắp mọi nơi trong số học ngày nay.

**Định nghĩa 1.** Với số nguyên $$m > 1$$ và số nguyên $$a$$ nguyên tố cùng nhau với $$m$$ được gọi là một *thặng dư toàn phương modulo $$m$$* nếu phương trình đồng dư $$x^2 \equiv a \pmod m$$ có nghiệm.

**Nhận xét:**
- Nếu $$a$$ là một thặng dư toàn phương modulo $$m$$, $$b \equiv a \pmod m$$ thì hiển nhiên $$b$$ cũng là một thặng dư toàn phương modulo $$m$$.
- Với $$(a, m) = 1$$, hiển nhiên nghiệm của phương trình $$x^2 \equiv a \pmod m$$ cũng nguyên tố cùng nhau với $$m$$, do đó bằng việc bình phương các thặng dư trong hệ thặng dư thu gọn modulo $$m$$ ta sẽ tìm được tất cả các thặng dư toàn phương modulo $$m$$. Khi xét modulo $$p$$ nguyên tố lẻ, ta có thể kiểm tra bình phương của các phần tử trong tập $$\{1, 2, 3, \dots, p - 1\}$$ hoặc đơn giản hơn là $$\left\{\pm 1, \pm 2, \pm 3, \dots, \pm \frac{p-1}{2}\right\}$$ (cũng là một hệ thặng dư thu gọn modulo $$p$$). Tập hợp các bình phương của hệ này gồm có $$\frac{p-1}{2}$$ phần tử đôi một không đồng dư modulo $$p$$. Từ đó ta có ngay định lý sau.

**Định lý 1.** Với mỗi số nguyên tố lẻ $$p$$, số thặng dư toàn phương và số bất thặng dư toàn phương modulo $$p$$ cùng là $$\frac{p-1}{2}$$.

**Định nghĩa 2 (Kí hiệu Legendre).** Với mỗi số nguyên tố lẻ $$p$$, số nguyên $$a$$ thỏa mãn $$(a, p) = 1$$, kí hiệu Legendre $$\left(\frac{a}{p}\right)$$ có giá trị bằng $$1$$ nếu $$a$$ là một thặng dư toàn phương modulo $$p$$, có giá trị bằng $$-1$$ nếu $$a$$ là một bất thặng dư toàn phương modulo $$p$$.

Việc sử dụng kí hiệu Legendre giúp ta đưa những mối quan hệ định tính về trở thành định lượng, thuận tiện hơn cho các đánh giá, tính toán và dẫn đến nhiều tính chất đẹp. Trước tiên, ta xem lại tiêu chuẩn Euler quen thuộc:

> Cho $$p$$ là một số nguyên tố lẻ và số nguyên $$a$$ thỏa mãn $$(a, p) = 1$$. Khi đó $$a^{\frac{p-1}{2}} \equiv 1 \pmod p$$ nếu như phương trình $$x^2 \equiv a \pmod p$$ có nghiệm, và $$a^{\frac{p-1}{2}} \equiv -1 \pmod p$$ nếu như phương trình $$x^2 \equiv a \pmod p$$ vô nghiệm.

Sử dụng kí hiệu Legendre, ta có một phát biểu tương đương:

**Định lý 2 (Tiêu chuẩn Euler).** Với $$p$$ là một số nguyên tố lẻ và số nguyên $$a$$ thỏa mãn $$(a, p) = 1$$, khi đó

$$\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p.$$

**Tính chất 1.** Ta có một số tính chất sau:

1. $$a \equiv b \pmod p$$ thì $$\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$$.
2. $$\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$$.
3. $$\left(\frac{a^2}{p}\right) = 1$$.
4. $$\left(\frac{a^2 b}{p}\right) = \left(\frac{b}{p}\right)$$.

Các tính chất (i) và (iii) hiển nhiên đúng theo định nghĩa.

*Chứng minh (ii):* Ta có

$$\left(\frac{ab}{p}\right) \equiv (ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} \cdot b^{\frac{p-1}{2}} \equiv \left(\frac{a}{p}\right)\left(\frac{b}{p}\right) \pmod p.$$

Vì $$\left(\frac{ab}{p}\right)$$ và $$\left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$$ đều chỉ nhận giá trị là $$1$$ hoặc $$-1$$, mà $$p \ne 2$$ nên không thể xảy ra trường hợp $$1 \equiv -1 \pmod p$$, do đó

$$\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right).$$

*Chứng minh (iv):* Ta có

$$\left(\frac{a^2 b}{p}\right) = \left(\frac{a^2}{p}\right)\left(\frac{b}{p}\right) = \left(\frac{b}{p}\right).$$

Việc xây dựng tiêu chuẩn để kiểm tra một số có phải thặng dư toàn phương modulo $$p$$ hay không có ý nghĩa quan trọng, ta cùng xem xét một vài số dư thường gặp.

**Định lý 3.** Với $$p$$ là một số nguyên tố lẻ, khi đó $$\left(\frac{-1}{p}\right) = 1$$ khi và chỉ khi $$p \equiv 1 \pmod 4$$.

*Chứng minh.* Theo tiêu chuẩn Euler thì

$$\left(\frac{-1}{p}\right) \equiv (-1)^{\frac{p-1}{2}} \pmod p,$$

suy ra

$$(-1)^{\frac{p-1}{2}} = 1,$$

mà $$p$$ lẻ nên $$\frac{p-1}{2}$$ chẵn hay $$p \equiv 1 \pmod 4$$. $$\square$$

**Định lý 4.** Với $$p$$ là một số nguyên tố lẻ. Khi đó $$2$$ là một thặng dư toàn phương modulo $$p$$ nếu thỏa mãn $$p \equiv \pm 1 \pmod 8$$ và là một bất thặng dư toàn phương modulo $$p$$ nếu $$p \equiv \pm 3 \pmod 8$$.

*Chứng minh.* Với $$p \equiv 1 \pmod 8$$, $$p \equiv 5 \pmod 8$$, khi đó $$4 \mid (p - 1)$$. Xét khai triển sau

$$\begin{aligned}
2^{\frac{p-1}{2}} \cdot \left(\frac{p-1}{2}\right)! &= 2 \cdot 4 \cdot 6 \cdots (p-1) \\
&\equiv 2 \cdot 4 \cdot 6 \cdots \left(\frac{p-1}{2}\right) \cdot \left(-\frac{p-1}{2}\right) \cdots (-5)(-3)(-1) \\
&\equiv (-1)^{\frac{p-1}{4}} \cdot \left(\frac{p-1}{2}\right)! \pmod p.
\end{aligned}$$

Vì $$\left(\left(\frac{p-1}{2}\right)!, p\right) = 1$$ nên chia cả hai vế cho $$\left(\frac{p-1}{2}\right)!$$, ta được

$$2^{\frac{p-1}{2}} \equiv (-1)^{\frac{p-1}{4}} \pmod p.$$

Áp dụng tiêu chuẩn Euler suy ra

$$\left(\frac{2}{p}\right) \equiv (-1)^{\frac{p-1}{4}} \pmod p,$$

mà $$p$$ lẻ nên $$\left(\frac{2}{p}\right) = (-1)^{\frac{p-1}{4}}$$. Do đó nếu $$2$$ là một thặng dư toàn phương modulo $$p$$ thì $$\frac{p-1}{4}$$ chẵn, dẫn đến $$p \equiv 1 \pmod 8$$; nếu $$2$$ là một bất thặng dư toàn phương modulo $$p$$ thì $$\frac{p-1}{4}$$ lẻ, dẫn đến $$p \equiv 5 \pmod 8$$.

Với $$p \equiv 3 \pmod 8$$, $$p \equiv 7 \pmod 8$$, khi đó $$4 \mid (p + 1)$$, tương tự ta xét khai triển sau

$$\begin{aligned}
2^{\frac{p-1}{2}} \cdot \left(\frac{p-1}{2}\right)! &= 2 \cdot 4 \cdot 6 \cdots (p-1) \\
&\equiv 2 \cdot 4 \cdot 6 \cdots \left(\frac{p-3}{2}\right) \cdot \left(-\frac{p-1}{2}\right) \cdots (-5)(-3)(-1) \\
&\equiv (-1)^{\frac{p+1}{4}} \cdot \left(\frac{p-1}{2}\right)! \pmod p.
\end{aligned}$$

Vì $$\left(\left(\frac{p-1}{2}\right)!, p\right) = 1$$ nên chia cả hai vế cho $$\left(\frac{p-1}{2}\right)!$$ ta được $$2^{\frac{p-1}{2}} \equiv (-1)^{\frac{p+1}{4}} \pmod p$$. Áp dụng tiêu chuẩn Euler suy ra

$$\left(\frac{2}{p}\right) \equiv (-1)^{\frac{p+1}{4}} \pmod p,$$

mà $$p$$ lẻ nên $$\left(\frac{2}{p}\right) = (-1)^{\frac{p+1}{4}}$$. Do đó nếu $$2$$ là một thặng dư toàn phương modulo $$p$$ thì $$\frac{p+1}{4}$$ chẵn, dẫn đến $$p \equiv 7 \pmod 8$$; nếu $$2$$ là một bất thặng dư toàn phương modulo $$p$$ thì $$\frac{p+1}{4}$$ lẻ, dẫn đến $$p \equiv 3 \pmod 8$$. $$\square$$

**Tính chất 2.** Với $$p$$ là một số nguyên tố lẻ, khi đó

1. $$-2$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv 1, 3 \pmod 8$$.
2. $$3$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv \pm 1 \pmod{12}$$.
3. $$-3$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv 1 \pmod 6$$.
4. $$5$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv \pm 1 \pmod 5$$.

Sau khi xem xong chứng minh "định lý 4" đa phần sẽ cảm thấy đây là một chứng minh đẹp nhưng đầy kĩ thuật, không thật tự nhiên (tại sao lại là modulo 8?). Vậy thì việc chứng minh "tính chất 2" và tìm thêm các tiêu chuẩn khi cần cũng sẽ khó khăn tương tự? Bổ đề Gauss sẽ được giới thiệu, với mục đích đánh giá giá trị của $$\left(\frac{a}{p}\right)$$ với $$p$$ cho trước, hoặc để tìm những số nguyên tố lẻ $$p$$ mà nhận $$a$$ cho trước làm thặng dư toàn phương. Phần tiếp theo của bài viết sẽ làm người đọc thấy những chứng minh trên sáng sủa hơn rất nhiều.

**Định lý 5 (Bổ đề Gauss).** Với $$p$$ là một số nguyên tố lẻ và số nguyên $$a$$ thỏa $$(a, p) = 1$$. Xét tập các thặng dư dương nhỏ nhất modulo $$p$$ của $$a, 2a, 3a, \dots, \frac{(p-1)a}{2}$$. Gọi $$N$$ là số thặng dư lớn hơn $$\frac{p}{2}$$, khi đó

$$\left(\frac{a}{p}\right) = (-1)^N.$$

*Chứng minh.* Nhận thấy $$a, 2a, 3a, \dots, \frac{(p-1)a}{2}$$ đều nguyên tố cùng nhau với $$p$$, và đôi một không đồng dư modulo $$p$$. Đặt $$u_1, u_2, u_3, \dots, u_N$$ là các số dư lớn hơn $$\frac{p}{2}$$ và $$v_1, v_2, v_3, \dots, v_M$$ là các số dư nhỏ hơn $$\frac{p}{2}$$. Khi đó $$M + N = \frac{p-1}{2}$$.

Xét dãy số $$p - u_1, p - u_2, p - u_3, \dots, p - u_N$$ là các số dương nhỏ hơn $$\frac{p}{2}$$, nguyên tố cùng nhau với $$p$$ và đôi một không đồng dư modulo $$p$$. Hơn nữa $$p - u_i \ne v_j$$, $$\forall i, j$$ (nếu $$u_i \equiv ar$$, $$v_j \equiv as \pmod p$$ thì có $$u_i + v_j \equiv a(r + s) \pmod p$$, hiển nhiên nguyên tố cùng nhau với $$p$$ vì $$r + s < p$$).

Do đó $$p - u_1, p - u_2, p - u_3, \dots, p - u_N$$, và $$v_1, v_2, v_3, \dots, v_M$$ chính là tập hợp $$\left\{1, 2, 3, 4, \dots, \frac{p-1}{2}\right\}$$. Ta có

$$\begin{aligned}
\left(\frac{p-1}{2}\right)! &= (p - u_1)(p - u_2)(p - u_3)\cdots(p - u_N) \cdot v_1 v_2 v_3 \cdots v_M \\
&\equiv (-u_1)(-u_2)(-u_3)\cdots(-u_N) \cdot v_1 v_2 v_3 \cdots v_M \pmod p \\
&\equiv (-1)^N a \cdot 2a \cdot 3a \cdots \left(\frac{p-1}{2} \cdot a\right) \equiv (-1)^N a^{\frac{p-1}{2}} \cdot \left(\frac{p-1}{2}\right)! \pmod p.
\end{aligned}$$

Mà $$\left(\left(\frac{p-1}{2}\right)!, p\right) = 1$$ nên $$(-1)^N \cdot a^{\frac{p-1}{2}} \equiv 1 \pmod p$$, áp dụng tiêu chuẩn Euler, ta được

$$(-1)^N \cdot \left(\frac{a}{p}\right) \equiv 1 \pmod p,$$

mà $$\left(\frac{a}{p}\right)$$ chỉ nhận giá trị là $$1$$ hoặc $$-1$$ nên $$\left(\frac{a}{p}\right) \equiv (-1)^N \pmod p$$, tức $$\left(\frac{a}{p}\right) = (-1)^N$$. $$\square$$

Ta nhận thấy ở phát biểu của bổ đề Gauss giá trị của số $$N$$ không quan trọng, điều mà ta thực sự quan tâm là tính chẵn lẻ (parity) của $$N$$. Ví dụ sau sẽ làm rõ hơn ý nghĩa của bổ đề Gauss.

**Ý nghĩa của bổ đề Gauss.** Ta có thể sử dụng bổ đề Gauss để tìm các số nguyên tố nhận $$5$$ là một thặng dư toàn phương. Ta xét dãy các số $$5, 10, 15, \dots, \frac{5(p-1)}{2}$$ đều nhỏ hơn $$\frac{5p}{2}$$. Trong dãy này, dễ thấy các số có số dư lớn hơn $$\frac{p}{2}$$ khi chia $$p$$ chính là các số $$5j$$ nằm trong các khoảng $$\left(\frac{p}{2}, p\right)$$, $$\left(\frac{3p}{2}, 2p\right)$$. Do đó, ta cần đánh giá số cách chọn $$j$$ sao cho $$\frac{p}{2} < 5j < p$$, $$\frac{3p}{2} < 5j < 2p$$.

Đặt $$p = 20k + r$$ với $$r \in \{1, 3, 5, 7, 11, 13, 17, 19\}$$, bất đẳng thức trở thành

$$10k + \frac{r}{2} < 5j < 20k + r, \qquad 30k + \frac{3r}{2} < 5j < 40k + 2r.$$

*(Sau khi đọc hết phần dưới này, người đọc hãy tự giải thích xem tại sao lại chọn con số 20?)*

Tương đương với

$$2k + \frac{r}{10} < j < 4k + \frac{r}{5}, \qquad 6k + \frac{3r}{10} < j < 8k + \frac{2r}{5}.$$

Đến đây, lưu ý là ta chỉ quan tâm đến tính chẵn lẻ của số cách chọn $$j$$. Ta có nhận xét sau: Kí hiệu số số nguyên trong khoảng $$(a, b)$$ là $$n(a, b)$$, khi đó $$n(a + t, b + t) = n(a, b)$$ và $$n(a, b + t) = n(a, b) + t$$ (với $$t \in \mathbb{Z}$$).

Do đó, với $$t$$ chẵn thì tính chẵn lẻ của $$n(a, b + t)$$ và $$n(a, b)$$ là như nhau, nên để xét tính chẵn lẻ của số cách chọn $$j$$ thỏa mãn $$2k + \frac{r}{10} < j < 4k + \frac{r}{5}$$, thực chất ta chỉ cần xét với $$\frac{r}{10} < j < \frac{r}{5}$$. Tương tự với $$6k + \frac{3r}{10} < j < 8k + \frac{2r}{5}$$ ta đưa về xét $$\frac{3r}{10} < j < \frac{2r}{5}$$.

- Với $$r = 1$$, có $$0$$ cách chọn $$\frac{r}{10} < j < \frac{r}{5}$$, $$0$$ cách chọn $$\frac{3r}{10} < j < \frac{2r}{5}$$ nên tổng số cách chọn $$j$$ là $$0$$, dẫn đến $$N = 0$$, nên theo bổ đề Gauss thì $$5$$ là thặng dư toàn phương của $$p$$.
- Với $$r = 3$$, có $$0$$ cách chọn $$\frac{r}{10} < j < \frac{r}{5}$$, $$1$$ cách chọn $$\frac{3r}{10} < j < \frac{2r}{5}$$ nên tổng số cách chọn $$j$$ là $$1$$, dẫn đến $$N = 1$$, nên theo bổ đề Gauss thì $$5$$ không là thặng dư toàn phương của $$p$$.

Dễ dàng kiểm tra qua tất cả các giá trị của $$r$$, ta rút ra kết luận $$5$$ là thặng dư toàn phương của $$p$$ khi $$r = 1, 9, 11, 19$$ hay khi $$p \equiv \pm 1, \pm 9 \pmod{20}$$.

Điều này tương đương với kết luận của "tính chất 2 (iv)" trong bài trước, $$5$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv \pm 1 \pmod 5$$.

Qua ví dụ này, ta thấy giá trị của $$\left(\frac{5}{p}\right)$$ chỉ phụ thuộc vào số dư khi chia $$p$$ cho $$20 = 4 \cdot 5$$; tương tự giá trị của $$\left(\frac{7}{p}\right)$$ chỉ phụ thuộc vào số dư khi chia $$p$$ cho $$28 = 4 \cdot 7$$ hay giá trị của $$\left(\frac{2}{p}\right)$$ phụ thuộc vào số dư khi chia $$p$$ cho $$8 = 4 \cdot 2$$ mà ta đã xử lý ở "định lý 4", từ đó dẫn đến một cách tiếp cận tự nhiên hơn rất nhiều cho định lý này.

**Định lý 6.** Với $$p$$ là số nguyên tố lẻ, khi đó $$\left(\frac{2}{p}\right) = 1$$ khi và chỉ khi $$p \equiv \pm 1 \pmod 8$$.

*Chứng minh.* Xét dãy $$2, 4, 6, \dots, p - 1$$ là các số nhỏ hơn $$p$$ và nguyên tố cùng nhau với $$p$$. Dễ thấy các số có số dư khi chia $$p$$ lớn hơn $$\frac{p}{2}$$ là các số có dạng $$2j$$ mà $$\frac{p}{2} < 2j < p$$. Đặt $$p = 8k + r$$ được $$4k + \frac{r}{2} < 2j < 8k + r \Leftrightarrow 2k + \frac{r}{4} < j < 4k + \frac{r}{2}$$. Ta đưa về xét tính chẵn lẻ của số cách chọn $$j$$ thỏa mãn $$\frac{r}{4} < j < \frac{r}{2}$$. Thử với $$r = 1, 3, 5, 7$$ dễ dàng nhận được kết quả $$r = 1, 7$$ thì $$N$$ chẵn và khi đó $$\left(\frac{2}{p}\right) = 1$$. $$\square$$

Hãy chứng minh các định lý sau:

Với $$p$$ là một số nguyên tố lẻ, khi đó:
- (v) $$-2$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv 1, 3 \pmod 8$$.
- (vi) $$3$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv \pm 1 \pmod{12}$$.
- (vii) $$-3$$ là một thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv 1 \pmod 6$$.

Sau khi đọc kĩ mục phần ý nghĩa của bổ đề Gauss có lẽ người đọc cũng đã có câu trả lời cho câu hỏi: *"Tại sao lại viết $$p$$ dưới dạng $$20k + r$$, hay tổng quát hơn là tại sao lại xét với modulo $$4a$$?"* Ý nghĩa chính là nằm ở việc đảm bảo gia số $$t$$ trong công thức $$n(a, b + t) = n(a, b) + t$$ là chẵn để có được $$n(a, b)$$ và $$n(a, b + t)$$ cùng tính chẵn lẻ. Cụ thể hơn:

$$\frac{p}{2} < 5j < p \Leftrightarrow \frac{\left(\frac{20k+r}{2}\right)}{5} < j < \frac{20k + r}{5} \Leftrightarrow 2k + \frac{r}{10} < j < 4k + \frac{r}{5},$$

có gia số $$t = 2k$$ là chẵn nên $$n\left(2k + \frac{r}{10}; 4k + \frac{r}{5}\right)$$ và $$n\left(\frac{r}{10}; \frac{r}{5}\right)$$ cùng tính chẵn lẻ, nên bài toán được quy về xác định số cách chọn $$j$$ thỏa mãn $$\frac{r}{10} < j < \frac{r}{5}$$. Từ đó ta cũng nhận thấy, thay vì xét modulo $$4a$$ thì có thể dùng $$8a, 16a, \dots$$ cũng được. Con số $$4$$ là cách chọn "vừa đủ tốt".

Qua ví dụ này, ta rút ra được nhận xét: *"Giá trị của $$\left(\frac{a}{p}\right)$$ hoàn toàn phụ thuộc vào số dư khi chia $$p$$ cho $$4a$$"*. Và do đó, nếu $$q \equiv p \pmod{4a}$$ thì $$\left(\frac{a}{p}\right) = \left(\frac{a}{q}\right)$$. Ta có định lý sau:

**Định lý 7.** Với $$p, q$$ là các số nguyên tố lẻ, $$a$$ là số nguyên dương thỏa $$(a, p) = (a, q) = 1$$, khi đó nếu $$p \equiv q \pmod{4a}$$ hoặc $$p \equiv -q \pmod{4a}$$ thì $$\left(\frac{a}{p}\right) = \left(\frac{a}{q}\right)$$.

Ý tưởng của phép chứng minh định lý đã được trình bày trong phần ý nghĩa của bổ đề Gauss, xin nhường lại cho người đọc. Đến đây thì ta đã đủ công cụ để chứng minh luật thuận nghịch bậc hai, một trong những kết quả quan trọng nhất của số học.

**Định lý 8 (Luật thuận nghịch bậc hai Gauss).** Với $$p, q$$ là hai số nguyên tố lẻ phân biệt, khi đó:

- $$\left(\frac{p}{q}\right) = \left(\frac{q}{p}\right)$$ nếu một trong hai số có dạng $$4k + 1$$.
- $$\left(\frac{p}{q}\right) = -\left(\frac{q}{p}\right)$$ nếu cả hai số có dạng $$4k + 3$$.

*Chứng minh.* Ta xét hai trường hợp: $$p \equiv q \pmod 4$$ và $$p \equiv -q \pmod 4$$.

Với $$p \equiv q \pmod 4$$, tồn tại số nguyên $$m$$ để $$p = q + 4m$$. Khi đó

$$\left(\frac{p}{q}\right) = \left(\frac{q + 4m}{q}\right),$$

mà $$q + 4m \equiv 4m \pmod q$$ nên theo "tính chất 1" thì

$$\left(\frac{p}{q}\right) = \left(\frac{q + 4m}{q}\right) = \left(\frac{4m}{q}\right) = \left(\frac{m}{q}\right).$$

Tương tự

$$\left(\frac{q}{p}\right) = \left(\frac{p - 4m}{p}\right) = \left(\frac{-4m}{p}\right) = \left(\frac{-m}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{m}{p}\right).$$

Nhân theo từng vế ta được

$$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{m}{p}\right)\left(\frac{m}{q}\right),$$

theo "định lý 7" thì $$\left(\frac{m}{p}\right) = \left(\frac{m}{q}\right)$$, do đó $$\left(\frac{m}{p}\right)\left(\frac{m}{q}\right) = 1$$ hay $$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = \left(\frac{-1}{p}\right)$$.

Từ đó suy ra nếu $$p \equiv 1 \pmod 4$$ ($$q \equiv 1 \pmod 4$$) thì $$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = 1$$ (theo "định lý 3") hay $$\left(\frac{p}{q}\right) = \left(\frac{q}{p}\right)$$, nếu $$p \equiv 3 \pmod 4$$ thì $$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = -1$$ hay $$\left(\frac{p}{q}\right) = -\left(\frac{q}{p}\right)$$.

Với $$p \equiv -q \pmod 4$$ thì $$p = -q + 4m$$. Khi đó

$$\left(\frac{p}{q}\right) = \left(\frac{-q + 4m}{q}\right) = \left(\frac{4m}{q}\right) = \left(\frac{m}{q}\right),$$

và

$$\left(\frac{q}{p}\right) = \left(\frac{-p + 4m}{p}\right) = \left(\frac{4m}{p}\right) = \left(\frac{m}{p}\right).$$

Nhân theo từng vế ta được $$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = \left(\frac{m}{q}\right)\left(\frac{m}{p}\right) = 1$$ (theo "định lý 7"), do đó $$\left(\frac{p}{q}\right) = \left(\frac{q}{p}\right)$$.

Kết hợp hai trường hợp ta có chứng minh hoàn tất. $$\square$$

Để ý rằng, $$\frac{p-1}{2}$$ và $$\frac{q-1}{2}$$ cùng lẻ khi và chỉ khi $$p, q$$ đều có dạng $$4k + 3$$. Do đó ta có phát biểu ngắn gọn sau của luật thuận nghịch Gauss.

**Định lý 9 (Luật thuận nghịch bậc hai).** Với $$p, q$$ là các số nguyên tố lẻ phân biệt, khi đó

$$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.$$

Luật thuận nghịch bậc hai cho phép ta đưa việc tính $$\left(\frac{a}{p}\right)$$ về việc tính tích các kí hiệu Legendre với mẫu nhỏ hơn thông qua "tính chất 1 (ii)". Tuy nhiên quá trình này bao gồm việc phân tích $$a$$ thành tích các thừa số nguyên tố, không khả thi với số $$a$$ rất lớn.

Năm 1846, Carl Gustav Jacobi đã đưa ra khái niệm kí hiệu Jacobi, mở rộng kí hiệu Legendre lên với mẫu là những số $$m$$ không nguyên tố.

**Định nghĩa 3 (Kí hiệu Jacobi).** Với số $$m = \prod p_i^{k_i}$$ với $$p_i$$ là các số nguyên tố lẻ, $$(a, m) = 1$$, khi đó kí hiệu Jacobi $$\left(\frac{a}{m}\right)$$ được định nghĩa là

$$\left(\frac{a}{m}\right) = \prod \left(\frac{a}{p_i}\right)^{k_i},$$

với $$\left(\frac{a}{p_i}\right)$$ là các kí hiệu Legendre.

**Tính chất 3.** Do cách định nghĩa như trên nên $$\left(\frac{a}{m}\right) = 1$$ không có nghĩa là phương trình $$x^2 \equiv a \pmod m$$ có nghiệm, bù lại thì luật thuận nghịch bậc hai và các tính chất quan trọng của kí hiệu Legendre vẫn được giữ nguyên.

Với $$m, n$$ là các số nguyên dương lẻ, khi đó:
- (i) Nếu $$(a, m) = 1$$, $$a \equiv b \pmod m$$ thì $$\left(\frac{a}{m}\right) = \left(\frac{b}{m}\right)$$.
- (ii) Nếu $$(a, m) = (b, m) = 1$$ thì $$\left(\frac{ab}{m}\right) = \left(\frac{a}{m}\right)\left(\frac{b}{m}\right)$$.
- (iii) $$\left(\frac{-1}{m}\right) = 1$$ khi và chỉ khi $$m \equiv 1 \pmod 4$$.
- (iv) $$\left(\frac{2}{m}\right) = 1$$ khi và chỉ khi $$m \equiv \pm 1 \pmod 8$$.
- (v) Với $$(m, n) = 1$$ thì $$\left(\frac{m}{n}\right)\left(\frac{n}{m}\right) = (-1)^{\frac{m-1}{2}\cdot\frac{n-1}{2}}$$ (luật thuận nghịch bậc hai).

Bên cạnh đó, ta có thêm một tính chất từ định nghĩa như trên:
- (vi) Nếu $$(a, m) = (a, n) = 1$$ thì $$\left(\frac{a}{mn}\right) = \left(\frac{a}{m}\right)\left(\frac{a}{n}\right)$$.

Với $$a$$ là số nguyên lớn hơn $$1$$, ta có thể viết $$\left(\frac{a}{p}\right)$$ dưới dạng $$\left(\frac{2^k}{p}\right) \prod \left(\frac{q_i^{t_i}}{p}\right)$$, với $$q_i$$ là các số nguyên tố lẻ. Với trường hợp $$a$$ âm, ta viết $$\left(\frac{-a}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{a}{p}\right)$$, nên mọi kí hiệu Legendre đều có thể quy về việc tính $$\left(\frac{-1}{p}\right)$$, $$\left(\frac{2}{p}\right)$$ và $$\left(\frac{q}{p}\right)$$ với $$q$$ là số nguyên tố lẻ. Để minh họa cho điều này, chúng ta xem xét ví dụ sau, một bài toán nổi tiếng được L. Euler đưa ra dưới dạng giả thuyết ở thế kỉ XVIII.

**Bài toán 1 (Euler).** Chứng minh rằng phương trình sau không có nghiệm nguyên dương:

$$4xyz - x - y = t^2.$$

*Lời giải.* Phương trình tương đương

$$4zt^2 + 1 = (4xz - 1)(4yz - 1),$$

suy ra $$(4yz - 1) \mid (2zt)^2 + z$$ nên kí hiệu Jacobi $$\left(\frac{-z}{4yz - 1}\right) = 1$$.

Đặt $$z = 2^k r$$ với $$r$$ lẻ, ta có

$$\left(\frac{-z}{4yz - 1}\right) = \left(\frac{-1}{4yz - 1}\right)\left(\frac{2}{4yz - 1}\right)^k\left(\frac{r}{4yz - 1}\right).$$

Theo "tính chất 3" thì $$\left(\frac{-1}{4yz - 1}\right) = -1$$. Áp dụng luật thuận nghịch bậc hai:

$$\begin{aligned}
\left(\frac{r}{4yz - 1}\right) &= \left(\frac{4yz - 1}{r}\right)(-1)^{\frac{4yz - 2}{2}\cdot\frac{r - 1}{2}} = \left(\frac{4yz - 1}{r}\right)(-1)^{\frac{r - 1}{2}} \\
&= \left(\frac{4y \cdot 2^k r - 1}{r}\right)(-1)^{\frac{r - 1}{2}} = \left(\frac{-1}{r}\right) \cdot (-1)^{\frac{r - 1}{2}} = 1.
\end{aligned}$$

Do đó $$\left(\frac{-z}{4yz - 1}\right) = -\left(\frac{2}{4yz - 1}\right)^k$$.

- Nếu $$k$$ chẵn thì $$\left(\frac{-z}{4yz - 1}\right) = -1$$, mâu thuẫn.
- Nếu $$k$$ lẻ thì $$4yz - 1 = 4 \cdot 2^k ry - 1 \equiv -1 \pmod 8$$, suy ra $$\left(\frac{2}{4yz - 1}\right) = 1$$ nên

$$\left(\frac{-z}{4yz - 1}\right) = -\left(\frac{2}{4yz - 1}\right)^k = -1, \quad \text{(mâu thuẫn)}.$$

Vậy phương trình vô nghiệm. $$\square$$

## 1. Các ví dụ minh họa

**Ví dụ 1.** Cho $$p, q$$ là các số nguyên tố lẻ thỏa mãn $$p \equiv q \pmod{26}$$. Chứng minh rằng $$\left(\frac{13}{p}\right) = \left(\frac{13}{q}\right)$$.

*Lời giải.* Vì $$13 = 4k + 1$$, áp dụng luật thuận nghịch Gauss, ta được

$$\left(\frac{13}{p}\right) = \left(\frac{p}{13}\right), \quad \left(\frac{13}{q}\right) = \left(\frac{q}{13}\right).$$

Vì $$p \equiv q \pmod{26}$$ nên $$q = 26m + p$$, do đó $$\left(\frac{q}{13}\right) = \left(\frac{26m + p}{13}\right) = \left(\frac{p}{13}\right)$$. $$\square$$

**Ví dụ 2.** Với kí hiệu Jacobi $$\left(\frac{a}{m}\right) = -1$$ thì phương trình $$x^2 \equiv a \pmod m$$ vô nghiệm.

Bạn đọc tự giải dựa theo định nghĩa.

**Ví dụ 3.** Với hai số nguyên $$a, b$$ và số nguyên tố $$q$$ có dạng $$4k + 3$$ sao cho $$q \mid (a^2 + b^2)$$. Chứng minh rằng $$q \mid a$$ và $$q \mid b$$.

*Lời giải.* Nếu $$(a, q) = 1$$ thì $$(b, q) = 1$$. Khi đó

$$q \mid (a^2 + b^2) \Leftrightarrow a^2 \equiv -b^2 \pmod q.$$

Suy ra $$\left(\frac{-1}{q}\right) = 1$$ nên $$q = 4k + 1$$ (theo "định lý 3"), mâu thuẫn. $$\square$$

**Ví dụ 4.** Chứng minh rằng với mọi số nguyên tố $$p = 3k + 2$$ thì

$$p \mid (m^2 + mn + n^2) \Leftrightarrow \begin{cases} p \mid m \\ p \mid n \end{cases}$$

*Lời giải.* Nếu $$(p, m) = (p, n) = 1$$ thì từ $$p \mid (m^2 + mn + n^2)$$ suy ra $$p \mid 4(m^2 + mn + n^2)$$,

$$\Leftrightarrow p \mid ((2m + n)^2 + 3n^2) \Leftrightarrow -3n^2 \equiv (2m + n)^2 \pmod p,$$

nên $$\left(\frac{-3}{p}\right) = 1$$, theo "tính chất 2" thì $$p \equiv 1 \pmod 6$$, mâu thuẫn. $$\square$$

**Ví dụ 5.** Chứng minh rằng có vô số số nguyên tố có hàng đơn vị là $$9$$.

*Lời giải.* Xét $$N = 5(n!)^2 - 1$$. Ta sẽ chứng minh tồn tại một ước nguyên tố của $$N$$ lớn hơn $$n$$ và có dạng $$10k - 1$$.

Gọi $$p$$ là một ước nguyên tố bất kì của $$N$$, suy ra $$5(n!)^2 \equiv 1 \pmod p$$ nên

$$\left(\frac{5(n!)^2}{p}\right) = 1.$$

Suy ra $$1 = \left(\frac{5(n!)^2}{p}\right) = \left(\frac{5}{p}\right)$$ theo "tính chất 1", do đó $$p \equiv \pm 1 \pmod 5$$ theo "tính chất 2".

Do $$N$$ có dạng $$5k - 1$$ nên tồn tại ước nguyên tố $$p$$ có dạng $$5k - 1$$, mà $$p$$ không thể có dạng $$10k + 4$$ nên $$p = 10k - 1$$. Rõ ràng $$p > n$$ vì nếu $$p \le n$$ thì $$5(n!)^2 \;\vdots\; p$$.

Do đó, với một số tự nhiên $$n$$ bất kì luôn có một ước nguyên tố dạng $$10k - 1$$ của $$5(n!)^2 - 1$$ lớn hơn $$n$$, hay số số nguyên tố có tận cùng là $$9$$ là vô hạn. $$\square$$

**Ví dụ 6 (Korean 2000).** Cho số nguyên tố $$p = 4k + 1$$. Tính

$$\sum_{x=1}^{p-1} \left(\left[\frac{2x^2}{p}\right] - 2\left[\frac{x^2}{p}\right]\right).$$

*Gợi ý:* Sử dụng "định lý 1".

**Ví dụ 7 (Vietnamese TST 2003).** Cho số nguyên dương $$n$$. Chứng minh rằng $$2^n + 1$$ không có ước nguyên tố dạng $$8k - 1$$.

*Lời giải.* Giả sử tồn tại $$p$$ là ước nguyên tố dạng $$8k - 1$$ của $$2^n + 1$$, khi đó:

- Nếu $$n$$ chẵn thì $$2^n + 1$$ có dạng $$a^2 + 1$$, suy ra $$-1 \equiv a^2 \pmod p$$ hay $$\left(\frac{-1}{p}\right) = 1$$, theo "định lý 3" thì $$p \equiv 1 \pmod 4$$, mâu thuẫn.
- Nếu $$n$$ lẻ thì $$2^n + 1$$ có dạng $$2a^2 + 1$$, suy ra $$1 \equiv -2a^2 \pmod p$$ hay $$\left(\frac{-2}{p}\right) = 1$$, theo "tính chất 2" thì $$p \equiv 1, 3 \pmod 8$$, mâu thuẫn.

Ta có điều phải chứng minh. $$\square$$

**Ví dụ 8 (Serbian 2008).** Tìm các nghiệm nguyên không âm của phương trình

$$12^x + y^4 = 2008^z.$$

*Lời giải.* Nếu $$y = 0$$, suy ra được $$x = z = 0$$. Xét trường hợp $$y > 0$$:

- Nếu $$x$$ chẵn, vế trái có dạng $$a^2 + b^2$$, vì $$251$$ là ước nguyên tố dạng $$4k + 3$$ của $$2008$$ nên $$251 \mid a, 251 \mid b$$, vô lý vì $$(12, 251) = 1$$.
- Nếu $$x$$ lẻ, vế trái có dạng $$3a^2 + b^2$$, do đó $$\left(\frac{-3}{251}\right) = 1$$. Tuy nhiên $$\left(\frac{-3}{251}\right) = \left(\frac{-3}{11}\right)$$ mà $$\left(\frac{-3}{11}\right) = -1$$, mâu thuẫn. Do đó phương trình vô nghiệm khi $$y > 0$$.

Vậy $$(x, y, z) = (0, 0, 0)$$ là nghiệm duy nhất. $$\square$$

Ta cũng có thể tính $$\left(\frac{-3}{251}\right)$$ bằng cách dùng luật thuận nghịch bậc hai:

$$\left(\frac{-3}{251}\right) = \left(\frac{-1}{251}\right)\left(\frac{3}{251}\right) = -1 \cdot \left(\frac{3}{251}\right), \quad \text{vì } 251 = 4k + 3.$$

Áp dụng luật thuận nghịch bậc hai

$$\left(\frac{3}{251}\right)\left(\frac{251}{3}\right) = (-1)^{\frac{3-1}{2}\cdot\frac{251-1}{2}} = -1.$$

Do đó

$$\left(\frac{3}{251}\right) = -\left(\frac{251}{3}\right) \Rightarrow \left(\frac{-3}{251}\right) = -\left(\frac{3}{251}\right) = \left(\frac{251}{3}\right) = \left(\frac{2}{3}\right) = -1.$$

**Ví dụ 9.** Tìm các số nguyên tố $$p$$ sao cho $$p! + p$$ là số chính phương.

*Lời giải.* Dễ thấy $$p = 2$$, hoặc $$p = 3$$ thỏa mãn đề bài.

Xét $$p > 3$$, ta có $$p! + p = p((p - 1)! + 1)$$ suy ra $$(p - 1)! + 1 = px^2$$ với $$x \in \mathbb{Z}$$. Vì $$p > 3$$ nên $$3 \mid (p - 1)!$$, suy ra

$$px^2 = (p - 1)! + 1 \equiv 1 \pmod 4 \Rightarrow p \equiv 1 \pmod 4.$$

Lấy $$a$$ là một bất thặng dư toàn phương lẻ modulo $$p$$, $$1 < a < p$$ suy ra $$a \mid (p - 1)!$$, từ

$$(p - 1)! + 1 = px^2 \Rightarrow px^2 \equiv 1 \pmod a \Rightarrow \left(\frac{p}{a}\right) = 1.$$

Áp dụng luật thuận nghịch bậc hai cho kí hiệu Jacobi

$$\left(\frac{p}{a}\right)\left(\frac{a}{p}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{a-1}{2}} \Rightarrow \left(\frac{p}{a}\right) = \left(\frac{a}{p}\right)(-1)^{\frac{p-1}{2}\cdot\frac{a-1}{2}},$$

mà $$p = 4k + 1$$, $$\left(\frac{a}{p}\right) = -1$$ nên $$\left(\frac{p}{a}\right) = -1$$, mâu thuẫn. Do đó không tồn tại số $$p > 3$$ thỏa mãn đề bài. $$\square$$

## 2. Bài tập tự luyện

**Bài 1.** Cho $$p$$ là số nguyên tố lẻ, $$q$$ là bất thặng dư toàn phương nhỏ nhất của $$p$$. Chứng minh rằng $$q$$ là số nguyên tố.

**Bài 2.** Cho $$a$$ là một thặng dư toàn phương modulo $$p$$. Chứng minh rằng $$-a$$ cũng là thặng dư toàn phương modulo $$p$$ khi và chỉ khi $$p \equiv 1 \pmod 4$$.

**Bài 3.** Chứng minh rằng với $$p$$ là một số nguyên tố lẻ thì $$\sum_{i=1}^{p-1} (i/p) = 0$$.

**Bài 4.** Cho $$p$$ là số nguyên tố lẻ, $$q$$ là bất thặng dư toàn phương nhỏ nhất của $$p$$. Chứng minh rằng $$q$$ là số nguyên tố.

**Bài 5.** Cho $$p$$ là số nguyên tố lớn hơn $$5$$. Chứng minh rằng ít nhất một trong ba số $$2, 5, 10$$ là thặng dư toàn phương modulo $$p$$.

**Bài 6.** Cho $$P(x) = (x^2 - 2)(x^2 - 3)(x^2 - 6)$$. Chứng minh rằng với mọi số nguyên tố $$p$$, luôn tồn tại số nguyên $$k$$ sao cho $$p \mid P(k)$$.

**Bài 7.** Xét đa thức $$P(x) = x^3 + 14x^2 - 2x + 1$$. Chứng minh rằng tồn tại số tự nhiên $$n$$ sao cho với mọi $$x$$ nguyên thì

$$\underbrace{P(P(P(\cdots P(x))))}_{n \text{ lần}} \equiv x \pmod{101}.$$

**Bài 8.** Chứng minh rằng không tồn tại các số nguyên dương $$a, b, c$$ sao cho $$\frac{a^2 + b^2 + c^2}{3(ab + bc + ca)}$$ là một số nguyên.

**Bài 9 (Iranian TST 2013).** Chứng minh rằng không tồn tại các số nguyên dương $$a, b, c$$ sao cho $$a^2 + b^2 + c^2$$ chia hết cho $$2013(ab + bc + ca)$$.

**Bài 10.** Tìm tất cả các số nguyên dương $$n$$ sao cho $$(2^n - 1) \mid (3^n - 1)$$.

**Bài 11.** Tìm các số nguyên dương $$m, n$$ thỏa mãn $$7^n = m^2 + m + 1$$.

**Bài 12.** Tìm các số nguyên $$n \in [100, 1997]$$ thỏa mãn $$n \mid (2^n + 2)$$.

**Bài 13.** Tìm ước nguyên tố nhỏ nhất của $$12^{2^{15}} + 1$$.

**Bài 14.** Chứng minh rằng phương trình $$x^2 = y^3 - 5$$ không có nghiệm nguyên.

**Bài 15 (Sierpinski).** Chứng minh rằng không tồn tại số nguyên dương $$n > 1$$ thỏa mãn $$n \mid (2^{n-1} + 1)$$.

**Bài 16.** Cho ba số nguyên $$a, b, c$$. Chứng minh rằng $$a, b, c, abc$$ không là số chính phương khi và chỉ khi tồn tại vô số số nguyên tố $$p$$ sao cho $$\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right) = \left(\frac{c}{p}\right)$$.

**Bài 17 (Polish MO 2013).** Cho các số nguyên $$a, b$$ sao cho $$3 + a + b^2$$ chia hết cho $$6a$$. Chứng minh rằng $$a$$ âm.

**Bài 18 (Taiwanese MO 1997).** Cho $$k = 2^{2^n} + 1$$ với $$n$$ là số nguyên dương. Chứng minh rằng $$k$$ là số nguyên tố khi và chỉ khi $$k \mid \left(3^{\frac{k-1}{2}} + 1\right)$$.

**Bài 19 (IMO Shortlist 1998).** Tìm các số nguyên dương $$n$$ sao cho tồn tại số nguyên $$m$$ để $$(2^n - 1) \mid (m^2 + 9)$$.

**Bài 20.** Cho $$a, b$$ là hai số nguyên dương thỏa mãn $$ab$$ không là số chính phương. Chứng minh rằng tồn tại vô số số tự nhiên $$n$$ sao cho $$(a^n - 1)(b^n - 1)$$ không là số chính phương.

**Bài 21.** Cho cặp số nguyên dương $$(m, n)$$ thỏa mãn $$\phi(5^m - 1) = 5^n - 1$$. Chứng minh rằng $$\gcd(m, n) > 1$$.

**Bài 22 (Bulgarian MO 1998).** Cho $$m, n$$ là các số nguyên dương thỏa mãn $$A = \frac{(m+3)^n + 1}{3m}$$ là số nguyên. Chứng minh rằng $$A$$ lẻ.

**Bài 23.** Chứng minh rằng $$2^{3^n} + 1$$ có ít nhất $$n$$ ước nguyên tố có dạng $$8k + 3$$.

**Bài 24 (Iranian TST 2004).** Cho trước số nguyên tố $$p$$ và số nguyên dương $$k$$, chứng minh rằng tồn tại số nguyên dương $$n$$ sao cho

$$\left(\frac{n}{p}\right) = \left(\frac{n + k}{p}\right).$$

**Bài 25 (Korean 1999).** Tìm các số nguyên dương $$n$$ sao cho $$3 \mid (2^n - 1)$$ và tồn tại số nguyên $$m$$ sao cho $$\frac{2^n - 1}{3} \mid 4m^2 + 1$$.

## Tài liệu tham khảo

- [1] *The theory of number, a text and source book of problems*, Andrew Adler.
- [2] *Quadratic residue and non-residue*, Steve Wright.
- [3] *An introduction to the theory of numbers*, G. H. Hardy.
- [4] *Elementary theory of numbers*, W. Sierpinski.
- [5] *Số học*, Hà Huy Khoái.
- [6] *Chuyên đề thặng dư bình phương*, Nguyễn Văn Sơn.
- [7] *Chuyên đề thặng dư bình phương*, Nguyễn Huy Hoàng, Trần Hy Đông.
- [8] *Bài giảng Số học*, Nguyễn Vũ Lương.
- [9] `https://artofproblemsolving.com`
- [10] `https://math.stackexchange.com`
