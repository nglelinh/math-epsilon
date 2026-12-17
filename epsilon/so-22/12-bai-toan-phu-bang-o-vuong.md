---
layout: epsilon_article
issue_slug: "so-22"
slug: "12-bai-toan-phu-bang-o-vuong"
section: "Toán học & Olympic"
title: "Bài toán phủ bảng ô vuông"
author: "Nguyễn Tất Thu"
pages: "147–161"
year: 2022
lang: vi
permalink: /epsilon/so-22/bai-toan-phu-bang-o-vuong/
---

*Nguyễn Tất Thu*  
*Đồng Nai*

## Tóm tắt

Các bài toán về phủ bàn cờ thường xuất hiện trong các kì thi học sinh giỏi các cấp và trong các tạp chí về Toán học. Lời giải các bài toán này rất đa dạng và học sinh thường gặp khó khăn khi giải quyết bài toán này. Trong bài viết này, chúng tôi giới thiệu một số thuật toán thường hay sử dụng khi giải quyết các bài toán về phủ bàn cờ.

Với bài toán về phủ bàn cờ ta thường gặp các câu hỏi sau:

- Xác định tất cả các giá trị của kích thước (bàn cờ $$m \times n$$) sao cho có thể phủ được bàn cờ bởi các mino cho trước.
  Để trả lời câu hỏi này ta thường thực hiện theo hai bước.
  **Bước 1:** Bằng các lập luận ta tìm ra điều kiện cần đối với $$m, n$$.
  **Bước 2:** Với điều kiện tìm được ở trên, ta chỉ ra cách phủ bảng. Thường để chỉ ra cách phủ bảng ta chia bảng lớn thành các bảng có kích thước nhỏ hơn và chỉ ra cách phủ trên các bảng nhỏ.

- Có thể phủ được bảng cho trước bởi các quân cờ cho trước hay không?
  Với bài toán này, nếu câu trả lời là có thì chúng ta cần chỉ ra một cách phủ và thông thường ta chia bảng đã cho thành các bảng nhỏ hơn và chỉ ra cách phủ các hình nhỏ đó. Vì vậy, ta thường dùng quy nạp để chỉ ra cách phủ.
  Với câu trả lời là không thì ta thường tạo ra các bất biến để dẫn đến điều vô lí. Để tạo bất biến ta thường dùng cách tô màu hoặc điền số.

- Nếu không phủ kín được bàn cờ thì hãy xác định tất cả các vị trí của các ô còn trống.

- Cho trước một bàn cờ với kích thước xác định, nếu phủ được bàn cờ thì số nhỏ nhất (hoặc lớn nhất) một loại mino nào đó (trong số các mino đã cho) cần dùng là bao nhiêu?

Sau đây, ta xét một số ví dụ.

**Bài toán 1.** *Tìm tất cả các số nguyên dương $$n$$ để có thể phủ bảng $$n \times n$$ bởi các quân cờ mino:*

1. *$$T$$–mino.*
2. *$$L$$–mino $$4$$ ô vuông.*
3. *$$1 \times 4$$.*

![Các quân cờ T-mino, L-mino và 1x4-mino](/public/epsilon/so-22/figures/fig12-1.svg)

**Lời giải.**

1. Ta thấy mỗi $$T$$–mino có $$4$$ ô vuông đơn vị, do đó để phủ được bảng $$n \times n$$ thì trước hết số ô vuông trên bảng (có $$n^2$$ ô vuông) phải là bội của $$4$$, tức là $$n^2 \vdots 4$$, hay $$n$$ là số chẵn. Vậy ta đã tìm được điều kiện cần của $$n$$, phải chăng rằng với $$n$$ chẵn ta có thể phủ bàn cờ? Bằng cách xét các giá trị cụ thể $$n = 2$$ ta thấy không phủ được, với $$n = 4$$ ta có thể phủ được theo hình dưới đây.

   ![Cách phủ bảng 4x4 bằng 4 quân T-mino](/public/epsilon/so-22/figures/fig12-2.svg)

   Từ đây, ta thấy với $$n = 4k$$ thì ta có thể phủ được bằng cách chia bảng $$n \times n$$ thành $$k^2$$ bảng hình vuông $$4 \times 4$$ và mỗi hình vuông nhỏ ta phủ được theo cách trên. Do đó, ta có dự đoán $$n \vdots 4$$ mới phủ được. Để làm điều này, ta cần chứng minh với $$n \equiv 2 \pmod 4$$ thì không thể phủ được, ta xét trường hợp $$n = 6$$. Để chứng minh không phủ được ta cần tạo ra một điều mâu thuẫn và để làm điều này ta tạo ra một bất biến bằng cách tô màu dạng bàn cờ vua (các ô được tô màu đen trắng xen kẽ nhau). Khi đó, ta thấy có tất cả $$18$$ ô được tô màu đen. Hơn nữa, ta thấy mỗi quân cờ $$T$$–mino chỉ phủ đúng $$1$$ ô đen hoặc $$3$$ ô đen. Hơn nữa, để phủ bảng $$6 \times 6$$ ta cần dùng $$9$$ quân cờ. Do đó, giả sử nếu phủ được thì số ô đen trên bảng phải là số lẻ. Điều này không thể xảy ra. Với cách làm tương tự ta chứng minh được trong trường hợp tổng quát.

   ![Tô màu bàn cờ 6x6 xen kẽ đen trắng](/public/epsilon/so-22/figures/fig12-3.svg)

   Ở trên, ta đã dùng cách tô màu xen kẽ để tạo ra bất biến số ô đen trên bảng là số lẻ. Dựa vào cách tô màu đó, ta thấy số quân cờ $$T$$–mino chỉ có hai loại chứa $$1$$ ô đen (loại 1) và chứa $$3$$ ô đen (loại 2). Do đó, nếu gọi $$x, y$$ là số quân cờ $$T$$–mino loại 1 và loại 2, ta có hệ phương trình

   $$\begin{cases} x + y = \dfrac{n^2}{4} \\ x + 3y = \dfrac{n^2}{2} \end{cases} \Rightarrow y = \frac{n^2}{8}.$$

   Do $$y \in \mathbb{N}$$, nên ta có $$n^2 \vdots 8$$, hay $$n \vdots 4$$.
   Với $$n \vdots 4$$ thì ta phủ được theo cách trên.

2. Với trường hợp phủ quân cờ $$L$$–mino ta cũng thấy được $$n$$ là số chẵn, hay $$n = 2k$$ và bằng cách xét các giá trị $$n = 2$$, $$n = 4$$ ta cũng thấy chỉ có $$n = 4$$ là phủ được, do đó với $$n = 4k$$ ta phủ được. Do đó, ta dự đoán $$n = 4k + 2$$ không thể phủ được. Với cách tô màu như trên ta thấy có tất cả $$2(2k+1)^2$$ ô đen và mỗi quân cờ $$L$$–mino chứa đúng $$2$$ ô đen, nên ta không dẫn đến mâu thuẫn nào cả! Vì vậy cách tô màu trên không hiệu quả trong bài toán này. Ta tìm cách tô màu khác. Bây giờ ta tô các cột xen kẽ.

   ![Tô màu các cột xen kẽ trên bảng 6x6](/public/epsilon/so-22/figures/fig12-4.svg)

   Khi đó, mỗi quân cờ $$L$$–mino chứa $$1$$ ô đen hoặc $$3$$ ô đen. Với cách làm tương tự như trên ta cũng dẫn đến $$n \vdots 4$$.

3. Với quân cờ $$1 \times 4$$ ta cũng thấy $$n$$ chẵn và với $$n = 4$$ ta có thể phủ được, do đó với $$n = 4k$$ ta phủ được. Với $$n = 2$$ ta không thể phủ do đó, ta dự đoán $$n = 4k + 2$$ không thể phủ. Hai cách tô màu ở trên không dẫn đến mâu thuẫn nào cả, nên ta tìm cách tô màu khác. Ta tô đen các ô nằm hàng chẵn và cột chẵn bởi màu đen, các ô còn lại tô màu trắng (hay ngược lại).

   ![Tô màu bảng 6x6 theo hàng chẵn và cột chẵn](/public/epsilon/so-22/figures/fig12-5.svg)

   Ta thấy số ô trắng là $$k^2$$. Hơn nữa mỗi quân cờ domino $$1 \times 4$$ chứa $$0$$ hoặc $$2$$ ô trắng. Do đó, số ô trắng phải là số chẵn, hay $$k$$ chẵn. Từ đó, ta có $$n = 4m$$.
   Với $$n = 4m$$ ta chứng minh có thể lát bảng $$n \times n$$ bởi các quân cờ domino $$1 \times 4$$. Ta chia hình vuông $$4m \times 4m$$ thành $$m^2$$ hình vuông $$4 \times 4$$. Rõ ràng mỗi hình vuông $$4 \times 4$$ luôn phủ kín được bởi các quân cờ domino $$1 \times 4$$. $$\square$$

**Bài toán 2.** *Một bảng ô vuông kích thước $$n \times m$$ có thể phủ kín bởi các quân cờ ô vuông $$2 \times 2$$ và quân cờ chữ nhật $$1 \times 4$$. Hỏi có thể thay một quân cờ mino vuông bởi quân cờ chữ nhật và bằng cách chuyển chỗ các quân cờ còn lại để có thể phủ kín bàn cờ hay không?*

**Lời giải.** Với bài toán này ta dự đoán là không thể. Vì nếu có thể thì ta cần chỉ ra cách phủ, ở đây ta không biết kích thước của bảng và vị trí các quân cờ mino, nên việc chỉ ra cách phủ rất khó để thực hiện. Để chứng minh không phủ được ta cần tạo ra bất biến và từ bất biến đó ta suy ra được điều mâu thuẫn. Bây giờ ta tô màu các ô $$(2k; 2r)$$ của bảng bởi màu đen.

![Tô màu các ô (2k, 2r) trên bảng](/public/epsilon/so-22/figures/fig12-6.svg)

Ta thấy mỗi quân cờ mino-vuông chiếm $$1$$ ô đen, còn mỗi quân cờ mino-chữ nhật chiếm $$2$$ ô đen hoặc $$0$$ ô đen. Do đó, khi thay một quân cờ mino-vuông bởi một quân cờ mino-chữ nhật thì số ô đen trong bảng sẽ tăng $$1$$ hoặc giảm $$1$$. Điều này vô lí. $$\square$$

**Bài toán 3.** *Người ta dùng các domino $$L$$ và hình vuông $$2 \times 2$$ để phủ kín bảng ô chữ nhật $$4 \times 2019$$. Chứng minh rằng số quân cờ domino $$L$$ dùng để lát là số chẵn.*

**Lời giải.** Ta điền các số $$1$$ và $$5$$ vào bảng như hình dưới.

![Điền số 1 và 5 vào bảng 4x2019](/public/epsilon/so-22/figures/fig12-7.svg)

Khi đó tổng các số ghi trên mỗi quân cờ domino $$L$$ chia hết cho $$8$$, còn tổng các số ghi trên quân cờ $$2 \times 2$$ chia $$8$$ có số dư là $$4$$. Hơn nữa tổng các số ghi trên bảng là

$$12 \cdot 2019 \equiv 4 \pmod 8$$

và có tất cả $$2019$$ quân cờ. Do đó, nếu số quân cờ $$2 \times 2$$ là số chẵn, thì tổng các số ghi trên các quân cờ $$2 \times 2$$ chia hết cho $$8$$, suy ra vô lí. Do đó, số quân cờ $$2 \times 2$$ dùng phải là số lẻ, điều đó dẫn tới số quân cờ $$L$$ phải là số chẵn.

**Cách 2.** Ta tô màu các cột lẻ bởi màu đen. Khi đó, mỗi quân cờ $$2 \times 2$$ chứa $$2$$ ô đen và mỗi quân cờ $$L$$ chứa $$1$$ hoặc $$3$$ ô đen.
Gọi $$x, y, z$$ lần lượt là số quân cờ $$2 \times 2$$ và số quân cờ $$L$$ chứa $$1$$ ô đen và $$3$$ ô đen. Ta có

$$2x + y + 3z = 1010 \cdot 4.$$

Suy ra $$y + 3z \equiv 0 \pmod 2$$, hay $$y + z \equiv 0 \pmod 2$$. $$\square$$

**Bài toán 4.** *Phủ hình vuông $$5 \times 5$$ bằng các quân domino hình chữ $$L$$ sao cho các ô không chườm lên nhau thì còn thừa $$1$$ ô không được phủ. Hỏi ô đó có thể nằm ở vị trí nào?*

**Lời giải.** Ta đánh số $$25$$ ô vuông của bảng: các ô vuông ở số hàng lẻ và số cột lẻ là số $$7$$ (có $$9$$ ô); $$16$$ ô vuông còn lại ta đánh số $$-4$$ (như hình vẽ bên dưới).

![Đánh số 7 và -4 trên bảng 5x5](/public/epsilon/so-22/figures/fig12-8.svg)

Nhận xét khi ta lát một quân domino $$L$$ bất kì vào bảng bên thì tổng ba ô số trong quân domino $$L$$ ấy hiển nhiên là số âm.
Từ nhận xét trên: Nếu ô không được lát là ô số mang số $$-4$$ thì tổng các ô còn lại là: $$7 \cdot 9 + (-4) \cdot 15 = 3 > 0$$. Và do đó phần còn lại không thể lát kín bằng các quân domino $$L$$.
Do đó các ô không được lát chỉ có thể nằm trong số các ô mang số $$7$$. Ta sẽ chỉ ra các ô này đều có thể là ô không được lát.
Do tính đối xứng của hình vuông $$5 \times 5$$ ta chỉ cần chỉ ra cách lát trong 3 trường hợp:

![Ba cách lát bảng 5x5 chừa lại 1 ô](/public/epsilon/so-22/figures/fig12-9.svg)

**Cách 2:** Ta tô màu như hình vẽ.

![Tô màu 9 ô ở hàng lẻ, cột lẻ trên bảng 5x5](/public/epsilon/so-22/figures/fig12-10.svg)

Nếu ô có màu trắng không được phủ thì cả $$9$$ ô đen đều được phủ. Mà mỗi triminô chỉ phủ đúng một ô đen. Suy ra có ít nhất $$9$$ triminô được dùng. Khi đó số ô ít nhất được phủ là $$9 \times 3 = 27 > 25$$. Vô lí.
Vậy ô không được phủ phải là ô đen. $$\square$$

**Bài toán 5.** *Có thể phủ bảng $$2023 \times 2023$$ bởi các quân cờ hình vuông $$3 \times 3$$ và $$4 \times 4$$ hay không?*

**Lời giải.** Với những bài toán này thường câu trả lời là không phủ được và chúng ta cần tìm một bất biến để dẫn đến điều mâu thuẫn nếu phủ được. Ta có thể thực hiện theo các cách sau:

**Cách 1 (Trương Thụ Nghĩa - PTNK, Phạm Lê Huy Hoàng - Chuyên Lương Thế Vinh):**
Ta ghi $$1$$ vào các ô hàng lẻ và số $$-1$$ vào các ô hàng chẵn.

![Điền 1 và -1 theo hàng lẻ và hàng chẵn](/public/epsilon/so-22/figures/fig12-11.svg)

Khi đó, ta thấy tổng các số ghi trên mỗi hình vuông $$3 \times 3$$ bằng $$3$$ hoặc $$-3$$ và tổng các số ghi trên mỗi hình vuông $$4 \times 4$$ bằng $$0$$. Do đó, nếu phủ được bảng $$2023 \times 2023$$ bởi các hình vuông $$3 \times 3$$ và $$4 \times 4$$ thì tổng các số ghi trên bảng là một số chia hết cho $$3$$. Tuy nhiên tổng các số ghi trên bảng bằng $$2023$$ không chia hết cho $$3$$. Do đó, câu trả lời là không thể phủ.

**Cách 2 (Nguyễn Xuân Phúc - Chuyên Lý Tự Trọng, Cần Thơ):**
Trước hết ta ghi vào bảng các số $$1$$ và $$-1$$ xen kẽ nhau và $$4$$ ô vuông đơn vị ở $$4$$ góc đều ghi số $$1$$.

![Điền 1 và -1 xen kẽ kiểu bàn cờ](/public/epsilon/so-22/figures/fig12-12.svg)

Khi đó, tổng các số trên bảng $$4 \times 4$$ bằng $$0$$ còn tổng các số trên bảng $$3 \times 3$$ bằng $$1$$ (loại 1) hoặc $$-1$$ (loại 2). Do tổng các số trên bảng bằng $$1$$, nên số hình vuông $$3 \times 3$$ loại 1 nhiều hơn số hình vuông $$3 \times 3$$ loại 2 đúng một hình vuông. Bây giờ ta đánh số lại như sau:

![Điền 1 và -8 trên bảng 7x7](/public/epsilon/so-22/figures/fig12-13.svg)

Khi đó, ta thấy tổng các số ghi trên bảng $$3 \times 3$$ loại 1 bằng $$0$$, loại 2 bằng $$-9$$ và tổng các số trên hình vuông $$4 \times 4$$ bằng $$-20$$. Gọi $$x$$ là số hình vuông $$3 \times 3$$ loại 1 dùng để phủ. Khi đó, ta có phương trình

$$x \cdot 0 + (x - 1) \cdot (-9) + \left(\frac{2023^2 - (2x - 1) \cdot 9}{16}\right) \cdot (-20) = 1011^2 \cdot (-8) + 2023^2 - 1011^2.$$

Giải phương trình trên ta được $$x \notin \mathbb{Z}$$.

**Cách 3:** Ngoài hai cách ở trên ta có thể điền số theo cách sau:
Đặt $$x = \cos \dfrac{2\pi}{3} + i \sin \dfrac{2\pi}{3}$$ và $$y = \cos \dfrac{2\pi}{4} + i \sin \dfrac{2\pi}{4}$$. Tại ô vuông $$(i; j)$$, ta điền số $$x^i \cdot y^j$$. Xét bảng ô vuông $$m \times m$$ và giả sử ở ô góc trái của bảng ghi số $$x^{\alpha} y^{\beta}$$. Khi đó, tổng các số được ghi trong các ô của bảng này là

$$\sum_{i=\alpha}^{m+\alpha-1} \sum_{j=\beta}^{m+\beta-1} x^i y^j = x^{\alpha} y^{\beta} \cdot \frac{x^m - 1}{x - 1} \cdot \frac{y^m - 1}{y - 1}.$$

Ta có

$$x^m - 1 = 0 \Leftrightarrow m \vdots 3 \text{ và } y^m - 1 = 0 \Leftrightarrow m \vdots 4.$$

Từ đó, ta suy ra tổng các số được ghi trong các bảng ô vuông $$3 \times 3$$ và $$4 \times 4$$ bằng $$0$$.
Do đó, nếu phủ được thì tổng các số trong bảng bằng $$0$$. Tuy nhiên, tổng các số trong bảng bằng

$$xy \cdot \frac{x^{2023} - 1}{x - 1} \cdot \frac{y^{2023} - 1}{y - 1} \neq 0.$$

$$\square$$

**Bài toán 6.** *Tìm số nguyên dương $$n$$ nhỏ nhất sao cho có thể phủ bàn ô vuông $$n \times n$$ bởi đồng thời hai loại ô vuông $$40 \times 40$$ và $$49 \times 49$$.*

**Lời giải.** Đặt $$x = \cos \dfrac{2\pi}{40} + i \cdot \sin \dfrac{2\pi}{40}$$ và $$y = \cos \dfrac{2\pi}{49} + i \cdot \sin \dfrac{2\pi}{49}$$.
Ta điền vào ô $$(i, j)$$ của bảng số $$x^i \cdot y^j$$ với $$1 \le i, j \le n$$.
Xét bảng ô vuông $$m \times m$$ và giả sử ở ô góc trái của bảng ghi số $$x^{\alpha} y^{\beta}$$. Khi đó, tổng các số được ghi trong các ô của bảng này là

$$\sum_{i=\alpha}^{m+\alpha-1} \sum_{j=\beta}^{m+\beta-1} x^i y^j = x^{\alpha} y^{\beta} \cdot \frac{x^m - 1}{x - 1} \cdot \frac{y^m - 1}{y - 1}.$$

Ta có

$$x^m - 1 = 0 \Leftrightarrow m \vdots 40 \text{ và } y^m - 1 = 0 \Leftrightarrow m \vdots 49.$$

Từ đó, ta suy ra tổng các số được ghi trong các bảng ô vuông $$40 \times 40$$ và $$49 \times 49$$ bằng $$0$$.
Do đó, tổng các số ghi trong bảng $$n \times n$$ bằng $$0$$ hay $$n \vdots 40$$ hoặc $$n \vdots 49$$.
Gọi $$a$$ là số bảng $$40 \times 40$$ và $$b$$ là số bảng $$49 \times 49$$. Khi đó, ta có

$$40^2 a + 49^2 b = n^2.$$

- Nếu $$n \vdots 40$$ thì ta có $$b \vdots 40^2 \Rightarrow b \ge 40^2$$, suy ra

  $$n^2 \ge 40^2 (a + 49^2) > 40^2 \cdot 49^2 \Rightarrow n \ge 40 \cdot 50 = 2000$$

  (do $$n \vdots 40$$).

- Nếu $$n \vdots 49$$ thì ta có

  $$a \vdots 49^2 \Rightarrow a \ge 49^2 \Rightarrow n > 40 \cdot 49 \Rightarrow n \ge 41 \cdot 49 = 2009.$$

Ta chỉ ra cách ghép bảng $$2000 \times 2000$$ bởi các quân cờ $$40 \times 40$$ và $$49 \times 49$$:
Ghép bảng $$1960 \times 1960$$ bởi $$40^2$$ bảng $$49 \times 49$$ và phần còn lại bởi các bảng $$40 \times 40$$.
Vậy $$n_{\min} = 2000$$. $$\square$$

**Bài toán 7.** *Một hình chữ nhật $$9 \times 7$$ được phủ bởi cả hai loại gạch như hình bên dưới: chữ $$L$$ và hình vuông.*

![Gạch chữ L và gạch hình vuông 2x2](/public/epsilon/so-22/figures/fig12-14.svg)

*Tìm tất cả các giá trị có thể có của số lượng các viên gạch hình vuông đã được dùng.*

**Lời giải.** Gọi $$x$$ là số viên gạch chữ $$L$$ và $$y$$ là số viên gạch hình vuông $$2 \times 2$$. Ta tô màu đen các ô vuông giao của hàng lẻ và cột lẻ. Ta có $$20$$ ô vuông được tô màu.

![Tô màu 20 ô giao của hàng lẻ và cột lẻ trên bảng 9x7](/public/epsilon/so-22/figures/fig12-15.svg)

Rõ ràng mỗi viên gạch sẽ chứa không quá một ô tô màu đen. Suy ra $$x + y \ge 20$$.
Ngoài ra ta cũng có: $$3x + 4y = 63$$.
Từ đó suy ra $$y \le 3$$ và $$y$$ chia hết cho $$3$$, dựa theo điều kiện thứ hai.
Suy ra $$y = 3$$. Dưới đây là một cách lát thỏa mãn điều kiện đó.

![Một cách lát bảng 9x7 bằng 3 hình vuông 2x2 và 17 chữ L](/public/epsilon/so-22/figures/fig12-16.svg)

$$\square$$

**Bài toán 8.** *Bảng $$(2n + 1) \times (2n + 1)$$ được lát bởi các hình vuông $$2 \times 2$$ và $$1 \times 1$$. Hỏi số nhỏ nhất các hình vuông $$1 \times 1$$ được dùng để lát là bao nhiêu?*

**Lời giải.** Gọi $$m, k$$ là số hình vuông $$2 \times 2$$ và $$1 \times 1$$ được dùng để lát. Vì bảng $$(2n + 1) \times (2n + 1)$$ có diện tích bằng $$(2n + 1)^2$$, nên ta có

$$4m + k = (2n + 1)^2.$$

Ta tô màu đỏ các ô $$(2i; 2j)$$ với $$i, j = \overline{1, n}$$. Khi đó mỗi hình vuông $$2 \times 2$$ chứa đúng một ô tô màu. Do đó $$m \le n^2$$. Suy ra

$$k = (2n + 1)^2 - 4m \ge (2n + 1)^2 - 4m^2 = 4n + 1.$$

Giờ ta lát hình vuông $$2n \times 2n$$ bởi $$n^2$$ hình vuông $$2 \times 2$$. Số ô vuông còn lại đúng bằng

$$(2n + 1) + 2n = 4n + 1$$

và ta dùng $$4n + 1$$ hình vuông $$1 \times 1$$ để lát các ô này. $$\square$$

**Bài toán 9.** *Gọi $$(H)$$ là bảng $$2^n \times 2^n$$ bỏ đi một ô vuông bất kì. Chứng minh rằng ta có thể phủ $$(H)$$ bởi:*

1. *các $$L$$–mino $$3$$ ô vuông.*
2. *các mino $$1 \times 3$$ và không quá $$n$$ quân cờ $$L$$–mino.*

**Lời giải.**

1. Ta chứng minh bài toán bằng quy nạp.
   - Với $$n = 1$$ ta thấy bài toán hiển nhiên đúng.
   - Giả sử bài toán đúng với bảng $$2^k \times 2^k$$ với $$k = 1, \ldots, n - 1$$. Xét bảng $$2^n \times 2^n$$, ta chia bảng này thành $$4$$ bảng ô vuông $$2^{n-1} \times 2^{n-1}$$. Khi đó có một trong bốn hình vuông này có một ô vuông đơn vị bị xóa, theo giả thiết quy nạp ta có thể lát hình vuông này bởi các quân Domino $$L$$. Ba hình vuông còn lại, ta sẽ lát một quân Domino $$L$$ ở tâm của hình vuông ban đầu, sao cho mỗi ô vuông đơn vị của quân Domino $$L$$ nằm trong một hình vuông $$2^{n-1} \times 2^{n-1}$$. Theo giả thiết quy nạp ta có thể lát các hình vuông này bằng quân Domino.

   ![Chia bảng 2^n x 2^n thành 4 phần và đặt quân L ở tâm](/public/epsilon/so-22/figures/fig12-17.svg)

2. Trước hết ta chứng minh các bổ đề sau:

   **Nhận xét 1.** *Mọi hình chữ nhật có kích thước một cạnh chia hết cho $$3$$ thì lát được bởi các viên đá hình đô-mi-nô $$1 \times 3$$.*

   Bổ đề này là hiển nhiên.

   **Nhận xét 2.** *Mọi hình $$L$$ được tạo bởi ba hình vuông kích thước $$2^n \times 2^n$$ đều lát được bởi một số viên đá hình đô-mi-nô và $$1$$ quân cờ $$L$$.*

   **Chứng minh:**
   Kết luận hiển nhiên đúng khi $$n = 1$$.
   Giả sử kết luận đúng cho $$n = k - 1$$ thì ta chia một hình $$L$$ tạo bởi $$3$$ hình vuông kích thước $$2^k \times 2^k$$ thành các hình chữ nhật có một cạnh chia hết cho $$3$$ và một hình $$L$$ tạo bởi $$3$$ hình vuông kích thước $$2^{k-1} \times 2^{k-1}$$ (như trong hình 1).

   ![Chia hình L kích thước 2^k thành các hình chữ nhật và hình L nhỏ hơn](/public/epsilon/so-22/figures/fig12-18.svg)

   Dễ thấy các hình chữ nhật thu được đều có độ dài một cạnh chia hết cho $$3$$ nên chúng được lát bởi các mino $$1 \times 3$$ theo Bổ đề 1.
   Hình $$L$$ gồm $$3$$ ô vuông $$2^{k-1} \times 2^{k-1}$$ theo giả thiết quy nạp lát được bởi các mino $$1 \times 3$$ và một mino $$L$$. Trở lại bài toán.
   Với $$n = 1$$ thì bài toán hiển nhiên đúng.
   Giả sử kết luận của bài toán đúng với $$n = k - 1 \ge 1$$. Xét một hình vuông kích thước $$2^k \times 2^k$$ ô vuông. Chia hình vuông này thành $$4$$ hình vuông bằng nhau thì ô trống sẽ rơi vào một trong $$4$$ hình vuông này, chẳng hạn rơi vào góc phần tư thứ nhất (hình 2). Theo giả thiết quy nạp thì cần không quá $$k - 1$$ mino $$L$$ để lát hình vuông ở góc phần tư thứ nhất. Để lát hình $$L$$ gồm $$3$$ hình vuông kích thước $$2^{k-1} \times 2^{k-1}$$, thì theo Bổ đề 2 ta cần một mino $$L$$. Do đó, ta cần không quá $$(k - 1) + 1 = k$$ mino $$L$$ để lát căn phòng kích thước $$2^k \times 2^k$$.
   Vậy bài toán được chứng minh. $$\square$$

**Bài toán 10.** *Cho bảng ô vuông $$(2n + 1) \times (2n + 1)$$ với $$n \ge 3$$, ta điền vào các ô vuông đơn vị của bảng các số $$0, 1$$ xen kẽ nhau. Biết bốn ô vuông ở bốn góc của bảng đều được điền số $$1$$. Tìm số $$k$$ nhỏ nhất các hình chữ $$L$$ (hình vuông $$2 \times 2$$ bỏ đi một ô vuông bất kỳ) sao cho có thể phủ tất cả các ô vuông chứa số $$1$$ bởi $$k$$ hình chữ $$L$$ không chồng lên nhau.*

**Lời giải.** Ta sẽ chứng minh bằng quy nạp số hình chữ $$L$$ ít nhất cần dùng là $$(n + 1)^2$$.
Thật vậy, với bảng $$(2n + 1) \times (2n + 1)$$ ô vuông ta xét các ô vuông vị trí $$(i, j)$$ với $$i, j$$ lẻ. Rõ ràng các ô đó chứa số $$1$$ và mỗi hình chữ $$L$$ chỉ chứa được một ô.
Mặt khác số các ô vuông vị trí $$(i, j)$$ với $$i, j$$ lẻ là $$(n + 1)^2$$. Vì vậy số hình chữ $$L$$ cần dùng tối thiểu là $$(n + 1)^2$$.
Ta sẽ chứng minh có thể dùng $$(n + 1)^2$$ để phủ được theo yêu cầu của bài toán.
Khi $$n = 3$$ ta dễ thấy phủ được bảng ô vuông $$7 \times 7$$ bằng $$16$$ hình chữ $$L$$.
Cách vẽ như ở bảng bên dưới (thể hiện $$8$$ hình chữ $$L$$ ở phần trên, phần còn dưới làm tương tự bằng cách lấy đối xứng qua ô ở vị trí $$(4; 4)$$).

![Phủ bảng 7x7 bằng 16 hình chữ L](/public/epsilon/so-22/figures/fig12-19.svg)

Giả sử với bảng $$(2n + 1) \times (2n + 1)$$ có thể phủ được bởi $$(n + 1)^2$$ hình chữ $$L$$ thỏa mãn. Xét bảng $$(2n + 3) \times (2n + 3)$$, chia bảng này thành $$4$$ bảng con đó là

$$(2n + 1) \times (2n + 1);\quad 2 \times 2;\quad 2 \times (2n + 1);\quad (2n + 1) \times 2.$$

Ta thấy mỗi bảng $$(2n + 1) \times 2$$ và $$2 \times (2n + 1)$$ có thể phủ được bằng $$n + 1$$ hình chữ $$L$$, cụ thể như sau:
Đối với hình $$2 \times (2n + 1)$$ chia làm $$2$$ phần gồm $$1$$ hình $$2 \times 3$$ và $$(n - 1)$$ hình $$2 \times 2$$. Hình $$2 \times 3$$ phủ bởi $$2$$ hình chữ $$L$$; mỗi hình $$2 \times 2$$ phủ bởi $$1$$ hình chữ $$L$$, như vậy có $$n + 1$$ hình chữ $$L$$ phủ hết các chữ số $$1$$ của hình $$2 \times (2n + 1)$$. Tương tự cho hình $$(2n + 1) \times 2$$.
Bảng $$2 \times 2$$ có thể phủ được bằng một hình chữ $$L$$.
Do đó theo giả thiết quy nạp thì số hình chữ $$L$$ có thể dùng để phủ là

$$(n + 1)^2 + 2(n + 1) + 1 = (n + 2)^2.$$

Do đó ta có điều phải chứng minh.
Kết luận $$k = (n + 1)^2$$. $$\square$$

## Bài tập

**Bài 1 (VMO 1992).** Cho bảng $$1991 \times 1992$$. Kí hiệu $$(m, n)$$ là ô vuông nằm ở giao của hàng thứ $$m$$ và cột thứ $$n$$. Tô màu các ô vuông của bảng theo quy tắc sau: Lần thứ nhất tô $$3$$ ô $$(r, s)$$, $$(r + 1, s + 1)$$, $$(r + 2, s + 1)$$, $$1 \le r \le 1989$$, $$1 \le s \le 1990$$. Từ lần thứ hai, mỗi lần tô đúng $$3$$ ô chưa có màu nằm cạnh nhau trong cùng một hàng hoặc cùng một cột. Hỏi bằng cách đó có thể tô màu được tất cả các ô của bảng hay không?

**Bài 2.** Xét bảng ô vuông kích thước $$5 \times n$$, $$n \in \mathbb{N}^*$$ (bảng gồm $$5$$ hàng và $$n$$ cột). Hỏi với $$n$$ nào thì có thể lát được bảng bởi các viên gạch có dạng như hình bên dưới (hình có thể xoay theo hướng bất kì).

![Viên gạch 5 ô vuông cho Bài 2](/public/epsilon/so-22/figures/fig12-20.svg)

**Bài 3.** Bàn cờ $$2020 \times 2022$$ bị mất đi $$2$$ ô ở $$2$$ góc đối diện. Hỏi có thể phủ kín phần còn lại của bàn cờ bởi các domino $$1 \times 2$$ được hay không?

**Bài 4.** Cho bảng ô vuông $$2023 \times 2023$$. Hỏi có thể phủ kín bảng bởi các quân cờ $$2 \times 2$$ và $$3 \times 3$$.

**Bài 5.** Gọi hình chữ nhật $$2 \times 3$$ (hoặc $$3 \times 2$$) bị cắt bỏ một ô vuông $$1 \times 1$$ ở góc được gọi là hình chữ nhật khuyết đơn (Hình 1). Hình chữ nhật $$2 \times 3$$ (hoặc $$3 \times 2$$) bị cắt bỏ hai hình vuông $$1 \times 1$$ nằm ở hai góc đối diện là hình chữ nhật khuyết kép (Hình 2). Người ta ghép một số hình vuông $$2 \times 2$$, một số hình chữ nhật khuyết đơn và một số hình chữ nhật khuyết kép sao cho không có hai hình nào chờm lên nhau để tạo thành một hình chữ nhật kích thước $$1993 \times 2000$$. Gọi $$s$$ là tổng số hình vuông $$2 \times 2$$ và hình chữ nhật khuyết kép trong mỗi cách ghép nói trên. Chứng minh rằng $$s \le 994000$$.

![Hình chữ nhật khuyết đơn và khuyết kép](/public/epsilon/so-22/figures/fig12-21.svg)

**Bài 6.** Cho tam giác đều cạnh $$n$$ được chia thành các tam giác đều có cạnh bằng $$1$$ bởi cách đường thẳng song song với cạnh. Người ta phủ kín tam giác đều bởi các hình được ghép từ $$6$$ tam giác đều như hình bên sao cho các hình không chờm lên nhau (có thể xoay hoặc lật các hình này).

![Hình ghép từ 6 tam giác đều](/public/epsilon/so-22/figures/fig12-22.svg)

Hãy xác định các giá trị của $$n$$ để có thể thực hiện được điều đó?

**Bài 7.** Ta định nghĩa viên gạch hình móc câu là hình gồm $$6$$ ô vuông đơn vị như vẽ bên, hoặc hình nhận được do lật hình đó (sang trái, sang phải, lên trên, xuống dưới) hoặc hình nhận được do xoay hình đó đi một góc.

![Viên gạch hình móc câu 6 ô vuông](/public/epsilon/so-22/figures/fig12-23.svg)

Hãy xác định tất cả các hình chữ nhật $$m \times n$$, trong đó $$m, n$$ là các số nguyên dương sao cho có thể lát hình chữ nhật đó bằng các viên gạch hình móc câu?

**Bài 8.** Cho $$m, n$$ là hai số nguyên dương $$m < n$$. Xét bảng ô vuông $$n \times n$$ bỏ đi bảng ô vuông $$m \times m$$ ở góc cùng bên trái. Tìm các cặp $$(n, m)$$ sao cho ta có thể phủ bảng bởi các quân cờ $$1 \times 3$$.

**Bài 9 (Romania TST 2000).** Tìm tất cả các cặp số nguyên dương $$(m, n)$$, sao cho bảng $$m \times n$$ có thể lát được bởi các quân hình chữ $$L$$ như hình bên (cùng với các hình tạo bởi bằng cách quay đi một góc tùy ý).

![Quân hình chữ L 4 ô vuông](/public/epsilon/so-22/figures/fig12-24.svg)

**Bài 10 (VMO 2006).** Xét bảng ô vuông $$m \times n$$ ($$m, n \ge 4$$). Thực hiện trò chơi sau: mỗi lần đặt $$4$$ viên bi vào $$4$$ ô của bảng (mỗi ô một viên) mà $$4$$ ô đó tạo thành một trong các hình dưới đây.

![Bốn hình 4 ô vuông cho Bài 10](/public/epsilon/so-22/figures/fig12-25.svg)

Hỏi sau một số lần thực hiện có thể nhận được bảng mà số bi ở mỗi ô bằng nhau được hay không nếu:

1. $$m = 2004, n = 2006$$,
2. $$m = 2005, n = 2006$$.

**Bài 11.** Một bảng $$8 \times 8$$ được bao phủ bởi $$21$$ viên gạch $$1 \times 3$$ và một hình vuông đơn vị. Tìm tất cả các vị trí có thể có của hình vuông đơn vị.

**Bài 12.** Cho $$n$$ là số nguyên dương. Chứng minh rằng số cách phủ bảng $$2n \times 2n$$ bởi các hình chữ nhật $$1 \times 2$$ ít hơn số cách phủ bảng $$3n \times 3n$$ bởi các hình chữ nhật $$1 \times 3$$.
