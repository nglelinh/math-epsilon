---
layout: epsilon_article
issue_slug: "so-25"
slug: "04-ve-bai-5-vmo-2025"
section: "Toán học & Olympic"
title: "Về bài 5 VMO 2025"
author: "Vũ Hồng Sơn, Bùi Hoàng Nam"
pages: "46–63"
year: 2025
lang: vi
permalink: /epsilon/so-25/ve-bai-5-vmo-2025/
---

*Vũ Hồng Sơn (Trường THPT Chuyên Hùng Vương, Phú Thọ) & Bùi Hoàng Nam (Trường THPT Chuyên Trần Phú, Hải Phòng)*

**Giới thiệu.** Trong bài viết này, chúng ta cùng nhau trao đổi một số ý tưởng và mở rộng về bài 5 trong kỳ thi học sinh giỏi Toán quốc gia Việt Nam (VMO) năm học 2024–2025. Lưu ý rằng bài viết không được viết theo cấu trúc thông thường, mà sẽ trình bày theo suy nghĩ của người viết: *Tớ đã giải bài toán đó như thế nào?* Nếu bạn đọc là học sinh, có thể hình dung cùng chúng mình dạo chơi qua các bài toán, từ đó phần nào thêm yêu thích tổ hợp cũng như nâng cao tư duy logic.

## 1. Mở đầu

**Bài toán 1 (Bài 5 - VMO 2025).** Cho một bảng ô vuông $$3k \times 3k$$ ($$k$$ là số nguyên dương), các ô của bảng được đánh tọa độ theo cột và hàng: ô $$(i, j)$$ nằm trên cột thứ $$i$$ từ trái qua phải và trên hàng thứ $$j$$ từ dưới lên trên. Người ta muốn đặt $$4k$$ viên bi vào các ô của bảng, mỗi ô có không quá một viên, thỏa mãn đồng thời hai điều kiện sau:

- Mỗi hàng và mỗi cột đều có ít nhất một viên bi;
- Mỗi viên bi nằm cùng hàng hoặc cùng cột với ít nhất một viên bi khác.

(a) Xét $$k = 1$$. Có bao nhiêu cách đặt $$4$$ viên bi vào bảng thỏa mãn các điều kiện trên? (Hai cách đặt bi được coi là khác nhau nếu có một ô $$(i, j)$$ có bi trong một cách đặt nhưng không có bi trong cách còn lại.)

(b) Xét $$k \ge 1$$ tổng quát. Xác định số tự nhiên $$N$$ lớn nhất sao cho với mỗi cách đánh dấu $$N$$ ô phân biệt trên bảng, luôn tồn tại một cách đặt $$4k$$ viên bi thỏa mãn các điều kiện trên mà không có viên bi nào đặt ở một trong $$N$$ ô đã được đánh dấu.

Theo ý kiến chủ quan của chúng mình, bài 1 là một bài toán rất phù hợp với kỳ thi HSG Quốc Gia năm nay. Nó nằm ở mức phân loại giải ba, giải nhì, có tác dụng động viên các bạn học tổ hợp chứ không làm nhiều bạn học sinh khiếp sợ tổ hợp.

## 2. Suy nghĩ tìm lời giải

Đầu tiên, để thuận tiện cho việc trình bày, cũng như các bài toán mở rộng sau này, ta sẽ tóm tắt yêu cầu bài 1 thành một **Giả thiết P** như sau:

**Giả thiết P:** Xếp viên bi vào bảng ô vuông thỏa mãn:

- **(P1)** Mỗi ô vuông đơn vị có tối đa **một** viên bi.
- **(P2)** Mỗi hàng, mỗi cột đều có ít nhất **một** viên bi.
- **(P3)** Mỗi viên bi cùng hàng hoặc cùng cột với ít nhất **một** viên bi khác.

**Bài 1a.** Có bao nhiêu cách xếp $$4$$ viên bi vào bảng $$3 \times 3$$ thỏa mãn Giả thiết P.

*Nhận xét:* Đây có thể coi như một ý cho điểm, khi yêu cầu thực sự quá đơn giản với cấu hình rất nhỏ: xếp $$4$$ bi cho bảng $$3 \times 3$$. Tuy nhiên, nếu chỉ thuần túy liệt kê, bạn sẽ không thể có điểm tối đa (không chứng minh đó là tất cả cách xếp bi thỏa mãn). Với bài toán này, đầu tiên ta cần nghiên cứu một cách xếp bi thỏa mãn, sau đó suy nghĩ xem tất cả các cách xếp bi thỏa mãn sẽ phải có cấu trúc ra sao. Dưới đây chúng tôi xin giới thiệu 3 cách tiếp cận.

**Lời giải.**

**Cách 1.** Ví dụ một cách xếp thỏa mãn:

![Ví dụ một cách xếp 4 viên bi vào bảng 3x3](/public/epsilon/so-25/figures/fig04-1.svg)

Theo nguyên lý Dirichlet, xếp $$4$$ bi lên bảng $$3 \times 3$$ sẽ tồn tại một hàng có ít nhất $$2$$ viên bi. Từ giả thiết **(P2)**, ta suy ra $$2$$ hàng còn lại cũng phải có ít nhất $$1$$ bi. Do đó, $$4$$ bi phải xếp với cấu trúc là một hàng $$2$$ bi và $$2$$ hàng còn lại, mỗi hàng đúng $$1$$ bi. Lập luận tương tự với cột, kết hợp với **(P3)**, ta suy ra $$2$$ hàng có đúng $$1$$ bi thì bi phải cùng cột, và lệch cột với bi của hàng $$2$$ bi.

- Chọn hàng có $$2$$ viên bi: **$$3$$ cách**.
- Chọn $$2$$ ô vuông đơn vị chứa $$2$$ viên bi của hàng vừa chọn có $$C_3^2 = 3$$ **cách**.
- Hai bi ở hai hàng còn lại theo lập luận trên, bắt buộc phải cùng cột và ở cột không chứa viên bi của hàng $$2$$ bi, nên có đúng **$$1$$ cách** xếp.

Theo quy tắc nhân có $$3 \cdot 3 = 9$$ cách xếp bi thỏa mãn.

**Cách 2.** Xếp $$4$$ viên bi lên bảng $$3 \times 3$$ thỏa mãn Giả thiết P thì $$4$$ viên bi buộc phải có $$2$$ viên bi cùng hàng, $$2$$ viên bi cùng cột và giao của hàng và cột đó là ô không chứa viên bi nào. Như vậy, số cách xếp bi vào bảng sẽ chính là số cách chọn ra ô giao của hàng và cột trong lập luận trên (có $$3 \cdot 3 = 9$$ cách).

**Cách 3.** Ta quan sát các trường hợp theo từng hàng.

![Cách xếp bi theo từng hàng trên bảng 3x3](/public/epsilon/so-25/figures/fig04-2.svg)

1. **Trường hợp 1.** Hàng 1 có đúng $$1$$ viên bi. Lưu ý có $$3$$ cách xếp bi ở hàng 1 này.
   - (a) **Trường hợp 1.1.** Hàng 2 có $$1$$ viên bi thì hàng 3 phải có $$2$$ viên bi. Trường hợp này xếp bi ở hàng 2 và hàng 3 có đúng **$$1$$ cách**.
   - (b) **Trường hợp 1.2.** Hàng 2 có $$2$$ viên bi thì hàng 3 phải có $$1$$ viên bi. Trường hợp này xếp bi ở hàng 2 và hàng 3 có đúng **$$1$$ cách**.

   Như vậy, **Trường hợp 1** này có **$$6$$ cách**.

2. **Trường hợp 2.** Hàng 1 có đúng $$2$$ viên bi, khi này Hàng 2 và Hàng 3 đều chỉ có $$1$$ viên bi. Khi đó, Hàng 1 có **$$3$$ cách** xếp, Hàng 2 và Hàng 3 có **$$1$$ cách** xếp. Như vậy, **Trường hợp 2** này có **$$3$$ cách** xếp.

Như vậy, theo quy tắc cộng, ta có $$6 + 3 = 9$$ **cách**. $$\square$$

---

**Bài 1b.** Xét bảng $$3k \times 3k$$. Tìm $$N$$ lớn nhất sao cho khi đánh dấu $$N$$ ô tùy ý (không thể xếp bi vào các ô đánh dấu) thì luôn chắc chắn có thể xếp $$4k$$ viên bi vào bảng thỏa mãn Giả thiết P.

*Suy nghĩ:* Mình viết lại giả thiết bài 5b VMO một chút, với hình dung các ô đánh dấu như một hình thức **cấm xếp bi**. Tiếp đến, với bài cực trị tổ hợp, mình cần dự đoán được 1 chiều của bài toán, nếu đảo ngược suy nghĩ: *Nếu cấm xếp bi bao nhiêu ô thì không thể xếp bi thỏa mãn?* Ta đưa ra được một dự đoán ban đầu là: nếu đánh dấu $$3k$$ ô theo cùng một cột (hoặc hàng), khi xếp bi chắc chắn sẽ vi phạm giả thiết **(P2)**. Bước tiếp theo, là thử chứng minh $$N_{\max} = 3k - 1$$, nghĩa là nếu đánh dấu $$3k - 1$$ ô, thì luôn xếp được bi thỏa mãn. Dưới đây xin gửi đến bạn đọc 2 lời giải, cách quy nạp của chúng tôi, cách còn lại của tác giả Vũ Văn Luân.

**Lời giải.** Ta sẽ chứng minh $$N_{\max} = 3k - 1$$. Nếu $$N \ge 3k$$, ta đánh dấu toàn bộ một hàng. Khi này không thể xếp bi thỏa mãn điều kiện Giả thiết P.

Bước tiếp theo, ta cần chứng minh: **Với mọi cách đánh dấu $$3k - 1$$ ô của bảng, luôn tồn tại cách xếp $$4k$$ bi thỏa mãn.**

Với $$k = 1$$. Bảng $$3 \times 3$$ đánh dấu $$2$$ ô tùy ý, khi này tồn tại một hàng và một cột không có ô nào bị đánh dấu. Xếp $$4$$ viên bi vào các hàng và cột đó (trừ ô giao nhau): thỏa mãn Giả thiết P.

Với $$k \ge 2$$, ta có 2 cách để giải quyết như sau:

**Cách 1. Sử dụng Quy nạp.** Mục tiêu của quy nạp là đẩy bài toán từ $$k$$ về $$k - 1$$:

$$\text{Bảng } 3k \times 3k \to 3(k-1) \times 3(k-1)$$

$$4k \text{ viên bi} \to 4(k-1) \text{ viên bi}$$

$$3k - 1 \text{ ô đánh dấu} \to 3k - 4 \text{ ô đánh dấu}$$

Do đó, ta **cần** xóa đi $$3$$ hàng và $$3$$ cột thỏa mãn:

1. Chứa ít nhất $$3$$ ô bị đánh dấu.
2. Bảng con $$3 \times 3$$ (giao của $$3$$ hàng và $$3$$ cột dự kiến xóa) phải chứa tối đa $$2$$ ô được đánh dấu. Điều này cần thiết để có thể xếp $$4$$ bi vào bảng con $$3 \times 3$$ thỏa mãn Giả thiết P.

Bảng con $$3(k-1) \times 3(k-1)$$ và $$4(k-1)$$ viên bi còn lại hoàn toàn là công việc của Quy nạp.

Để tìm $$3\text{ hàng} \times 3\text{ cột}$$ thỏa mãn, ta quan tâm đến $$3$$ cột ngoài cùng bên trái:

1. **Trường hợp 1.** $$3$$ cột này chứa ít nhất $$3$$ ô được đánh dấu (thỏa mãn điều kiện (1)). Khi này, ta cần tìm bảng con $$3 \times 3$$ ở $$3$$ cột này mà chứa nhiều nhất $$2$$ ô được đánh dấu (đảm bảo điều kiện (2) được thỏa mãn). Chú ý rằng $$3$$ cột có thể chia thành $$k$$ bảng con $$3 \times 3$$, bên cạnh đó chỉ có tối đa $$3k - 1$$ ô được đánh dấu, nên theo nguyên lý Dirichlet, tồn tại bảng con $$3 \times 3$$ thỏa mãn. Xong.
2. **Trường hợp 2.** $$3$$ cột này chứa nhiều nhất $$2$$ ô được đánh dấu, khi này tất cả $$k$$ bảng con $$3 \times 3$$ trên $$3$$ cột đều thỏa mãn điều kiện (2). Ta cần tìm bảng con $$3 \times 3$$ mà $$3$$ hàng tương ứng chứa ít nhất $$3$$ ô đánh dấu. Vì có tất cả $$3k - 1$$ ô đánh dấu trên bảng, nên theo nguyên lý Dirichlet, tồn tại bảng con $$3 \times 3$$ thỏa mãn. Xong.

Đến đây, coi như ta đã giải quyết xong bài toán theo cách 1.

**Hướng dẫn cách 2** *(cảm hứng từ trò chơi Sudoku - FB anh Vũ Văn Luân)*: Ta chia hình đã cho thành $$k \times k$$ bảng kích thước $$3 \times 3$$. Vì chỉ có $$3k - 1$$ ô đánh dấu nên có tối đa $$k - 1$$ bảng $$3 \times 3$$ bị đánh dấu ít nhất $$3$$ ô, ta gọi các bảng này là bảng VÔ HIỆU. Lúc này hãy để ý tới trò chơi Sudoku đơn giản với bảng $$k \times k$$, luôn có cách sắp xếp các số $$1, 2, 3, \dots, k$$ vào bảng sao cho mỗi hàng, mỗi cột có đúng $$k$$ số đó. Quay lại bảng ta đang xét, vì chỉ có tối đa $$k - 1$$ bảng VÔ HIỆU, nên chắc chắn tồn tại $$k$$ bảng không vô hiệu nào đó được đánh cùng số $$i$$. Khi đó với mỗi bảng $$3 \times 3$$ này chúng ta chỉ cần đặt $$4$$ viên bi sao cho $$4$$ viên bi đấy thỏa mãn yêu cầu đề bài cho bảng $$3 \times 3$$ đó. Như vậy ta đã đặt được $$4k$$ viên bi thỏa mãn yêu cầu đề bài. $$\square$$

---

## 3. Một bài toán liên quan

Từ trong cách 2 của bài 1b, ta tách riêng ra được một bài toán thú vị.

**Bài toán 2.** Cho bảng ô vuông $$n \times n$$, trong đó có $$n - 1$$ ô vuông đơn vị bị tô đen. Chứng minh rằng ta luôn có thể chọn ra $$n$$ ô vuông đơn vị không bị tô đen và đôi một khác hàng, khác cột.

**Lời giải.**

**Cách 1.** Điền các số tự nhiên từ $$1$$ đến $$n$$ lên bảng sao cho mỗi hàng, mỗi cột đều có đủ $$n$$ số phân biệt từ $$1$$ đến $$n$$. Cụ thể, ô $$(i; j)$$ (hàng $$i$$ cột $$j$$) điền số $$t$$ sao cho $$t \equiv i + j - 1 \pmod n$$. Cách điền số này phân loại $$n^2$$ ô vuông đơn vị thành $$n$$ nhóm, mỗi nhóm là $$n$$ ô vuông được điền số $$t$$ (với $$t = 1, 2, \dots, n$$); $$n$$ ô trong một nhóm đôi một khác hàng và khác cột. Do chỉ có $$n - 1$$ ô bị tô đen nên tồn tại một nhóm không có ô nào bị tô đen. Như vậy, nhóm $$n$$ ô vuông đó thỏa mãn yêu cầu bài toán.

**Cách 2.** Ta gọi $$\alpha$$ là một cách chọn $$n$$ ô đôi một khác hàng, khác cột và $$f(\alpha)$$ là số ô bị tô đen trong $$\alpha$$. Để chỉ ra sự tồn tại của $$\alpha$$ sao cho $$f(\alpha) = 0$$, ta sẽ chỉ ra:

$$\overline{X} = \frac{\sum_{\alpha} f(\alpha)}{n!} < 1$$

Chú ý rằng $$\alpha$$ trong tổng trên chạy trên tất cả $$n!$$ cách chọn $$n$$ ô đôi một khác hàng, khác cột. Ta sử dụng phương pháp **Đếm bằng hai cách**. Đếm $$T$$ là số cặp $$(\alpha; x)$$, trong đó $$\alpha$$ là tập $$n$$ ô vuông đơn vị đôi một khác hàng, khác cột và $$x \in \alpha$$ là một ô bị tô đen.

- **Đếm theo $$\alpha$$:** $$T = \sum_{\alpha} f(\alpha)$$.
- **Đếm theo $$x$$:** Mỗi ô vuông bị tô đen $$x$$ có $$(n - 1)!$$ bộ $$\alpha$$ chứa $$x$$ (chọn $$n - 1$$ ô đôi một khác hàng khác cột với $$x$$). Khi đó $$T = (n - 1) \cdot (n - 1)!$$.

Suy ra $$\sum_{\alpha} f(\alpha) = (n - 1) \cdot (n - 1)!$$. Thay vào công thức ban đầu ta được:

$$\overline{X} = \frac{\sum_{\alpha} f(\alpha)}{n!} = \frac{n - 1}{n} < 1$$

Vậy tồn tại $$\alpha$$ với $$f(\alpha) = 0$$. Ta có điều phải chứng minh. $$\square$$

Thực ra, **Bài toán 2** trên là một bài toán hết sức kinh điển, và cách 2 ở trên chính là viết lại từ cách làm xác suất của **Bài toán 3** dưới đây:

**Bài toán 3.** Cho đồ thị lưỡng phân $$G = (X, Y, E)$$ với $$\lvert X\rvert = \lvert Y\rvert = n$$ và $$\lvert E\rvert = n^2 - n + 1$$. Chứng minh rằng $$G$$ có một ghép cặp hoàn hảo, hay nói cách khác, có thể chọn ra $$n$$ cạnh trong $$G$$ đôi một không có đầu mút chung.

**Lời giải.** Ta xét bài toán xác suất sau:
- Bước 1: Chọn ngẫu nhiên $$1$$ đỉnh $$x_1$$ trong $$X$$, sau đó chọn ngẫu nhiên $$1$$ đỉnh $$y_1$$ trong $$Y$$ rồi ghép $$2$$ đỉnh này thành 1 cặp.
- Bước 2: Chọn ngẫu nhiên $$1$$ đỉnh $$x_2$$ trong số các đỉnh còn lại của $$X$$ (ngoại trừ $$x_1$$) và chọn ngẫu nhiên một đỉnh $$y_2$$ trong các đỉnh còn lại của $$Y$$ (ngoại trừ $$y_1$$) rồi ghép $$2$$ đỉnh này thành 1 cặp.
- ...

Cứ thực hiện liên tiếp các bước như vậy cho đến khi thu được $$n$$ cặp đỉnh giữa $$2$$ bên $$X$$ và $$Y$$. Khi này gọi $$Z$$ là số các cặp $$2$$ đỉnh là $$2$$ đầu mút của một cạnh trong $$E$$. Ký hiệu $$Z_k$$ là biến ngẫu nhiên nhận giá trị $$1$$ nếu ở bước thứ $$k$$ ta thu được một cạnh trong $$E$$ và nhận giá trị $$0$$ trong trường hợp còn lại. Khi này $$Z = Z_1 + Z_2 + \dots + Z_n$$.

Với cách chọn ngẫu nhiên các cặp đỉnh như trên, xác suất để cặp $$2$$ đỉnh $$(x, y)$$ bất kỳ với $$x \in X, y \in Y$$ được chọn ở bước thứ $$k$$ đều bằng $$\frac{1}{n^2}$$ với mọi $$x, y$$ và mọi $$k$$. Do đó:

$$P(Z_k = 1) = \frac{n^2 - n + 1}{n^2}$$

Suy ra

$$E(Z) = \frac{n^2 - n + 1}{n} = n - 1 + \frac{1}{n}$$

Lưu ý rằng biến ngẫu nhiên $$Z$$ nhận giá trị nguyên, do đó tồn tại một trường hợp $$Z = n$$, tức là có $$n$$ cặp đỉnh thuộc $$E$$. Ta có điều phải chứng minh. $$\square$$

---

## 4. Một số mở rộng

**Bài toán 4.** Có bao nhiêu cách xếp $$5$$ bi lên bảng $$3 \times 3$$ thỏa mãn Giả thiết P?

**Lời giải.** Dễ thấy số bi của các hàng chỉ có thể là $$(3; 1; 1)$$ hoặc $$(2; 2; 1)$$.

![Hai trường hợp xếp 5 bi lên bảng 3x3](/public/epsilon/so-25/figures/fig04-3.svg)

- **Trường hợp 1.** $$(3; 1; 1) \to 27$$ cách.
- **Trường hợp 2.** $$(2; 2; 1) \to 54$$ cách.

Như vậy, theo quy tắc cộng, ta có $$27 + 54 = 81$$ **cách** xếp. $$\square$$

---

**Bài toán 5 (Vũ Hồng Sơn).** Cho bảng vuông $$n \times n$$. Tìm $$m$$ nhỏ nhất sao cho ta có thể xếp $$m$$ viên bi lên bảng vuông $$n \times n$$ thỏa mãn Giả thiết P.

**Lời giải.** Gọi $$x_1, x_2, \dots, x_n$$ là số bi xếp ở hàng tương ứng và $$y_1, y_2, \dots, y_n$$ là số bi xếp ở cột tương ứng. Ta có $$x_1 + x_2 + \dots + x_n = y_1 + y_2 + \dots + y_n = m$$.

Ta phân loại các **Hàng** thành 2 loại:
- Loại 1 (**$$A$$**): Hàng có $$1$$ viên bi ($$x_i = 1$$).
- Loại 2 (**$$B$$**): Hàng có ít nhất $$2$$ viên bi ($$x_j \ge 2$$).

Ta phân loại các **Cột** thành 2 loại:
- Loại 1 (**$$C$$**): Cột có $$1$$ viên bi ($$y_i = 1$$).
- Loại 2 (**$$D$$**): Cột có ít nhất $$2$$ viên bi ($$y_j \ge 2$$).

Hiển nhiên $$A + B = C + D = n$$.

![Phân loại hàng loại 1 và cột loại 2](/public/epsilon/so-25/figures/fig04-4.svg)

Ta có một chú ý quan trọng là bi thuộc hàng loại 1 phải cùng cột với ít nhất một bi khác (giả thiết **(P3)**), do đó, bi thuộc hàng loại 1 phải nằm trong nhóm bi của cột loại 2. Suy ra:

$$\text{Số bi trong nhóm hàng loại 1 } (= A) \le \text{Số bi trong nhóm cột loại 2 } (= m - C)$$

Tức là $$A \le m - C \Rightarrow A + C \le m$$.

Ta có:

$$x_1 + x_2 + \dots + x_n = m \Rightarrow A + 2B \le m$$

$$y_1 + y_2 + \dots + y_n = m \Rightarrow C + 2D \le m$$

Cộng lại suy ra $$2(A + B + C + D) \le 3m$$ hay là $$4n \le 3m$$. Dẫn đến $$m \ge \frac{4n}{3}$$, mà $$m \in \mathbb{Z}^+$$ nên $$m \ge \left\lceil \frac{4n}{3} \right\rceil$$.

Đẳng thức xảy ra khi:
- $$n = 3k \to m = 4k$$ (tương tự bài 1b).
- **Trường hợp 1.** $$n = 3k + 1$$ và $$m = 4k + 2$$.
- **Trường hợp 2.** $$n = 3k + 2$$ và $$m = 4k + 3$$.

![Minh họa cách xếp đạt đẳng thức cho n = 3k+1 và n = 3k+2](/public/epsilon/so-25/figures/fig04-5.svg)

Hoàn tất bài toán. $$\square$$

---

**Bài toán 6 (Vũ Hồng Sơn).** Cho bảng vuông $$3k \times 3k$$. Tìm $$N$$ lớn nhất sao cho mọi cách đánh dấu $$N$$ ô vuông đơn vị của bảng mà không có toàn bộ một hàng hay cột bị đánh dấu, luôn tồn tại cách xếp $$4k$$ viên bi thỏa mãn Giả thiết P và không có viên bi nào xếp vào ô được đánh dấu.

*Nhận xét:* Bài toán trở nên thú vị hơn rất nhiều, mặc dù $$N_{\max} = 6k - 3$$ cũng vẫn khá dễ đoán, đổi lại là chứng minh chiều ngược không còn đơn giản như bài 1b nữa. Vì lời giải tương đối dài và phức tạp, chúng mình chỉ trình bày vắn tắt, kết hợp với hình minh họa của Bùi Hoàng Nam.

**Lời giải.** Dự đoán $$N_{\max} = 6k - 3$$.

Nếu $$N \ge 6k - 2$$: Không thỏa mãn vì khi ta đánh dấu $$6k - 2$$ ô (các ô màu tím ở hình dưới) thì ô màu đỏ ở góc sẽ không được đặt bi do nó không cùng hàng hoặc cùng cột với bất kỳ ô nào khác.

![Cấu hình đánh dấu 6k-2 ô không thỏa mãn](/public/epsilon/so-25/figures/fig04-6.svg)

Tiếp theo, ta sẽ chứng minh $$N = 6k - 3$$ thỏa mãn bằng quy nạp.

Với $$k = 1$$ thì $$N = 3$$. Ta sẽ chứng minh khi ta đánh dấu $$3$$ ô của bảng $$3 \times 3$$ thì luôn có cách xếp $$4$$ bi thỏa mãn Giả thiết P. Gọi $$3$$ ô được đánh dấu là $$a, b, c$$.

![Các trường hợp cơ sở k = 1 trên bảng 3x3](/public/epsilon/so-25/figures/fig04-7.svg)

- **Trường hợp 1.** $$a, b, c$$ đôi một khác hàng, khác cột. Ta xếp $$4$$ viên bi vào $$4$$ ô cùng hàng và cùng cột với $$a$$.
- **Trường hợp 2.** Trong $$3$$ ô $$a, b, c$$ có hai ô cùng hàng hoặc cùng cột. Không mất tính tổng quát, giả sử $$a$$ và $$b$$ cùng hàng và $$c$$ khác hàng với $$a, b$$.
  - **Trường hợp 2.1.** $$c$$ khác cột với $$2$$ cột chứa $$a, b$$. Khi đó, ta xếp bi vào $$4$$ ô cùng hàng, cùng cột với $$c$$.
  - **Trường hợp 2.2.** $$c$$ cùng cột với $$a$$ hoặc $$b$$. Giả sử $$c$$ cùng cột với $$b$$. Tới đây, ta tráo hàng hoặc cột để $$a, b, c$$ cùng nằm trong 1 hình chữ nhật $$2 \times 2$$, thì ta chỉ cần xếp bi như hình vẽ trên.

Với $$k \ge 2$$, với bảng $$3k \times 3k$$ và $$6k - 3$$ ô bị đánh dấu, để thực hiện được quy nạp, ta cần chọn ra $$3$$ hàng và $$3$$ cột:
1. Chứa ít nhất $$6$$ ô bị đánh dấu.
2. Giao của $$3$$ hàng và $$3$$ cột xếp được $$4$$ bi thỏa mãn Giả thiết P.
3. Bảng còn lại sau khi xóa $$3$$ hàng $$3$$ cột không có toàn bộ hàng hay cột bị đánh dấu.

**Bổ đề.** Gọi $$a_1, a_2, a_3, \dots, a_{3k}$$ ($$k \ge 2$$) là số ô bị đánh dấu ở mỗi hàng. Giả sử rằng $$a_1 \ge a_2 \ge a_3 \ge \dots \ge a_{3k}$$ và $$a_1 + a_2 + \dots + a_{3k} = 6k - 3$$. Chứng minh rằng:

$$a_1 + a_2 + a_3 \ge 6$$

*Chứng minh bổ đề:* Giả sử phản chứng rằng $$a_1 + a_2 + a_3 \le 5$$. Khi đó $$5 \ge a_1 + a_2 + a_3 \ge 3a_3 \Rightarrow a_3 \le 1$$, suy ra $$a_1 + a_2 + \dots + a_{3k} \le a_1 + a_2 + (3k - 2)$$, dẫn tới:

$$a_1 + a_2 \ge (6k - 3) - (3k - 2) = 3k - 1 \quad (*)$$

- Với $$k \ge 3$$ thì $$(*)$$ mâu thuẫn (vì $$a_1 + a_2 \le 5 < 3k - 1$$).
- Với $$k = 2$$ thì $$a_1 + a_2 \ge 5 \Rightarrow a_3 \le 0 \Rightarrow$$ mâu thuẫn vì $$6k-3 = 9$$ ô nhưng tổng ở $$2$$ hàng đầu tối đa chỉ là $$2(6) = 12$$? Khoan, với $$k=2$$ thì mỗi hàng có $$6$$ ô, nếu $$a_3=0$$ thì tất cả $$9$$ ô nằm ở $$2$$ hàng đầu, suy ra $$a_1+a_2=9 > 5$$, mâu thuẫn giả sử phản chứng $$a_1+a_2+a_3 \le 5$$. Bổ đề được chứng minh xong. $$\square$$

Quay trở lại bài toán: Vì các hàng, các cột trong bảng là bình đẳng, ta có thể tráo hàng, tráo cột mà không ảnh hưởng đến bài toán. Trước hết ta tráo các hàng có số ô đánh dấu giảm dần từ trên xuống, và giả sử số ô đánh dấu nhiều nhất trên một cột không vượt quá số ô đánh dấu nhiều nhất trên một hàng. Ta xét vắn tắt các trường hợp:

- **Trường hợp 1.** Có 1 hàng có $$3k - 1$$ ô bị đánh dấu (còn đúng 1 ô trống ở cột 1). Khi này trên cột 1 phải có tối thiểu 2 ô trống khác để xếp 2 bi.
  - **Trường hợp 1.1.** Trên cột 1 có ít nhất 1 ô bị đánh dấu. Ta xếp 2 bi trên cột 1 và 2 bi trên một hàng sao cho 3 hàng 3 cột có ít nhất $$3k + 1$$ ô bị đánh dấu. Bảng con còn lại có không quá $$3k - 4$$ ô bị đánh dấu, đảm bảo giả thiết quy nạp.

![Minh họa Trường hợp 1.1](/public/epsilon/so-25/figures/fig04-8.svg)

  - **Trường hợp 1.2.** Trên cột 1 không có ô nào bị đánh dấu. Ta cũng xếp 4 bi để 3 hàng 3 cột chứa ít nhất $$3k + 1$$ ô bị đánh dấu.
- **Trường hợp 2.** Hàng có nhiều ô đánh dấu nhất có $$3k - 2$$ ô bị đánh dấu.
  - **Trường hợp 2.1.** Hàng 2 từ trên xuống cũng có $$3k - 2$$ ô bị đánh dấu. Khi đó có tổng cộng $$6k - 4$$ ô ở 2 hàng đầu, chỉ còn lại 1 ô đánh dấu ở các hàng dưới, ta dễ dàng chọn 2 bi ở hàng còn lại.

![Minh họa Trường hợp 2.1](/public/epsilon/so-25/figures/fig04-9.svg)

  - **Trường hợp 2.2.** Hàng 2 từ trên xuống có số ô bị đánh dấu từ $$2$$ đến $$3k - 3$$.
- **Trường hợp 3.** Hàng trên cùng có $$3k - 3$$ ô bị đánh dấu (còn lại 3 ô trống).
  - **Trường hợp 3.1.** Hàng 2 và hàng 3 từ trên xuống ở 3 cột đầu có 1 ô trống. Xếp 4 bi như hình dưới; từ bổ đề trên ta có $$x_1 + x_2 + x_3 \ge 6$$ đảm bảo yêu cầu quy nạp.

![Minh họa Trường hợp 3.1](/public/epsilon/so-25/figures/fig04-10.svg)

  - **Trường hợp 3.2.** Hàng 2 và hàng 3 từ trên xuống ở 3 cột đầu đều bị đánh dấu cả 6 ô. Khi này trong 3 cột đầu, tính từ hàng 4 trở xuống, có một cột có ít nhất 2 ô trống; xếp 2 bi ở hàng 1 và 2 bi ở cột đó.
- **Trường hợp 4.** Hàng trên cùng có $$\le 3k - 4$$ ô bị đánh dấu (còn lại $$\ge 3$$ ô trống). Khi này sẽ xếp được 4 bi vào 3 hàng đầu của bảng, thỏa mãn.

Như vậy, trong mọi tình huống, ta luôn chọn được 3 hàng, 3 cột thỏa mãn yêu cầu quy nạp. Từ đó ta có điều phải chứng minh. $$\square$$

---

## 5. Bài tập rèn luyện

Dưới đây là một số bài tập tương tự để bạn đọc thử sức.

**Bài toán 7.** Cho bảng vuông $$3k \times 3k$$. Có bao nhiêu cách xếp $$4k$$ viên bi lên bảng thỏa mãn Giả thiết P.

**Bài toán 8.** Cho bảng vuông $$n \times n$$. Tìm $$m$$ lớn nhất sao cho khi tô đen $$m$$ ô vuông của bảng, nhưng không được tô đen toàn bộ một hàng hay một cột, luôn có thể chọn ra $$n$$ ô vuông đôi một khác hàng khác cột mà không có ô nào bị tô đen.

**Giả thiết P\*:** Xếp viên bi vào bảng ô vuông thỏa mãn:
- **(P1)** Mỗi ô vuông đơn vị có tối đa **một** viên bi.
- **(P2)** Mỗi hàng, mỗi cột đều có ít nhất **một** viên bi.
- **(P3\*)** Mỗi viên bi cùng hàng với ít nhất **một** viên bi khác **và** cùng cột với ít nhất **một** viên bi khác.

**Bài toán 9.** Cho bảng vuông $$n \times n$$, hỏi phải xếp ít nhất bao nhiêu viên bi lên bảng để thỏa mãn Giả thiết P\*.

**Bài toán 10.** Cho bảng vuông $$n \times n$$, có bao nhiêu cách xếp $$2n$$ viên bi lên bảng thỏa mãn Giả thiết P\*.
