---
layout: epsilon_article
issue_slug: "so-23"
slug: "09-cau-chuyen-ve-dinh-ly-trung-hoa-ve-so-du"
section: "Toán học & Olympic"
title: "Câu chuyện về định lý Trung Hoa về số dư"
author: "Trần Nam Dũng"
pages: "72–82"
year: 2023
lang: vi
permalink: /epsilon/so-23/cau-chuyen-ve-dinh-ly-trung-hoa-ve-so-du/
---

*Trần Nam Dũng (Trường PTNK TP.HCM)*

## Phần I. Mở đầu

**1.** Học sinh tiểu học lớp lớn hoặc THCS lớp nhỏ hầu như ai cũng biết đến bài toán tìm số cam đại loại như sau: *"Bà Ba đem cam ra chợ bán, khoảng trên dưới 100 quả. Khi bà xếp mớ 3 thì còn thừa 2 quả, xếp mớ 5 thì thừa 3 quả còn xếp mớ 7 thì vừa đủ. Hỏi bà Ba có tất cả bao nhiêu quả cam?"*

Một trong những cách giải thông dụng là mò từ từ. Đầu tiên, vì số cam chia $$3$$ dư $$2$$ nên số cam có thể là $$2, 5, 8, 11, 14, \dots$$

Trong dãy này ta nhanh chóng tìm được số $$8$$ chia $$5$$ dư $$3$$. Vậy là số $$8$$ vừa chia $$3$$ dư $$2$$, vừa chia $$5$$ dư $$3$$. Nhưng nó chưa thỏa mãn đề bài vì $$8$$ không chia hết cho $$7$$. Để có thêm những số vừa chia $$3$$ dư $$2$$, vừa chia $$5$$ dư $$3$$, ta thêm vào số $$8$$ các bội số của $$15$$: $$8, 23, 38, 53, 68, 83, 98, \dots$$ và kiểm tra xem số nào trong chúng chia hết cho $$7$$. Kết quả là ta tìm được số $$98$$ thỏa mãn yêu cầu đề bài.

**2.** Tìm hiểu thêm một chút, ta biết bài toán này còn có tên là bài toán Hàn Tín điểm binh. Tục truyền rằng khi Hàn Tín điểm quân số, ông cho lính xếp hàng 3, hàng 5 rồi hàng 7 rồi báo cáo số dư. Từ đó ông tính chính xác quân số đến từng người.

Ví dụ nếu số dư tương ứng là $$2, 3, 0$$ thì số quân sẽ là $$98$$.

Nếu số dư, chẳng hạn là $$1, 0, 2$$, ta cũng làm như phần 1 ở trên như sau: Xét dãy các số chia $$3$$ dư $$1$$ là $$1, 4, 7, 10, \dots$$ thì ta tìm được số $$10$$ chia $$3$$ dư $$1$$ và chia $$5$$ dư $$0$$. Sau đó xuất phát từ số $$10$$, ta cứ cộng thêm các bội của $$15$$ vào thì được $$10, 25, 40, 55, 70, 85, 100, \dots$$ và duyệt theo số dư cho $$7$$ thì ta được số $$100$$ thỏa mãn yêu cầu.

Cách làm ổn nhưng có vẻ thủ công quá! Không lẽ mỗi lần nhận được bộ số dư ta lại mò lại từ đầu như vậy? Có cách nào để giải bài toán một cách tổng quát không? Hóa ra là có, và điều này đã được Hàn Tín đưa ra từ xưa: *"Lấy số dư khi chia cho 3 nhân với 70, rồi cộng với số dư của 5 nhân với 21, cộng số dư cho 7 nhân với 15 rồi cộng hoặc trừ với một bội số của 105"*.

Ví dụ với bộ số dư $$(2, 3, 0)$$ ta được

$$2 \times 70 + 3 \times 21 + 0 \times 15 = 203.$$

Trừ đi $$105$$ thì được $$98$$.

Với bộ số dư $$(1, 0, 2)$$ thì được

$$1 \times 70 + 0 \times 21 + 2 \times 15 = 100.$$

Rất ư là lợi hại. Để nhớ quy tắc này, Hàn Tín còn đặt ra một bài thơ:

> *"Tam nhân đồng hành thất thập suy*  
> *Ngũ thụ mai hoa chấp nhất chi*  
> *Thất nhân đồng hành thu bán nguyệt*  
> *Trừ bách trừ ngũ định vi kỳ"*

Bài này được Hoàng Xuân Hãn dịch thành:

> *"Ba người cùng đi, ít bảy chục*  
> *Năm người cùng hàng, nhân hăm mốt*  
> *Bảy người cùng hàng, nhân mười lăm*  
> *Trừ trăm linh năm thì tính suốt"*

**3.** Công thức của Hàn Tín rất hiệu quả và thú vị. Nếu tò mò một chút, ta sẽ đặt câu hỏi: các số $$70, 21, 15$$ có tính chất gì và được tìm ra như thế nào? Một quan sát đơn giản cho thấy số $$70$$ chia hết cho $$5, 7$$ và chia $$3$$ dư $$1$$. Số $$21$$ chia hết cho $$3, 7$$ và chia $$5$$ dư $$1$$ còn số $$15$$ thì chia hết cho $$3, 5$$ và chia $$7$$ dư $$1$$. Chính vì lẽ đó khi ta có bộ số dư là $$(a, b, c)$$ thì rõ ràng số $$70a + 21b + 15c$$ sẽ có số dư khi chia cho $$3, 5, 7$$ lần lượt là $$a, b, c$$. Và ta chỉ cần cộng hay trừ với một bội số của $$105$$ là sẽ được số tương ứng phù hợp với yêu cầu của đề bài. Việc tìm ra các số như $$70, 21, 15$$ cũng không có gì khó khăn. Chẳng hạn để tìm số chia hết cho $$5, 7$$ và chia $$3$$ dư $$1$$ thì ta chỉ cần duyệt trong các bội số của $$35$$: $$35, 70, 105$$ và tất nhiên sẽ được ngay số $$70$$. Các số $$21, 15$$ cũng được tìm bằng cách tương tự.

Phương pháp tương tự có thể được vận dụng để tìm ra các bộ số "thần bí", khi $$3, 5, 7$$ được thay bởi các số khác, chẳng hạn như trong bài toán sau:

*"Sau khi phải chui vào cái ống đồng để lên xe bắt quân kéo chạy thoát về Tàu, Thoát Hoan hú hồn nói A Bát Xích kiểm điểm lại binh mã. A Bát Xích cho lính xếp hàng 11 thì thấy thừa 7 người, xếp hàng 13 thì thấy thừa 5 người. Cuối cùng, ông ta cho xếp hàng 19 thì thấy thừa 6 người. Hãy cho biết số binh sĩ của Thoát Hoan lúc này biết rằng theo lịch sử thì con số đó không quá 3.000 người."*

Học theo cách của Hàn Tín, ta bắt đầu đi tìm số $$X_1$$ chia hết cho $$13, 19$$ và chia $$11$$ dư $$1$$. Ta sẽ tìm $$X_1$$ dưới dạng $$13 \times 19 \times t = 247t$$. Vì $$247t \equiv 5t \pmod{11}$$, nên ta nhanh chóng tìm được $$t = 9$$. Vậy $$X_1 = 13 \times 19 \times 9 = 2223$$.

Tương tự như vậy, ta tìm $$X_2$$ chia hết cho $$11, 19$$ và chia $$13$$ dư $$1$$. Ta sẽ tìm $$X_2$$ dưới dạng $$11 \times 19 \times t = 209t$$. Vì $$209t \equiv t \pmod{13}$$, nên ta nhanh chóng tìm được $$t = 1$$. Vậy $$X_2 = 209$$.

Cuối cùng cũng giống hoàn toàn như trên, ta tìm được $$X_3 = 286$$. Áp dụng vào bài toán trên ta được đáp số là

$$2223 \times 7 + 209 \times 5 + 286 \times 6 = 18322.$$

Con số này thỏa mãn tất cả các điều kiện về số dư, nhưng quá lớn. Ta phải điều chỉnh bằng cách trừ đi một bội số của $$11 \times 13 \times 19 = 2717$$. Ta trừ đi $$6$$ lần thì được số $$2020$$ là con số hợp lý, thỏa mãn yêu cầu đề bài.

**4.** Vậy định lý Trung Hoa về số dư được phát biểu và chứng minh như thế nào? Rất đơn giản thôi. Cho $$m_1, m_2, \dots, m_k$$ là các số nguyên dương đôi một nguyên tố cùng nhau và $$a_1, a_2, \dots, a_k$$ là các số nguyên bất kỳ. Khi đó hệ phương trình đồng dư

$$X \equiv a_1 \pmod{m_1},\quad X \equiv a_2 \pmod{m_2},\quad \dots,\quad X \equiv a_k \pmod{m_k}$$

luôn có nghiệm và hai nghiệm bất kỳ của nó sai khác nhau một bội số của $$M = m_1 m_2 \cdots m_k$$.

Cách chứng minh hoàn toàn tương tự như cách làm ở phần 3. Ta sẽ đi tìm các số $$X_1, X_2, \dots, X_k$$ sao cho:

- $$X_1$$ chia hết cho $$m_2, m_3, \dots, m_k$$ và chia $$m_1$$ dư $$1$$;
- $$X_2$$ chia hết cho $$m_1, m_3, \dots, m_k$$ và chia $$m_2$$ dư $$1$$;
- ...
- $$X_k$$ chia hết cho $$m_1, m_2, \dots, m_{k-1}$$ và chia $$m_k$$ dư $$1$$.

Và nghiệm của hệ sẽ có dạng

$$X = a_1 X_1 + a_2 X_2 + \dots + a_k X_k + M t.$$

Đặt $$M_i = \frac{M}{m_i}$$ (tích của tất cả các số $$m_j$$, trừ $$m_i$$). Ta chỉ cần tìm $$X_i$$ dưới dạng $$X_i = M_i \cdot t_i$$. Số $$t_i$$ luôn tồn tại vì $$(M_i, m_i) = 1$$ (đây chính là lý do ta cần đến điều kiện các $$m_i$$ đôi một nguyên tố cùng nhau).

**5.** Định lý Trung Hoa về số dư có nhiều ứng dụng thú vị. Nhiều bài toán Olympic khai thác định lý này.

**Bài toán 1 (Olympic Phần Lan).** Tồn tại hay không một đa thức $$P(x)$$ nhận giá trị nguyên với mọi $$x$$ nguyên, không có nghiệm nguyên nhưng với mọi số nguyên dương $$n$$ đều tồn tại $$x$$ sao cho $$P(x)$$ chia hết cho $$n$$?

**Lời giải.** Ta chứng minh đa thức $$P(x) = (3x - 1)(2x - 1)$$ thỏa mãn yêu cầu đề bài. Với $$n = 2^k \cdot m$$ (với $$m$$ lẻ), ta sẽ tìm $$x$$ sao cho $$P(x)$$ chia hết cho $$n$$ bằng cách chọn $$x$$ sao cho

$$\begin{cases} 3x - 1 \equiv 0 \pmod{2^k} \\ 2x - 1 \equiv 0 \pmod{m} \end{cases}$$

Vì $$(3, 2^k) = 1$$ và $$(2, m) = 1$$ nên sẽ tồn tại $$a$$ và $$b$$ sao cho

$$3a \equiv 1 \pmod{2^k},\quad 2b \equiv 1 \pmod{m},$$

từ đó thì hệ trên đây sẽ trở thành

$$\begin{cases} x \equiv a \pmod{2^k} \\ x \equiv b \pmod{m} \end{cases}$$

và sẽ có nghiệm theo định lý Trung Hoa về số dư.

**Bài toán 2 (IMO 1989).** Chứng minh rằng với mọi $$n$$ nguyên dương, ta luôn tìm được $$n$$ số nguyên dương liên tiếp sao cho không có số nào trong chúng là lũy thừa với bậc $$\ge 2$$ của một số nguyên tố.

**Lời giải.** Ý tưởng chính của chúng ta là: một số sẽ không phải là lũy thừa với bậc $$\ge 2$$ của số nguyên tố $$p$$ nếu nó chia hết cho $$p$$ nhưng không chia hết cho $$p^2$$.

Từ ý tưởng này, ta chọn các số nguyên tố phân biệt $$p_1, p_2, \dots, p_n$$. Sau đó ta tìm $$X$$ là nghiệm của hệ

$$\begin{cases}
X \equiv -1 + p_1 \pmod{p_1^2} \\
X \equiv -2 + p_2 \pmod{p_2^2} \\
\dots \\
X \equiv -n + p_n \pmod{p_n^2}
\end{cases}$$

Lúc đó $$X + 1, X + 2, \dots, X + n$$ chính là $$n$$ số cần tìm, vì $$X + i$$ chia hết cho $$p_i$$ nhưng không chia hết cho $$p_i^2$$.

**6.** Quay trở lại với bài toán Hàn Tín điểm binh. Đây có phải là một ứng dụng thực tế của định lý Trung Hoa về số dư? Suy nghĩ một chút, chúng ta thấy rằng Hàn Tín chẳng có lý do gì để phải điểm binh một cách phức tạp như vậy. Chỉ cần xếp hàng 7 chẳng hạn, xem được bao nhiêu hàng và dư bao nhiêu, rồi nhân lên là ra.

Vậy bản chất của vấn đề là gì? Không lẽ đây chỉ là một giai thoại, một bài toán vui?

Xem xét kỹ vấn đề, chúng ta thấy rằng ý đồ của Hàn Tín không phải là đếm số quân, mà là giấu số quân. Trong chiến tranh, đặc biệt là chiến tranh thời xưa, quân số là một điều tối mật, phải giữ kín. Trong quá trình báo cáo lên cho Hàn Tín, thông tin có thể bị rò rỉ bởi sẽ có thám báo khắp nơi. Bằng cách sử dụng các số dư, với trình độ của binh lính thời đó, dĩ nhiên sẽ không thể tính ra được quân số thực sự của từng nhóm và do đó sẽ không ước lượng được quân số của đội quân của Hàn Tín.

Với giả định như vậy, có thể khẳng định rằng Hàn Tín là người đã đưa ra một hình thức mã hóa thông tin. Đây chưa hẳn là mật mã vì thực ra nếu lộ thông tin về các số $$3, 5, 7$$ thì sẽ lộ ra các số $$70, 21, 15$$ ngay. Tuy nhiên, như đã nói ở trên, với trình độ toán học chung của binh lính thì hệ mã này khá an toàn rồi. Điều này cũng như hệ mã Caesar bên phương Tây, chỉ là dịch chuyển bảng chữ cái lên 3 đơn vị thôi cũng đủ để đối phương không đọc được các thông điệp.

**7.** Với trình độ toán học và khả năng tính toán như hiện nay, dĩ nhiên không thể dùng định lý Trung Hoa về số dư để làm mật mã. Tuy nhiên, định lý này được dùng một cách hiệu quả trong tính toán mô-đu-la, một công cụ quan trọng của nhiều hệ thống mật mã. Trong số học mô-đu-la, chúng ta sẽ thực hiện các tính toán trong mô-đun $$n$$ với $$n$$ là một số rất lớn. Chúng ta sẽ cần cộng, trừ, nhân, chia, nâng lên lũy thừa... tất cả trong mô-đun này. Công việc thì khá đơn giản vì cộng trừ, nhân chia và nâng lên lũy thừa thì ta đã học từ hồi tiểu học. Vấn đề là các số của chúng ta rất lớn, cả mô-đun $$n$$ lẫn các số hạng trong các phép toán.

Ý tưởng cơ bản của chúng ta là xét phân tích chính tắc

$$n = p_1^{\alpha_1} \cdot p_2^{\alpha_2} \cdots p_k^{\alpha_k}.$$

Ta sẽ tính toán các phép toán trong các mô-đun nhỏ $$p_i^{\alpha_i}$$ (lúc này các số hạng cũng sẽ nhỏ đi khi được cắt theo mô-đun), sau đó dùng thuật toán Trung Hoa số dư để phục hồi lại kết quả của phép tính cần thực hiện.

Ta lấy một ví dụ đơn giản: Tìm số dư trong phép chia $$2^{2022}$$ cho $$2023$$.

Nếu $$2023$$ là số nguyên tố thì bài toán này quá ngon: theo định lý nhỏ Fermat, đáp số sẽ là $$1$$.

Nhưng $$2023$$ không phải là số nguyên tố: $$2023 = 7 \times 17^2$$.

Ta sẽ dùng sơ đồ ở trên để giải bài toán này. Trước hết ta tìm số dư khi chia $$2^{2022}$$ cho $$7$$. Vì $$2^3 = 8 \equiv 1 \pmod{7}$$ nên ta dễ dàng suy ra $$2^{2022} \equiv 1 \pmod{7}$$.

Để tìm số dư khi chia $$2^{2022}$$ cho $$17^2 = 289$$ ta cũng chú ý rằng $$\varphi(17^2) = 272$$, nên $$2^{272} \equiv 1 \pmod{17^2}$$. Từ đó do $$2022 \equiv 118 \pmod{272}$$ nên $$2^{2022} \equiv 2^{118} \pmod{17^2}$$.

Để tính $$2^{118} \pmod{17^2}$$ ta chú ý: $$118 = 64 + 32 + 16 + 4 + 2$$. Ta có

$$\begin{aligned}
2^2 &\equiv 4 \pmod{17^2}, & 2^4 &\equiv 16 \pmod{17^2}, \\
2^8 &\equiv 256 \pmod{17^2}, & 2^{16} &\equiv (-33)^2 \equiv 222 \pmod{17^2}, \\
2^{32} &\equiv 222^2 \equiv 154 \pmod{17^2}, & 2^{64} &\equiv 154^2 \equiv 18 \pmod{17^2}.
\end{aligned}$$

Cuối cùng

$$2^{118} \equiv 4 \cdot 16 \cdot 222 \cdot 154 \cdot 18 \equiv 234 \pmod{17^2}.$$

Từ đây, áp dụng thuật toán Trung Hoa về số dư, ta tìm được $$2^{2022}$$ chia $$2023$$ dư $$1968$$. Ý tưởng là như vậy, khá đơn giản nhưng đem lại nhiều hiệu quả.

Ta tạm dừng câu chuyện phần 1 ở đây. Chúng ta sẽ thảo luận những vấn đề tiếp theo ở phần 2.

## Phần II. Những vấn đề tiếp theo

Trong phần 1, chúng ta khởi đầu từ các bài toán cổ đơn giản đi đến phát biểu và chứng minh định lý (cũng là thuật toán) phần dư Trung Hoa ở dạng tổng quát cũng như mở đầu nói về các ứng dụng lợi hại của định lý kinh điển này.

Trong phần tiếp theo chúng ta sẽ tiếp tục thảo luận về định lý Trung Hoa về số dư (CRT) trên góc độ tính toán và những ứng dụng có chiều sâu hơn của định lý này.

**8.** Tính toán chính trong thuật toán CRT là tính $$x_i$$ sao cho $$x_i \equiv 1 \pmod{m_i}$$ và $$x_i \equiv 0 \pmod{m_j}$$ với mọi $$j$$ khác $$i$$. Muốn vậy chỉ cần tìm $$t_i$$ sao cho $$M_i t_i \equiv 1 \pmod{m_i}$$, trong đó $$M_i$$ là tích của tất cả các $$m_j$$ với $$j$$ khác $$i$$.

Vậy $$t_i$$ được tính như thế nào? Với các mô-đun nhỏ việc này không khó, chỉ cần duyệt vài số từ nhỏ đến lớn là ra ngay.

Nhưng gặp các số lớn thì sao? Chẳng hạn với $$m_1 = 2003, m_2 = 2017, m_3 = 2023$$ thì các $$x_i$$ được tính như thế nào? ($$x_i = M_i t_i$$).

Dưới đây, ta sẽ nêu cách tính $$x_1$$. Các giá trị $$x_2$$ và $$x_3$$ được tính tương tự.

Ta cần tìm $$t_1$$ sao cho $$m_2 m_3 t_1 \equiv 1 \pmod{m_1}$$. Tức là

$$2017 \cdot 2023 \cdot t_1 \equiv 1 \pmod{2003} \Leftrightarrow 280t_1 \equiv 1 \pmod{2003}.$$

Số $$2003$$ là khá lớn nên ta khó lòng duyệt tuyến tính theo kiểu thử $$t_1$$ từ $$1, 2, 3, \dots$$ Vậy ta có thể làm thế nào?

Do $$2003$$ là số nguyên tố nên $$280^{2002} \equiv 1 \pmod{2003}$$. Như vậy ta chỉ cần chọn $$t_1$$ bằng $$280^{2001} \pmod{2003}$$ là xong.

Nhưng làm sao để tính $$280^{2001} \pmod{2003}$$? Chẳng lẽ nhân 2000 lần? Thế thì có khi còn chậm hơn phép duyệt tuyến tính (mỗi lần chỉ phải cộng thêm 280 vào số dư của phép chia trước đó). Không, ta sẽ dùng một thuật toán tốt hơn để tính $$280^{2001} \pmod{2003}$$. Thuật toán này phần nào đã được giới thiệu ở cuối của phần 1 nhưng vẫn còn hơi thủ công. Ta sẽ trình bày phiên bản cải tiến của thuật toán nói trên, dựa vào biểu diễn nhị phân của $$2001$$:

$$2001 = 11111010001_{(2)}.$$

Để cho tiện, ta đặt $$a = 280$$. Ta lần lượt tính

$$1 \to a \to a^2 \to a^3 \to a^6 \to a^7 \to a^{14} \to a^{15} \to a^{30} \to a^{31} \to a^{62} \to a^{124} \to a^{125} \to a^{250} \to a^{500} \to a^{1000} \to a^{2000} \to a^{2001}.$$

Như vậy, xuất phát từ $$1$$, ở bước $$i$$ ta sẽ bình phương số đang có lên, sau đó sẽ nhân số đang có với $$a$$ hoặc nhân với $$1$$ (tức là để nguyên) tùy theo chữ số thứ $$i$$ từ trái sang trong biểu diễn nhị phân của $$2001$$ là $$1$$ hay $$0$$, rồi lại chuyển sang bước tiếp theo.

Vì số $$2001$$ trong biểu diễn nhị phân có $$11$$ chữ số nên ta có $$11$$ bước, mỗi bước có một hoặc hai phép nhân (bình phương hoặc nhân với $$a$$).

Ở mỗi bước, vì tính theo $$\bmod 2003$$ nên các số hạng và kết quả đều có không quá $$4$$ chữ số. Một cách tổng quát, nếu ta cần tính $$a^m \pmod{n}$$ ($$a < n, m < \varphi(n)$$) thì số phép tính cần thực hiện trong $$\bmod n$$ là không quá $$2\operatorname{len}(m)$$ trong đó $$\operatorname{len}(m)$$ là số chữ số của $$m$$ trong hệ nhị phân. Vì mỗi phép nhân trong $$\bmod n$$ tốn khoảng $$(\operatorname{len}(n))^2$$ phép tính bit nên để tính $$a^m \pmod{n}$$ ta sẽ tốn khoảng $$2\operatorname{len}(m)(\operatorname{len}(n))^2$$ phép tính bit.

Bằng cách này ta tính được $$t_1 = 93$$.

Thuật toán tính $$a^m \pmod{n}$$ ở trên được gọi là thuật toán bình phương liên tiếp ("repeated squarings").

**9.** Như vậy, chúng ta đã tìm được một thuật toán hiệu quả để giải quyết bài toán tìm nghịch đảo của $$a$$ modulo $$n$$, và từ đó giải được bài toán CRT. Tuy nhiên vì số lượng bài toán cơ bản như vậy sẽ phải thực hiện khá nhiều trong quá trình tính toán nên chúng ta cố gắng tìm cách giải "tốt" hơn, nói một cách khác là nhanh hơn cho bài toán tìm nghịch đảo modulo này.

Nếu trình bày một cách ngây thơ thì cách này như sau: Ta cần tìm $$t$$ và $$x$$ sao cho $$280t = 1 + 2003x$$. Từ đây thì

$$t = 7x + \frac{1 + 43x}{280},$$

dẫn đến việc tìm $$x, y$$ sao cho $$1 + 43x = 280y$$. Từ đây lại có

$$x = 6y + \frac{-1 + 22y}{43}.$$

Ta tiếp tục tìm $$y, z$$ sao cho $$-1 + 22y = 43z$$. Đến đây thì ta nhẩm nhanh được ngay $$z = 1, y = 2$$, từ đó

$$x = 6y + z = 6 \cdot 2 + 1 = 13,\quad t = 7x + y = 7 \cdot 13 + 2 = 93.$$

Wow! Có vẻ là nhanh hơn hẳn.

Nếu nhìn kỹ quá trình trên, ta sẽ thấy nó liên quan đến thuật toán Euclid để tìm ước chung của hai số $$2003$$ và $$280$$. Đầu tiên chia $$2003$$ cho $$280$$ được thương là $$7$$, dư $$43$$, sau lại chia $$280$$ cho $$43$$, được thương là $$6$$, dư $$22$$. Lại chia $$43$$ cho $$22$$ được thương là $$1$$ dư $$21$$. Lấy $$22$$ chia cho $$21$$ được thương là $$1$$ dư $$1$$. Lấy $$21$$ chia $$1$$ thì không có dư. Số dư cuối cùng, $$1$$, chính là ước chung lớn nhất của $$2003$$ và $$280$$.

Thế còn $$t$$ đã được tính thế nào từ dãy số dư nói trên? Bỏ qua phép "nhẩm nhanh" ở trên sau bước $$-1 + 22y = 43z$$, ta tính tiếp

$$y = z + \frac{1 + 21z}{22}.$$

Lại tìm $$z, u$$ sao cho $$1 + 21z = 22u$$, rồi

$$z = u + \frac{u - 1}{21}.$$

Đến đây thì rõ ràng $$u = 1, z = 1$$. Ta thấy

$$u = 1,\quad z = u + 0,\quad y = z + 1,\quad x = 6y + z,\quad t = 7x + y.$$

Để đánh giá độ phức tạp của thuật toán Euclid, ta thử đánh giá số lần tối đa mà ta phải thực hiện phép chia:

$$r_0 = r_1 q_1 + r_2,\quad r_1 = r_2 q_2 + r_3, \dots$$

Dãy này sẽ giảm nhanh, nhất là khi các số lệch nhau và thương lớn. Dãy sẽ giảm chậm nhất khi các thương $$q_i$$ nhỏ nhất, tức là bằng $$1$$. Lúc này dãy sẽ giảm như dãy Fibonacci. Như thế ta ước lượng được chặn trên của số lần tối đa ta phải thực hiện phép chia là $$\ln(r_0)$$, tức là tương đương với $$\operatorname{len}(r_0)$$.

Nếu chú ý rằng phép chia các số có $$m$$ chữ số có độ phức tạp cũng khoảng $$m^2$$ thì ta ước lượng thô độ phức tạp của thuật toán Euclid là $$O(m^3)$$ với $$m = \operatorname{len}(r_0)$$, tức là không khác với cách dùng thuật toán bình phương liên tiếp ở trên.

Tuy nhiên, ta nhận thấy rằng, khác với thuật toán nhân nhanh, các số mà ta thực hiện các phép toán trong thuật toán Euclid sẽ nhỏ đi rất nhanh và dĩ nhiên độ phức tạp sẽ nhỏ đi. Một đánh giá kỹ hơn sẽ cho thấy độ phức tạp để tính ƯSCLN của $$a, b$$ sẽ là $$O(\operatorname{len}(a)\operatorname{len}(b))$$.

Việc tìm $$t$$ sao cho $$at \equiv 1 \pmod{n}$$ được thực hiện theo thuật toán tìm ƯSCLN của $$n$$ và $$a$$ như ở trên, rồi phục hồi lại $$t$$, do đó độ phức tạp hoàn toàn tương tự (chỉ nhân thêm hằng số).

**10.** Để dễ hình dung cho việc đánh giá độ phức tạp của thuật toán Euclid mở rộng (tức là thuật toán có đầu vào là $$a, b$$, đầu ra là $$d, s, t$$ sao cho $$(a, b) = d = as + bt$$), ta trình bày các công thức đệ quy của thuật toán này:

$$r_0 = a,\quad r_1 = b;\quad s_0 = 1,\quad s_1 = 0;\quad t_0 = 0,\quad t_1 = 1;$$

$$q_i = \left\lfloor \frac{r_{i-1}}{r_i} \right\rfloor;\quad r_{i+1} = r_{i-1} - r_i q_i;\quad s_{i+1} = s_{i-1} - s_i q_i;\quad t_{i+1} = t_{i-1} - t_i q_i.$$

Dễ dàng chứng minh bằng quy nạp rằng $$r_i = a s_i + b t_i$$. Cho nên khi thuật toán dừng thì ta cũng tìm được $$s$$ và $$t$$.

Với cách trình bày này, thuật toán rất dễ để phân tích. Chú ý khi chạy thì các $$r_i$$ giảm dần, $$s_i$$ và $$t_i$$ đan dấu và có trị tuyệt đối tăng dần. Ngoài việc tìm ra $$s, t$$ cho thuật toán Euclid mở rộng, $$s_i, t_i$$ còn nhiều tính chất thú vị, cho ta nhiều ứng dụng bất ngờ. Tuy nhiên, về các ứng dụng này chúng ta sẽ đề cập đến trong một chủ đề khác, nói riêng về thuật toán Euclid và ứng dụng.

Thuật toán Euclid mở rộng dễ dàng cài đặt bằng các ngôn ngữ lập trình, sử dụng vòng lặp `do while` hay `repeat until`. Nếu chạy bằng tay thì tiện nhất là dùng bảng tính Excel.

**11.** Quay trở lại với các ứng dụng của CRT, trong phần 1, ta thấy CRT dùng để tính toán trong $$\mathbb{Z}_n$$, tức là tính theo mô-đun $$n$$. Số học mô-đu-lô (Modular arithmetic) có nhiều ứng dụng trong lý thuyết mật mã, lý thuyết mã hóa thông tin. Chẳng hạn để tính $$a \cdot b$$ trong $$\pmod{n}$$ thì độ phức tạp (theo cách nhân thông thường nhất) là $$O((\operatorname{len}(n))^2)$$. Nhưng nếu $$n = p \cdot q$$, ta có thể thực hiện trong mô-đun $$p, q$$ tương ứng rồi phục hồi bằng CRT thì độ phức tạp sẽ giảm đáng kể. Điều này đã được chúng ta minh họa ở mục cuối ở phần 1. Ta bỏ qua các phân tích chi tiết về độ phức tạp.

**12.** Định lý Trung Hoa về số dư còn đóng vai trò quan trọng trong lý thuyết thặng dư bình phương. Nhắc lại, số nguyên $$a$$ được gọi là thặng dư bình phương $$\bmod n$$ nếu $$(a, n) = 1$$ và tồn tại $$x$$ nguyên sao cho $$x^2 \equiv a \pmod{n}$$.

Có hai câu hỏi quan trọng được đặt ra ở đây:
1. Cho số nguyên $$a$$ và số nguyên dương $$n$$, hỏi $$a$$ có phải là thặng dư bình phương $$\bmod n$$?
2. Nếu $$a$$ là thặng dư bình phương thì làm sao để tìm tất cả các căn bậc hai của $$a \pmod{n}$$, tức là các $$x$$ sao cho $$x^2 \equiv a \pmod{n}$$?

Với câu hỏi thứ nhất thì điều kiện $$(a, n) = 1$$ có thể kiểm tra được dễ dàng bằng thuật toán Euclid. Với điều kiện thứ hai, ta chia ra thành 3 mức độ:
- **i)** $$n = p$$ nguyên tố. Lúc này ta sử dụng ký hiệu Legendre để kiểm tra (về ký hiệu Legendre chúng ta sẽ nói đến trong một bài khác. Chú ý thuật toán tính ký hiệu Legendre cũng liên quan đến thuật toán Euclid).
- **ii)** Nếu $$n$$ là lũy thừa của số nguyên tố lẻ $$n = p^k$$ thì ta có $$a$$ là thặng dư bình phương $$\bmod p^k$$ khi và chỉ khi $$a$$ là thặng dư bình phương $$\pmod{p}$$. Riêng trường hợp $$n = 2^k$$ thì với $$k$$ nhỏ ta xét dễ, với $$k \ge 3$$ thì $$a$$ là thặng dư bình phương $$\pmod{2^k}$$ khi và chỉ khi $$a$$ là thặng dư bình phương $$\pmod{8}$$, và cụ thể là $$a \equiv 1 \pmod{8}$$.
- **iii)** Nếu $$n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$$ thì $$a$$ là thặng dư bình phương $$\bmod n$$ khi và chỉ khi $$a$$ là thặng dư bình phương $$\pmod{p_i^{a_i}}$$ với mọi $$i = 1, 2, \dots, r$$.

Như nói ở trên, việc kiểm tra bước 1 ta có thể thực hiện bằng ký hiệu Legendre hoặc với $$n$$ nhỏ có thể liệt kê trực tiếp các thặng dư bình phương $$\pmod{n}$$. Ở bước 2, ta dùng một kỹ thuật gọi là "nâng lũy thừa", còn ở bước 3 công cụ mà ta sử dụng chính là định lý Trung Hoa số dư.

Trong mục tiếp theo, ta sẽ xét một ví dụ cụ thể để vừa nêu hướng chứng minh các mục ii, iii nói trên, vừa nêu thuật toán tìm căn bậc hai của số nguyên $$a$$ trong mô-đun hợp số $$n$$.

**13.** Bài toán cụ thể của chúng ta là: Xét xem $$93$$ có phải là thặng dư bình phương $$\bmod 2023$$ không? Nếu phải hãy tìm tất cả các căn bậc hai của nó.

Vì $$2023 = 7 \times 17^2$$ nên điều kiện cần để $$93$$ là thặng dư bình phương $$\bmod 2023$$ là nó phải là thặng dư bình phương $$\pmod{7}$$ và $$\pmod{17}$$. Vì $$93 \equiv 2 \equiv 3^2 \pmod{7}$$ và $$93 \equiv 8 \equiv 5^2 \pmod{17}$$ nên $$93$$ là thặng dư bình phương $$\bmod 7$$ và $$17$$. Ta chứng minh $$93$$ là thặng dư bình phương $$\pmod{17^2}$$ bằng cách chỉ ra $$x$$ sao cho $$x^2 \equiv 93 \pmod{17^2}$$.

Ta tìm $$x$$ dưới dạng $$x = 5 + 17t$$. Khi đó

$$x^2 = 25 + 170t + 17^2 t^2 = 93 + 17(10t - 4) + 17^2 t^2.$$

Bây giờ ta chỉ cần chọn $$t$$ sao cho $$10t - 4$$ chia hết cho $$17$$ là xong. Phép duyệt đơn giản cho ta $$t = 14$$. Từ đó $$x = 5 + 17 \cdot 14 = 243$$. Như vậy trong $$\bmod 7$$ thì $$93$$ là thặng dư bình phương và có hai căn bậc hai $$\pm 3$$, còn trong $$\pmod{17^2}$$ thì $$93$$ cũng là thặng dư bình phương và có hai căn bậc hai là $$\pm 243$$. Bây giờ ta dùng CRT để tìm $$z$$ sao cho

$$z \equiv \pm 3 \pmod{7} \quad \text{và} \quad z \equiv \pm 243 \pmod{17^2}.$$

Khi đó $$z^2 \equiv 93 \pmod{2023}$$. Vì có 4 trường hợp và mỗi một trường hợp sẽ có đúng một nghiệm $$\bmod 2023$$ nên ta sẽ có 4 căn bậc hai của $$93$$, lần lượt là $$\pm 46$$ và $$\pm 913$$. Nếu tính trong khoảng từ $$0$$ đến $$2022$$ thì là $$46, 913, 1110$$ và $$1977$$.

**14.** Như vậy, xuất phát từ một bài toán đơn giản cho học sinh THCS chúng ta đã đi qua bài toán Hàn Tín điểm binh và dạng số học của định lý Trung Hoa về số dư cùng các ứng dụng thú vị của định lý này trong số học mô-đu-la (với những ứng dụng quan trọng trong lý thuyết mật mã, lý thuyết mã hóa thông tin), trong thặng dư bình phương (cũng liên quan đến một số sơ đồ mã công khai và mã có nhiều phía tham gia). Thuật toán Trung Hoa số dư còn có những áp dụng hiệu quả trong tính toán của phép biến đổi Fourier nhanh (Fast Fourier Transform – FFT). Định lý Trung Hoa về số dư có thể phát biểu tổng quát cho các vành và có nhiều ứng dụng quan trọng trong lý thuyết vành đa thức. Chẳng hạn công thức nội suy Lagrange chẳng qua là một hệ quả của định lý Trung Hoa về số dư.

Như vậy thì câu chuyện về định lý Trung Hoa về số dư còn rất dài. Chúng ta sẽ để dành cho các bài viết tiếp theo. Còn bây giờ, chúng ta tạm dừng câu chuyện về định lý Trung Hoa số dư tại đây.

## Tài liệu

1. Hà Huy Khoái, Phạm Huy Điển, *Số học và thuật toán*, NXB Đại học Quốc gia Hà Nội, 2003.
2. Viktor Shoup, *A Computational Introduction to Algebra and Number Theory*, electronic version.
3. C. Ding, D. Pei, A. Salomaa, *Chinese Remainder Theorem: Applications in Computing, Coding, Cryptography*, World Scientific, 1996.
