---
layout: epsilon_article
issue_slug: "so-07"
slug: "08-ve-mot-bo-de-so-hoc"
section: "Toán sơ cấp"
title: "Về một bổ đề số học"
author: "Nguyễn Văn Thế"
pages: "71–78"
year: 2016
lang: vi
permalink: /epsilon/so-07/ve-mot-bo-de-so-hoc/
---

*Nguyễn Văn Thế (Trường THPT Chuyên Hà Tĩnh)*

> Trong bài viết này, chúng tôi giới thiệu về một bổ đề số học liên quan đến tính chia hết trong các bài số mũ.

## 1. Giới thiệu bổ đề

**Bổ đề.** *Cho $$a, b$$ là các số nguyên, $$n$$ là số nguyên dương và $$p$$ là số nguyên tố thỏa mãn $$(n, p - 1) = 1$$. Khi đó nếu $$p \mid a^n - b^n$$ thì $$p \mid a - b$$.*

*Chứng minh.* Nếu $$a, b$$ cùng chia hết cho $$p$$, hoặc $$p = 2$$ thì dễ dàng ta có điều phải chứng minh.

Bây giờ ta chỉ cần xét trường hợp $$p$$ là số nguyên tố lẻ và $$a, b$$ không chia hết cho $$p$$. Do $$(n, p - 1) = 1$$ nên tồn tại các số nguyên dương $$x, y$$ sao cho

$$nx - y(p - 1) = 1 \iff nx = (p - 1)y + 1.$$

Vì $$a, b$$ không chia hết cho $$p$$ nên theo định lý Fermat nhỏ ta có

$$a^{p-1} \equiv b^{p-1} \equiv 1 \pmod{p} \implies a^{y(p-1)} \equiv b^{y(p-1)} \equiv 1 \pmod{p}.$$

Mặt khác từ $$a^n \equiv b^n \pmod{p}$$ thì

$$a^{nx} \equiv b^{nx} \pmod{p}$$

hay

$$a^{(p-1)y + 1} \equiv b^{(p-1)y + 1} \pmod{p} \implies a \equiv b \pmod{p}.$$

Vậy bổ đề chứng minh xong! $$\square$$

**Chú ý:** Khi $$n$$ lẻ thì bổ đề trên vẫn đúng cho dấu cộng, tức giữ nguyên giả thiết. Với $$n$$ lẻ nếu có $$p \mid a^n + b^n$$ thì $$p \mid a + b$$; việc chứng minh điều này làm hoàn toàn tương tự như chứng minh ở trên. Bây giờ ta sẽ đi vào một số bài tập ứng dụng của bổ đề này.

## 2. Một số bài toán áp dụng bổ đề

Trong mục này, chúng tôi giới thiệu một số bài toán được giải quyết bằng cách sử dụng bổ đề trên.

**Bài toán 2.1 (CMO TST 2006).** *Tìm tất cả các cặp số nguyên $$(a, n)$$ sao cho $$\frac{(a + 1)^n - a^n}{n}$$ là số nguyên.*

*Chứng minh.* Nhận thấy cặp $$(a, 1)$$ luôn thỏa mãn. Xét $$n > 1$$:

Gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$ thì $$(n, p - 1) = 1$$. Lúc này theo bổ đề ta có ngay $$p \mid (a + 1) - a = 1$$, vô lý. $$\square$$

**Nhận xét 2.1.** Bài toán trên là một bài chọn đội tuyển tham dự IMO, có thể thấy nếu không biết bổ đề thì nó là một bài toán khó, nhưng nếu chúng ta đã biết bổ đề thì dường như bài toán là hiển nhiên. Điều đáng nói ở đây, là các đại lượng dường như đều là ẩn số, và vẫn xuất hiện các dạng tính chất như chia hết, hay tìm số nguyên; điều này làm cho ta liên tưởng đến bổ đề, đặc biệt là số mũ của một số.

**Bài toán 2.2.** *Chứng minh rằng: Nếu $$x$$ là số nguyên dương và $$p, q$$ là hai số nguyên tố sao cho $$q \mid \frac{x^p - 1}{x - 1}$$ thì $$p = q$$ hoặc $$q \equiv 1 \pmod{p}$$.*

*Chứng minh.* Đặt $$d = (q - 1, p)$$ thì do $$p$$ nguyên tố nên $$d \in \{1, p\}$$.
- Nếu $$d = p$$ thì $$q - 1$$ chia hết cho $$d = p$$, hay $$q \equiv 1 \pmod{p}$$.
- Nếu $$d = 1$$ thì chú ý từ giả thiết ta có $$q \mid x^p - 1$$, nên theo bổ đề ta có $$q \mid x - 1$$. Viết lại giả thiết thành dạng

$$q \mid x^{p-1} + x^{p-2} + \cdots + x + 1.$$

Chú ý rằng $$x \equiv 1 \pmod{q}$$ nên ta có

$$x^{p-1} + x^{p-2} + \cdots + x + 1 \equiv p \pmod{q},$$

mà $$p, q$$ đều là số nguyên tố nên

$$q \mid x^{p-1} + x^{p-2} + \cdots + x + 1 \iff p \equiv 0 \pmod{q} \iff p = q.$$

Vậy bài toán chứng minh xong! $$\square$$

**Nhận xét 2.2.** Bài toán trên phát biểu một cách tương đối ngắn gọn với các đại lượng quen thuộc như số nguyên tố, mặt khác chúng ta vẫn có dạng giả thiết của bổ đề là $$q \mid x^p - 1$$, điều đó dẫn cho chúng ta một suy nghĩ tự nhiên là như thế thì liệu áp dụng bổ đề có được không. Từ phân tích đó ta có được lời giải như trên, vì khi áp dụng bổ đề ta cần điều kiện $$(p, q - 1) = 1$$ nên theo một phản xạ tự nhiên ta gọi ước chung và chia trường hợp cho nó. Các bài toán sau này để áp dụng bổ đề chúng ta thường làm kiểu như vậy, kiểu tách giả thiết ra, để quy bài toán lớn thành những bài toán nhỏ, mà những bài toán nhỏ đó chúng ta có thể có các cách chứng minh đơn giản hơn. Cùng kiểu cách làm đó chúng ta có thể xem thêm lời giải của bài toán ngay sau đây:

**Bài toán 2.3.** *Cho $$n$$ là số nguyên dương và $$p$$ là số nguyên tố lẻ. Chứng minh rằng nếu $$q$$ là ước nguyên tố lẻ của $$n^p + 1$$ thì $$2p \mid q - 1$$ hoặc $$q \mid n + 1$$.*

*Chứng minh.* Đặt $$d = (p, q - 1)$$ thì $$d \in \{1, p\}$$. Nếu $$d = p$$ thì ta có ngay $$p \mid q - 1$$; chú ý $$2 \mid q - 1$$ và $$(2, p) = 1$$ nên ta có $$2p \mid q - 1$$. Nếu $$d = 1$$ thì chú ý rằng $$n^p + 1 = n^p - (-1)^p$$ và $$(-1)^{q-1} = 1^{q-1}$$ (do $$q$$ lẻ) nên áp dụng bổ đề ta có ngay $$q \mid n + 1$$. Vậy bài toán chứng minh xong! $$\square$$

**Nhận xét 2.3.** Bài toán trên dường như mang quá nhiều dáng vóc của Bài toán 2.2, tuy nhiên, nhìn một cách tổng thể, bài này cũng có cái hay ở đó. Bài toán trên vẫn đúng với $$p = 2$$, tức giả thiết không cần $$p$$ lẻ. Với $$p = 2$$ thì bản chất bài toán chỉ là một bổ đề quen thuộc đó là $$n^2 + 1$$ không có ước nguyên tố dạng $$4k + 3$$, từ đó ta có ngay điều phải chứng minh.

**Bài toán 2.4 (Bulgaria 1995).** *Tìm tất cả các số nguyên tố $$q, p$$ sao cho*

$$pq \mid (5^p - 2^p)(5^q - 2^q).$$

*Chứng minh.* Không mất tính tổng quát ta có thể giả sử $$p \le q$$. Do $$(5^p - 2^p)(5^q - 2^q)$$ không chia hết cho $$2$$ và $$5$$ nên $$p \ge 3$$; $$p, q \ne 5$$.

Do $$p$$ nguyên tố và $$p \mid (5^p - 2^p)(5^q - 2^q)$$ nên $$p \mid 5^p - 2^p$$ hoặc là $$p \mid 5^q - 2^q$$. Mặt khác chú ý rằng $$(p, p - 1) = 1$$ và $$(q, p - 1) = 1$$ nên dù ở trường hợp nào thì theo bổ đề ta luôn có $$p \mid 5 - 2 = 3$$. Từ đây ta có $$p = 3$$.

Với $$p = 3$$ thì khi đó thế lại vào giả thiết ta có $$3q \mid (5^3 - 2^3)(5^q - 2^q) = 117(5^q - 2^q)$$ hay

$$q \mid 39(5^q - 2^q).$$

Do đó $$q \mid 39$$ hoặc $$q \mid 5^q - 2^q$$.
- Nếu $$q \mid 39$$ thì $$q \in \{3, 13\}$$.
- Ngược lại nếu $$q \mid 5^q - 2^q$$ thì do $$(q, q - 1) = 1$$ nên theo bổ đề ta có $$q \mid 5 - 2 = 3$$. Từ đây ta cũng có $$q = 3$$.

Vậy các cặp số $$(p, q)$$ cần tìm là $$\{(3, 3), (3, 13), (13, 3)\}$$. $$\square$$

**Nhận xét 2.4.** Dựa vào hình thức phát biểu với dạng quen thuộc cùng vóc dáng của bổ đề, từ phân tích và sử dụng các tính chất cơ bản của số nguyên tố, việc nghĩ đến bổ đề trong bài toán này là khá hiển nhiên do các giả thiết dường như đang quan tâm đến các tính chất như số nguyên tố, chia hết trong số mũ. Đáng chú ý, việc giả sử $$p \le q$$ nhằm cho chúng ta điều kiện $$(q, p - 1) = 1$$; thông thường trong các bài toán số học mà các đại lượng là đối xứng hay hoán vị thì chúng ta thường giả sử như vậy để giảm bớt trường hợp.

Như vậy, đối với việc làm xuất hiện đủ điều kiện giả thiết để áp dụng bổ đề, chúng ta cần linh hoạt trong việc thu hẹp giả thiết của bài toán. Hơn nữa trong các bài toán số học khó, thì việc tiếp cận vấn đề và chia nhỏ giả thiết là một việc hết sức tự nhiên.

**Bài toán 2.5.** *Cho $$p$$ là số nguyên tố và $$q > 5$$ là ước nguyên tố của $$2^p + 3^p$$. Chứng minh rằng: $$q > p$$.*

*Chứng minh.* Gọi $$d = (q - 1, p)$$ thì $$d \in \{1, p\}$$. Nếu $$p \le 5$$ thì hiển nhiên ta có điều phải chứng minh. Xét $$p > 5$$, khi đó nếu $$d = 1$$ thì mọi điều kiện áp dụng bổ đề đều thỏa mãn, vậy áp dụng bổ đề ta có ngay $$q \mid 2 + 3 = 5 \implies q = 5$$, điều này mâu thuẫn với giả thiết. Vậy ta phải có $$d = p$$. Tức lúc này thì $$p \mid q - 1 \implies p \le q - 1 < q$$, điều phải chứng minh. $$\square$$

**Nhận xét 2.5.** Nhìn kết luận chắc hẳn chúng ta có cảm giác lạ lẫm, tuy nhiên nếu chú ý giả thiết thì phần quan trọng nhất vẫn là số mũ và số nguyên tố, điều đó giúp chúng ta có ý nghĩ về việc sử dụng bổ đề. Lại một lần nữa chúng ta có kiểu làm quen thuộc, gọi $$d = (p, q - 1)$$ thì điều này cho ta rất nhiều lợi thế trong việc chia nhỏ bài toán, khi mà một cái thì chúng ta có thể áp dụng bổ đề, cái kia lại là bài toán đơn giản hơn bài toán đầu. Điểm nhấn của bài toán này là vế chứng minh là một bất đẳng thức thì tại sao lại làm như vậy? Chú ý rằng trong số học để chứng minh $$b \le a$$ thì ta thường đi chứng minh $$b \mid a$$; đây có thể coi là mấu chốt của bài toán.

**Bài toán 2.6 (IMO Shortlist 2006).** *Giải phương trình nghiệm nguyên của phương trình:*

$$\frac{x^7 - 1}{x - 1} = y^5 - 1.$$

*Chứng minh.* Viết lại giả thiết thành

$$x^6 + x^5 + \cdots + x + 1 = y^5 - 1$$

với điều kiện $$x \ne 1$$.

Gọi $$p$$ là ước nguyên tố của $$x^6 + x^5 + \cdots + x + 1$$. Ta có $$p \mid x^7 - 1$$. Đặt $$d = (7, p - 1)$$ thì $$d \in \{1, 7\}$$.
- Với $$d = 1$$ thì áp dụng bổ đề ta có $$p \mid x - 1$$. Khi đó

$$x^6 + x^5 + \cdots + x + 1 \equiv 7 \pmod{p} \implies p = 7.$$

- Với $$d = 7$$ thì $$p \equiv 1 \pmod{7}$$.

Nói tóm lại mọi ước dương $$k$$ của $$\frac{x^7 - 1}{x - 1}$$ thì $$k \equiv 0, 1 \pmod{7}$$.

Bây giờ giả sử $$(x, y)$$ là một nghiệm nguyên của phương trình đã cho. Mà

$$y^5 - 1 = (y - 1)(y^4 + y^3 + y^2 + y + 1)$$

nên ta có

$$y - 1 \equiv 0, 1 \pmod{7} \quad \text{và} \quad y^4 + y^3 + y^2 + y + 1 \equiv 0, 1 \pmod{7}.$$

Từ đây ta có điều mâu thuẫn vì khi $$y \equiv 1, 2 \pmod{7}$$ thì

$$y^4 + y^3 + y^2 + y + 1 \equiv 5, 2 \pmod{7}.$$

Vậy phương trình đã cho vô nghiệm. $$\square$$

**Nhận xét 2.6.** Bài toán trên là nếu không biết bổ đề thì chúng ta có thể dùng cấp để biết được các dạng ước của $$x^7 - 1$$ nhưng khá phức tạp. Nếu ai để ý thì bước đầu tiên chính là Bài toán 2.2 mà tôi đã nêu ra ở trên. Để ý rằng với một bài toán nghiệm nguyên thì tính chất nghiệm của chúng luôn là một vấn đề được khai thác rất nhiều. Qua đó giải quyết bài toán này một cách rất sơ cấp.

**Bài toán 2.7 (IMO 1990).** *Xác định tất cả các số nguyên $$n > 1$$ thỏa mãn $$\frac{2^n + 1}{n^2}$$ là một số tự nhiên.*

*Chứng minh.* Để giải bài toán này, ta sẽ cần một bổ đề quen thuộc sau:

Gọi $$v_p(n)$$ là số mũ đúng của $$p$$ trong $$n$$, thì với $$a, b$$ là các số nguyên dương và $$p$$ là số nguyên tố thỏa mãn $$p \mid a + b$$, và $$p$$ không là ước của $$a, b$$. Khi đó với $$n$$ lẻ thì ta có

$$v_p(a^n + b^n) = v_p(a + b) + v_p(n).$$

Bổ đề trên là bổ đề LTE quen thuộc, xin không chứng minh ở đây.

Quay trở lại bài toán: Do $$2^n + 1$$ lẻ nên để $$\frac{2^n + 1}{n^2} \in \mathbb{N}$$ thì $$n$$ lẻ. Gọi $$p$$ là ước số nguyên tố nhỏ nhất của $$n$$. Khi đó ta có $$(n, p - 1) = 1$$, áp dụng bổ đề ta có $$p \mid 2 + 1 = 3$$, từ đây ta có $$p = 3$$.

Áp dụng bổ đề LTE với $$p = 3$$ ta có

$$v_3(2^n + 1) = v_3(2 + 1) + v_3(n) = 1 + v_3(n).$$

Mặt khác, do $$n^2 \mid 2^n + 1$$ nên với mọi $$p$$ nguyên tố là ước của $$n$$ thì

$$v_p(n^2) \le v_p(2^n + 1).$$

Như vậy, với $$p = 3$$ thì ta có

$$2v_3(n) \le 1 + v_3(n) \implies v_3(n) = 1 \quad (\text{do } 3 \mid n).$$

Đặt $$n = 3x$$, với $$x$$ là số nguyên dương lẻ không chia hết cho $$3$$. Thay lại vào giả thiết ta có

$$\frac{8^x + 1}{9x^2} \in \mathbb{N}$$

hay

$$9x^2 \mid 8^x + 1 \implies x^2 \mid 8^x + 1.$$

- Nếu $$x = 1$$ thì $$n = 3$$, thử lại ta thấy $$n = 3$$ thỏa mãn.
- Với $$x > 1$$, gọi $$q$$ là ước nguyên tố nhỏ nhất của $$x$$ thì $$(x, q - 1) = 1$$, từ đây áp dụng bổ đề ta có $$q \mid 8 + 1 = 9$$; kết hợp $$q$$ nguyên tố ta có $$q = 3$$, hay $$3 \mid x$$, mâu thuẫn.

Vậy ta có giá trị cần tìm của $$n$$ là $$n = 3$$. $$\square$$

**Nhận xét 2.7.** Bài toán trên kết hợp khá nhiều kiến thức quan trọng của số học, điểm nhấn là việc kết hợp giữa bổ đề để tìm ra một ước rồi sử dụng bổ đề LTE để biết chứa số mũ đúng của ước đó là bao nhiêu. Khi đó, chúng ta sẽ ước lượng được giá trị chuẩn và giúp bài toán trở nên gọn nhẹ hơn hoặc đưa về một bài toán mới cùng kiểu giả thiết để áp dụng lại cách làm như kiểu xuống thang trong phương trình.

**Bài toán 2.8 (IMO Shortlist 1999).** *Tìm tất cả các cặp số nguyên dương $$(n, p)$$ sao cho $$n \le 2p$$ và $$p$$ là số nguyên tố thỏa mãn*

$$n^{p-1} \mid (p - 1)^n + 1.$$

*Chứng minh.* Nhận thấy $$n = 1$$ thì mọi số $$p$$ là số nguyên tố đều thỏa mãn hay cặp $$(n, p) = (1, p)$$ thỏa mãn bài toán. Ta chỉ việc xét bài toán trên với $$n > 1$$.

Nếu $$p = 2$$ thì từ giả thiết ta có $$n = 2$$. Xét $$p > 2$$ thì $$p$$ lẻ nên $$(p - 1)^n + 1$$ lẻ; khi đó để $$n^{p-1} \mid (p - 1)^n + 1$$ thì $$n$$ lẻ.

Gọi $$q$$ là ước nguyên tố nhỏ nhất của $$n$$, khi đó ta có $$(q - 1, n) = 1$$ và từ giả thiết ta cũng có $$q \mid (p - 1)^n + 1$$, khi đó áp dụng bổ đề ta có $$q \mid (p - 1) + 1 = p \implies q = p$$.

Do $$q = p$$ nên $$p \mid n$$ mà $$n \le 2p$$ và $$n$$ lẻ nên $$n = p$$.

Với $$n = p$$ thì thay vào giả thiết ta có

$$p^{p-1} \mid (p - 1)^p + 1.$$

Do $$p$$ lẻ nên áp dụng bổ đề LTE ta có

$$v_p\big((p - 1)^p + 1\big) = v_p\big((p - 1) + 1\big) + v_p(p) = 2.$$

Từ đây, ta có điều kiện để $$p^{p-1} \mid (p - 1)^p + 1$$ là $$p - 1 \le 2 \implies p = 3$$, do $$p$$ là số nguyên tố lẻ.

Vậy các cặp $$(n, p)$$ cần tìm là $$\{(1, p), (2, 2), (3, 3)\}$$. $$\square$$

**Nhận xét 2.8.** Ở bài toán trên, chúng ta có thể thấy sức mạnh của bổ đề; bên cạnh đó, các bài toán liên quan đến số mũ như bài toán trên thì chúng ta cũng thường nghĩ về số mũ của một số nguyên tố, ở đó bổ đề LTE cũng là một công cụ rất mạnh khi đã giải quyết phần khó của bài toán.

**Bài toán 2.9 (USA 2013).** *Tìm tất cả các bộ ba số nguyên tố $$(p, q, r)$$ thỏa mãn đồng thời*

$$\begin{cases} p \mid q^r + 1 \\ q \mid r^p + 1 \\ r \mid p^q + 1. \end{cases}$$

*Chứng minh.* Giả sử $$r = \min\{p, q, r\}$$.

Khi đó ta có $$(r - 1, q) = 1$$ nên từ $$r \mid p^q + 1$$, áp dụng bổ đề ta có $$r \mid p + 1$$. Đặt $$d = (p - 1, r)$$ thì do $$r \mid p + 1$$ nên $$d = (2, r)$$.

Khi đó nếu $$d = 1$$ thì từ $$p \mid q^r + 1$$ áp dụng bổ đề ta có $$p \mid q + 1$$. Mặt khác để ý rằng khi $$d = 1$$ thì $$r$$ lẻ mà $$r = \min\{p, q, r\}$$ nên

$$p \mid q + 1 \implies p \mid \frac{q + 1}{2} \implies p \le \frac{q + 1}{2} < q.$$

Mặt khác $$p$$ lẻ và $$p \mid q + 1$$ nên $$(p, q - 1) = 1$$. Do vậy, áp dụng bổ đề cho điều kiện $$q \mid r^p + 1$$ ta có $$q \mid r + 1$$ mà $$q, r$$ lẻ nên $$q \mid \frac{r + 1}{2} \implies q < r$$, mâu thuẫn.

Vậy ta phải có $$d = 2$$, tức lúc này $$r = 2$$. Giả thiết bài toán lúc này trở thành

$$\begin{cases} p \mid q^2 + 1 \\ q \mid 2^p + 1 \\ 2 \mid p^q + 1. \end{cases}$$

Đặt $$k = (q - 1, p)$$ thì $$k \in \{1, p\}$$.

Nếu $$k = p$$ thì

$$p \mid q - 1 \implies p \mid q^2 - 1,$$

kết hợp $$p \mid q^2 + 1$$ ta có $$p = 2$$, điều này mâu thuẫn do $$2 \mid p^q + 1$$. Từ đây ta thu được $$k = 1$$.

Lúc này từ điều kiện $$q \mid 2^p + 1$$ áp dụng bổ đề ta thu được $$q \mid 3 \implies q = 3$$, đến đây không khó để ta thu được $$p = 5$$.

Vậy $$(p, q, r) = (5, 3, 2)$$ và các hoán vị vòng quanh. $$\square$$

**Nhận xét 2.9.** Bài toán trên là một minh chứng điển hình cho thấy sức mạnh công phá của bổ đề, chúng ta có thể thấy dấu hiệu đặc trưng của bổ đề qua giả thiết liên quan đến số nguyên tố và các số mũ. Từ chỗ linh động trong khâu xử lý giả thiết, chúng ta đã làm vấn đề bài toán được sáng tỏ từng bước, từng bước một. Một cách tự nhiên, chúng ta sẽ giản ước đi giả thiết hoặc thu hẹp giả thiết, giống như một cách để tạo nên điều kiện cần để áp dụng bổ đề.

Ngoài cách đi từng bước như trên thì chúng ta có thể làm bài này bằng cách áp dụng Bài toán 2.3 bằng việc xét trường hợp cả 3 số cùng lẻ và trường hợp có một số bằng 2. Bản chất cũng không thay đổi nhưng hơi thiếu đi sự tự nhiên trong việc rút gọn giả thiết như cách làm ở trên.

**Bài toán 2.10 (VMEO tháng 10).** *Cho trước số nguyên dương $$k$$. Tìm điều kiện của số nguyên dương $$m$$ theo $$k$$ sao cho tồn tại duy nhất một số nguyên dương $$n$$ thỏa mãn:*

$$n^m \mid 5^{n^k} + 1.$$

*Chứng minh.* Đầu tiên ta có $$n = 1$$ luôn thỏa mãn đề bài, tức ta cần tìm $$m$$ theo $$k$$ sao cho không tồn tại số nguyên dương $$n > 1$$ thỏa mãn đề bài.
- Xét $$m \le k + 1$$: Khi đó chọn $$n = 3$$ ta có:

$$v_3\big(5^{3^k} + 1\big) = v_3(5 + 1) + v_3(3^k) = 1 + k.$$

Suy ra $$3^m \mid 5^{3^k} + 1$$. Hay $$n = 3$$ thỏa mãn, mâu thuẫn với giả thiết $$n$$ là duy nhất.
- Xét $$m > k + 1$$: Ta sẽ chứng minh rằng $$n = 1$$ là số duy nhất thỏa mãn giả thiết. Thật vậy, giả sử tồn tại $$n > 1$$ thỏa mãn $$n^m \mid 5^{n^k} + 1$$, khi đó ta có

$$5^{n^k} + 1 \equiv 2 \pmod{4}$$

nên nếu $$n$$ chẵn thì

$$v_2(n^m) = m \cdot v_2(n) \ge m > k + 1,$$

suy ra $$n^m$$ không là ước của $$5^{n^k} + 1$$, vô lý. Vậy ta phải có $$n$$ lẻ.

Gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$ thì ta có $$p$$ lẻ và $$(p - 1, n) = 1$$. Lúc này

$$p \mid n^m \implies p \mid 5^{n^k} + 1 = 5^{n^k} + (-1)^{n^k}.$$

Áp dụng bổ đề ta có $$p \mid 5 + (-1) = 4$$ hoặc thực chất: chú ý $$p \mid 5^{n^k} + 1$$ với $$n^k$$ lẻ và $$(p-1, n^k) = 1$$ nên theo bổ đề $$p \mid 5 + 1 = 6$$, mà $$p$$ lẻ nên $$p = 3$$. Do $$n^m \mid 5^{n^k} + 1$$ nên ta có

$$v_3(n^m) \le v_3\big(5^{n^k} + 1\big),$$

mặt khác theo bổ đề LTE ta có:

$$v_3\big(5^{n^k} + 1\big) = v_3(5 + 1) + v_3(n^k) = 1 + k \cdot v_3(n).$$

Như vậy, ta thu được

$$m \cdot v_3(n) \le 1 + k \cdot v_3(n) \iff (m - k) \cdot v_3(n) \le 1. \qquad (*)$$

Do $$v_3(n) \ge 1$$ nên từ $$(*)$$ ta có:

$$\begin{cases} m = k + 1 \\ v_3(n) = 1 \end{cases} \quad \text{hoặc} \quad m \le k.$$

(Mâu thuẫn với trường hợp đang xét là $$m > k + 1$$).

Vậy điều kiện cần tìm của $$m$$ là $$m > k + 1$$. $$\square$$

**Bài toán 2.11 (Nghệ An 2015).** *Tìm tất cả các số tự nhiên $$a$$ sao cho tồn tại số tự nhiên $$n > 1$$ thỏa mãn*

$$n^2 \mid a^n + 1.$$

*Chứng minh.* Ta sẽ chứng minh tất cả các số $$a \ne 2^k - 1$$ với $$k \in \mathbb{N}^*$$ đều thỏa mãn bài toán.

Thật vậy, với $$a \ne 2^k - 1$$ thì khi đó $$a + 1 \ne 2^k$$, hay tồn tại số nguyên tố $$p$$ lẻ là ước của $$a + 1$$. Chọn $$n = p$$, khi đó ta có $$p^2 \mid a^p + 1$$, đpcm.

Bây giờ ta sẽ chứng minh $$a = 2^k - 1$$ không thỏa mãn bài toán.

Giả sử có số $$a = 2^k - 1$$ thỏa mãn bài toán, tức tồn tại số nguyên dương $$n > 1$$ sao cho

$$n^2 \mid (2^k - 1)^n + 1.$$

Gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$ thì $$(p - 1, n) = 1$$. Mặt khác chú ý rằng $$n$$ không thể chẵn vì nếu $$n$$ chẵn thì $$n^2 \equiv 0 \pmod{4}$$ còn $$(2^k - 1)^n + 1 \equiv 2 \pmod{4}$$, vô lý. Vậy phải có $$n$$ lẻ, lúc này áp dụng bổ đề ta có

$$p \mid (2^k - 1) + 1 = 2^k \implies p = 2,$$

tức $$n$$ chẵn, mâu thuẫn. Vậy các số $$a$$ cần tìm là $$a \ne 2^k - 1$$, $$a \in \mathbb{N}^*$$ (và $$a = 0$$ không thỏa mãn). $$\square$$

## 3. Một số bài tập vận dụng

**Bài 3.1 (AoPS).** Cho $$n$$ là số nguyên dương thỏa mãn $$13 \mid 6^n + 7^n$$. Chứng minh rằng $$13 \mid n$$.

**Bài 3.2 (T10-439 THTT).** Tìm tất cả các số nguyên dương lẻ $$n$$ sao cho $$15^n + 1$$ chia hết cho $$n$$.

**Bài 3.3.** Tìm tất cả các cặp số nguyên tố $$p, q$$ thỏa mãn

$$\begin{cases} p^2 + 1 \mid 2003^q + 1 \\ q^2 + 1 \mid 2003^p + 1. \end{cases}$$

**Bài 3.4.** Tìm tất cả các số nguyên dương $$m, n$$ thỏa mãn $$n > 1$$ và

$$n \mid 1 + 3^{3^n} + 3^{2 \cdot 3^n}.$$

**Bài 3.5 (Trung Quốc 2009).** Tìm tất cả các cặp số nguyên tố $$(p, q)$$ sao cho

$$pq \mid 5^p + 5^q.$$

## Tài liệu tham khảo

1. *Tài liệu Chuyên Toán Giải Tích 12*, Đoàn Quỳnh (Chủ biên), NXB GD năm 2015.
2. Diễn đàn toán học VMF.
3. Diễn đàn toán học AoPS.
