---
layout: epsilon_article
issue_slug: "so-19"
slug: "16-cac-van-de-co-dien-va-hien-dai"
section: "Toán học & Olympic"
title: "Các vấn đề cổ điển và hiện đại"
author: "Trần Nam Dũng"
pages: "153–167"
year: 2021
lang: vi
permalink: /epsilon/so-19/cac-van-de-co-dien-va-hien-dai/
---

*Trần Nam Dũng*

Trong số này, chuyên mục sẽ giới thiệu chuỗi bài toán về số đại số được đề xuất trong vòng thi Hội nghị mùa hè của cuộc thi toán giữa các thành phố (*Tournament of the Towns* — ITOT).

Đây là vòng thi khó nhất, hấp dẫn nhất và cũng bổ ích nhất của ITOT. Thí sinh tham dự sẽ được chia thành các đội và giải khoảng 5, 6 chuỗi các bài toán trong vòng gần 1 tuần. Thí sinh vừa làm việc với nhau, vừa sinh hoạt, trao đổi một cách tự do (trong đó có thể tra cứu tài liệu, Internet,...). Các chuỗi bài toán có thể xuất phát từ những vấn đề rất đơn giản, nhưng sau đó sẽ được dẫn dắt đến các vấn đề hiện đại và thách thức. Các kiến thức bổ sung sẽ được lồng vào trong đề bài. Đặc biệt, sẽ có hẳn một buổi để các thành viên Ban giám khảo giới thiệu đề bài cho các thí sinh, trả lời các thắc mắc. Buổi giới thiệu đề bài này có khi kéo dài cả một buổi, thậm chí một ngày.

Nói chung vòng thi Hội nghị mùa hè của ITOT đã nâng việc giải toán lên một tầm mới. Đây không chỉ là một bài toán riêng lẻ mà một thí sinh có thể giải trong 1, 2 giờ, mà là chuỗi bài toán mà nhiều người phải làm trong nhiều ngày. Nội dung cũng không phải là một kết quả đơn lẻ mà thường là cả một lý thuyết, một lớp các bài toán. Dù đây vẫn chỉ là các kết quả đã biết được các thí sinh chứng minh lại nhưng đã có nhiều yếu tố nghiên cứu khoa học ở đây, chứ không chỉ là giải toán. Và trên thực tế, đã có nhiều kết quả mới, cách tiếp cận mới được các thí sinh đề xuất, vượt cả mong đợi của Ban giám khảo.

Vòng thi Hội nghị mùa hè lần thứ 32 (được tính cho năm 2020) là một vòng thi đặc biệt. Nó diễn ra vào... mùa Đông (từ 26/1 đến 3/2/2021) và dưới hình thức online. Với cách thức tổ chức rất tự do như đã nói ở trên, việc chuyển sang online thực tế không tạo ra bất cứ một khó khăn về mặt tổ chức nào.

Dưới đây là một trong 5 chuỗi bài toán (dự án) được đề xuất trong Hội nghị năm nay.

---

# Số Đại Số Dưới Góc Nhìn Đại Số Tuyến Tính

*I. Vorobiev, S. Dorichenko, A. Zilina, A. Kanel-Belov, A. Kannunikov, B. Frenkin*

## Dẫn nhập

Trong hình học chúng ta đã quen cộng các véc-tơ và nhân chúng với các vô hướng (số). Ngôn ngữ hình học này sẽ rất hữu ích không chỉ trong các tình huống hình học. Trong dự án này, chúng ta sẽ xem các số đại số, các số là nghiệm đa thức với hệ số hữu tỷ, là các véc-tơ. Bản thân các số hữu tỷ sẽ đóng vai trò vô hướng.

Ta nói các số phức $$x_1, \ldots, x_n$$ *độc lập tuyến tính* trên $$\mathbb{Q}$$ nếu đẳng thức $$a_1x_1 + \cdots + a_nx_n = 0$$, trong đó $$a_1, \ldots, a_n \in \mathbb{Q}$$ chỉ có thể xảy ra khi $$a_1 = \cdots = a_n = 0$$ (hãy so sánh điều này với các véc-tơ không đồng phẳng trong không gian 3 chiều, hình 1).

![Hình 1: Các véc-tơ không đồng phẳng trong không gian 3 chiều](/public/epsilon/so-19/figures/fig16-1.svg)

Nói chung, góc nhìn lên các số đại số như là các véc-tơ rất tự nhiên và hiệu quả, nó cho phép áp dụng các ý tưởng hình học vào các vấn đề đại số.

Dự án này được xây dựng như thế nào? Chúng ta sẽ bắt đầu từ các bài toán olympic về căn thức để khai vị. Một số bài toán có thể giải bằng các phương pháp ở trường phổ thông, một số khác cần đến các ý tưởng và phương pháp mới – những ý niệm đầu tiên về số đại số và trường các số, được trình bày ở phần 2: Bạn sẽ được học ngôn ngữ và công cụ cần thiết và thuận lợi để giải quyết một lớp rộng các bài toán. Đây là phần mở đầu của dự án.

Ở phần 3, chúng tôi sẽ phát biểu định lý cơ bản của dự án và đề xuất chứng minh nó theo một kế hoạch được dẫn ra, sử dụng các kiến thức đã được cung cấp. Cuối cùng, chúng tôi sẽ đưa ra bài toán nghiên cứu, phát triển và mở rộng định lý.

Bạn cần phải biết trước điều gì? Các sự kiện căn bản về số phức và đa thức. Điều quan trọng nhất là biết khai căn số phức và biết chia đa thức. Nếu bạn không quen với số phức thì chắc là bạn sẽ vừa sức với các bài toán về căn bậc hai.

Nền tảng của lý thuyết số đại số được hình thành trong công trình của Carl Gauss *"Nghiên cứu số học"* (1801), đóng một vai trò to lớn trong lý thuyết số và tạo những nền tảng (cùng với các công trình của Lagrange) cho các phát minh của Evariste Galois, người đã tìm ra tiêu chuẩn giải được bằng căn thức của phương trình đại số (1830) và đặt nền móng cho các chuyên ngành hiện đại của đại số như lý thuyết nhóm và trường. Lý thuyết Galois và lý thuyết trường các số đại số được hệ thống hóa và hoàn chỉnh trong nửa sau của thế kỷ 19 và nửa đầu của thế kỷ XX bằng các đóng góp của Kummer, Kronecker, Hilbert,...

## 1. Các bài toán khai vị

Nếu như có bài toán nào gây khó cho bạn, hãy quay trở lại với nó sau khi bạn đọc phần 2.

**Bài 1.** Chứng minh tính vô tỷ của các số sau:

a) $$\sqrt[3]{1001}$$.

b) $$\sqrt{2} + \sqrt{3} + \sqrt{6}$$.

c) $$\sqrt{2} + \sqrt[3]{3}$$.

d) $$\sqrt{2} + \sqrt{3} + \sqrt{5} + \sqrt{7} + \sqrt{11}$$.

e) $$\sqrt[5]{3} - \sqrt[5]{2}$$.

f) $$\sqrt{\frac{3}{5}} + \frac{\sqrt[17]{2020!}}{2020} + \sqrt[5^5]{7^{7^7}}$$.

Nếu như bạn thậm chí còn không biết làm thế nào với các số kinh dị ở ví dụ cuối cùng, thì ý tưởng gợi ý đầu tiên là: Hãy chứng minh mệnh đề mạnh hơn về độc lập tuyến tính. Ví dụ, ở mục b) nếu $$a + b\sqrt{2} + c\sqrt{3} + d\sqrt{6} = 0$$ với $$a, b, c, d \in \mathbb{Q}$$ thì $$a = b = c = d = 0$$.

**Bài 2.** Tìm đa thức với hệ số hữu tỷ có bậc nhỏ nhất nhận các số sau làm nghiệm:

a) $$\sqrt[3]{4}$$.

b) $$\sqrt{2} + \sqrt{3}$$.

c) $$\sqrt[3]{2} + \sqrt[3]{4}$$.

d) $$\sqrt[8]{8} + \sqrt[9]{9}$$.

e) $$\sqrt{6} + \sqrt{10} + \sqrt{15}$$.

f) $$\sqrt[3]{1 + \sqrt{2}} + \sqrt[3]{1 - \sqrt{2}}$$.

g) $$\sqrt[3]{7 + 5\sqrt{2}} + \sqrt[3]{7 - 5\sqrt{2}}$$.

h) $$\cos\frac{2\pi}{5}$$.

i) $$\cos\frac{2\pi}{9}$$.

j) $$\cos\frac{2\pi}{97}$$.

k) $$\cos\frac{2\pi}{n}$$, với mọi $$n$$ nguyên dương.

Nếu như bạn tìm được các đa thức, nhưng không chắc là nó có tối tiểu hay không, thì cũng cứ viết đa thức này ra. Trong tất cả các bài, trừ c, d, j, k, hãy viết đa thức ở dạng thông thường. Để giải các bài j và k, sẽ tốt hơn nếu ta chuyển sang mặt phẳng phức.

**Bài 3.** Số nào trong các số có dạng $$\frac{a + bi}{a - bi}$$, trong đó $$a, b$$ là các số nguyên là căn của đơn vị?

Còn đây là một số bài toán liên quan đến vô tỷ bậc hai. Trong các bài toán này có chứa đựng một ý tưởng quan trọng.

**Bài 4.** Tồn tại hay không các số hữu tỷ $$a, b, c, d$$ sao cho

$$(a + b\sqrt{2})^2 + (c + d\sqrt{2})^2 = 7 + 5\sqrt{2}?$$

**Bài 5.** Tìm 1000 chữ số đầu tiên sau dấu phẩy trong cách viết thập phân của số $$(6 + \sqrt{37})^{1001}$$.

**Bài 6.** Nhân $$2^{100}$$ biểu thức có dạng

$$\pm\sqrt{1} \pm \sqrt{2} \pm \cdots \pm \sqrt{99} \pm \sqrt{100},$$

với nhau (với tất cả các cách chọn dấu). Chứng minh rằng tích thu được:

a) là một số nguyên.

b) là bình phương của một số nguyên.

## 2. Một chút lý thuyết Trường và Số đại số

Tính độc lập tuyến tính của $$1$$ và $$\sqrt{2}$$ (trên $$\mathbb{Q}$$) đơn giản nghĩa là $$\sqrt{2}$$ vô tỷ. Sự kiện này đã được người Hy Lạp cổ biết đến. Ta tăng số các căn thức lên.

Theo dõi chứng minh sau:

**Bài 7.** Chứng minh rằng $$1, \sqrt{2}, \sqrt{3}, \sqrt{6}$$ độc lập tuyến tính trên $$\mathbb{Q}$$.

Nếu $$a + b\sqrt{2} + c\sqrt{3} + d\sqrt{6} = 0$$ với $$a, b, c, d \in \mathbb{Q}$$. Ta tách $$\sqrt{3}$$ ra:

$$a + b\sqrt{2} + (c + d\sqrt{2})\sqrt{3} = 0.$$

Nếu $$c + d\sqrt{2} = 0$$ thì suy ra $$a + b\sqrt{2} = 0$$ và do tính độc lập tuyến tính trên $$\mathbb{Q}$$ của $$1$$ và $$\sqrt{2}$$ suy ra $$c = d = 0, a = b = 0$$.

Nếu $$c + d\sqrt{2} \neq 0$$ thì

$$\sqrt{3} = \frac{a + b\sqrt{2}}{c + d\sqrt{2}} = A + B\sqrt{2},$$

![Hình 2: Dàn căn bậc hai 2 chiều và 3 chiều](/public/epsilon/so-19/figures/fig16-2.svg)

trong đó

$$A = \frac{ac - 2bd}{c^2 - 2d^2} \in \mathbb{Q}, \qquad B = \frac{bc - ad}{c^2 - 2d^2} \in \mathbb{Q}.$$

Hãy tiếp tục lập luận trên để đi đến mâu thuẫn.

Qua ví dụ vừa xét ở trên ta thấy được một số ý tưởng. Chúng ta đã đưa việc chứng minh tính độc lập tuyến tính của các số $$1, \sqrt{2}, \sqrt{3}, \sqrt{6}$$ đến việc chứng minh rằng $$\sqrt{3}$$ "khác dạng" đối với tập hợp $$\mathbb{Q} + \mathbb{Q}\sqrt{2} = \{a + b\sqrt{2} \mid a, b \in \mathbb{Q}\}$$ (nói một cách chính xác là $$\sqrt{3}$$ không thuộc tập hợp này), cũng giống như $$\sqrt{2}$$ khác dạng đối với $$\mathbb{Q}$$. Thêm vào đó, điều quan trọng là trong tập hợp $$\mathbb{Q} + \mathbb{Q}\sqrt{2}$$ ta không chỉ có thể cộng, trừ, nhân mà còn có thể chia (chỉ không chia cho $$0$$), như là ở trong $$\mathbb{Q}$$, bằng kỹ thuật khử căn ở mẫu số quen thuộc.

Tập hợp số, chứa $$0$$ và $$1$$ và đóng đối với bốn phép tính số học, được gọi là *trường số*. Tính từ "số" ta sẽ bỏ bớt. Như thế $$K$$ là *trường* nếu $$0, 1 \in K$$ và với mọi $$a, b \in K$$ thì $$a \pm b, ab \in K$$ và $$\frac{a}{b} \in K$$ với $$b \neq 0$$. Dễ thấy rằng $$\mathbb{Q}$$ là một trường, hơn nữa là "nhỏ nhất" – mọi trường (số) đều chứa nó. Nếu $$K \subseteq L$$ là các trường thì ta nói $$K$$ là *trường con* trong $$L$$.

Ta nói hệ các số $$x_1, \ldots, x_n \in \mathbb{C}$$ *độc lập tuyến tính* trên trường $$K$$, nếu đẳng thức

$$a_1x_1 + \cdots + a_nx_n = 0, \qquad a_1, \ldots, a_n \in K,$$

chỉ có thể xảy ra nếu $$a_1 = \cdots = a_n = 0$$. Ví dụ các số $$1$$ và $$\sqrt{2}$$ độc lập tuyến tính trên $$\mathbb{Q}$$, nhưng phụ thuộc tuyến tính trên $$\mathbb{R}$$.

Các tính chất cơ bản của độc lập tuyến tính:

**Bài 8.** Cho $$K$$ là một trường. Chứng minh rằng:

a) Hệ chứa $$0$$ hoặc chứa hai số tỷ lệ với nhau trên $$K$$, phụ thuộc tuyến tính trên $$K$$.

b) Hệ con của một hệ độc lập tuyến tính cũng độc lập tuyến tính (trên cùng trường đó).

c) Hệ $$1, x$$ độc lập tuyến tính trên $$K$$ khi và chỉ khi $$x \notin K$$.

d) Các hệ số $$a_1, \ldots, a_n \in K$$ trong cách viết của số $$a_1x_1 + \cdots + a_nx_n$$ sẽ được xác định một cách duy nhất khi và chỉ khi $$x_1, \ldots, x_n$$ độc lập tuyến tính.

*Gắn thêm* vào trường $$K$$ các số $$\alpha_1, \ldots, \alpha_n$$ có nghĩa là lấy trường nhỏ nhất (theo nghĩa bao hàm) chứa $$K$$ và các số này.

**Bài 9. Gắn thêm căn bậc hai.** Gọi $$K$$ là một trường con của $$\mathbb{R}$$, $$0 < d \in K$$ và $$\sqrt{d} \notin K$$ (ví dụ $$K = \mathbb{Q}$$ và $$d = 2$$). Chứng minh rằng

$$K(\sqrt{d}) = \left\{a + b\sqrt{d} \;\middle|\; a, b \in K\right\},$$

trong đó các số $$a, b$$ trong cách viết của $$a + b\sqrt{d}$$ xác định một cách duy nhất.

**Bài 10.** Chứng minh rằng $$\mathbb{Q}(\sqrt{2} + \sqrt{3}) = \mathbb{Q}(\sqrt{2}, \sqrt{3})$$.

**Bài 11.** Khử căn ở mẫu số $$\frac{1}{1 + \sqrt{2} - \sqrt{3} + \sqrt{6}}$$.

**Bài 12.** a) Chứng minh rằng các số ở đỉnh ở hình lập phương 2b (tức là các số $$1, \sqrt{2}, \sqrt{3}, \sqrt{5}, \sqrt{6}, \sqrt{10}, \sqrt{15}, \sqrt{30}$$) độc lập tuyến tính trên $$\mathbb{Q}$$.

b) Bổ sung thêm $$\sqrt{7}$$, hãy vẽ siêu hình lập phương và chứng minh mệnh đề tương tự mục a).

Và bây giờ, có thể phát biểu định lý tổng quát về căn bậc hai của các số nguyên tố và chứng minh nó bằng quy nạp? Nói riêng, từ định lý này suy ra lời giải của bài toán 2 d).

Tính phụ thuộc tuyến tính trên trường $$K$$ của các lũy thừa $$1, \alpha, \alpha^2, \ldots, \alpha^n$$ có nghĩa là gì? Tồn tại hay không các số $$c_0, c_1, \ldots, c_n \in K$$, không đồng thời bằng $$0$$ sao cho

$$c_0 + c_1\alpha + \cdots + c_n\alpha^n = 0.$$

Nói cách khác $$\alpha$$ là nghiệm của một đa thức khác $$0$$ có hệ số thuộc $$K$$. Số $$\alpha$$ như vậy được gọi là *số đại số* trên $$K$$. Trong tất cả các đa thức như vậy chỉ có duy nhất một đa thức có bậc nhỏ nhất và có hệ số cao nhất bằng $$1$$ (tại sao?). Đa thức như vậy gọi là *đa thức tối tiểu* của số $$\alpha$$ trên $$K$$ và thường được ký hiệu là $$\mu_\alpha^K(x)$$. Ví dụ $$\mu_i^{\mathbb{R}}(x) = x^2 + 1$$, $$\mu_i^{\mathbb{C}}(x) = x - i$$. Bậc $$\deg \mu_\alpha^K(x)$$ của đa thức này thường được gọi là *bậc* của số $$\alpha$$ trên $$K$$ và ký hiệu là $$\deg_K(\alpha)$$. Nghiệm của đa thức $$\mu_\alpha^K(x)$$ được gọi là *các số liên hợp* với $$\alpha$$ trên $$K$$.

Trong trường hợp $$K = \mathbb{Q}$$ ta sẽ nói đơn giản là các số đại số.

**Bài 13.** Giả sử số $$\alpha \in \mathbb{C}$$ đại số trên trường $$K \subseteq \mathbb{C}$$. Chứng minh rằng:

a) $$\deg_K(\alpha)$$ là số nguyên dương $$n$$ nhỏ nhất sao cho $$1, \alpha, \alpha^2, \ldots, \alpha^n$$ phụ thuộc tuyến tính trên $$K$$.

b) Đa thức $$\mu_\alpha^K(x)$$ bất khả quy trên $$K$$ (tức là không thể phân tích được thành tích của các đa thức với bậc nhỏ hơn).

c) Mọi đa thức thuộc $$K[x]$$ có nghiệm là $$\alpha$$ đều chia hết cho $$\mu_\alpha^K(x)$$.

d) Đa thức bất khả quy trên $$K$$ có nghiệm là $$\alpha$$ và có hệ số cao nhất bằng $$1$$ bằng $$\mu_\alpha^K(x)$$.

Tiêu chuẩn bất khả quy trên $$\mathbb{Q}$$ dưới đây có thể sử dụng mà không cần chứng minh.

**Định lý 1 (Tiêu chuẩn Eisenstein).** *Nếu các hệ số của đa thức $$a_nx^n + \cdots + a_1x + a_0 \in \mathbb{Z}[x]$$ với một số nguyên tố $$p$$ nào đó thỏa mãn các điều kiện:*

- *$$a_n$$ không chia hết cho $$p$$,*
- *$$a_{n-1}, \ldots, a_1, a_0$$ chia hết cho $$p$$,*
- *$$a_0$$ không chia hết cho $$p^2$$,*

*thì đa thức này bất khả quy trên $$\mathbb{Q}$$.*

**Bài 14.** Hãy hoàn tất lời giải bài toán 2 e).

a) Giả sử $$\sqrt[5]{3} = \sqrt[5]{2} + a$$ với $$a$$ là số hữu tỷ. Hãy tìm đa thức tối tiểu của các số nằm ở vế trái và vế phải.

b) Giải phương trình trong tập hợp các số nguyên dương $$\sqrt[5]{m} + \sqrt[5]{n} = 2020$$.

Bây giờ ta sẽ mở rộng bài toán 9.

**Định lý 2 (Về khử căn ở mẫu số).** *Giả sử $$\alpha$$ là số đại số trên trường $$K$$ và có bậc $$n$$. Khi đó mọi số trong trường $$K(\alpha)$$ đều có thể viết dưới dạng*

$$c_0 + c_1\alpha + \cdots + c_{n-1}\alpha^{n-1},$$

*trong đó $$c_0, c_1, \ldots, c_{n-1} \in K$$.*

**Bài 15.** a) Hãy khử căn ở mẫu số của phân số

$$\frac{1}{\sqrt[3]{4} + \sqrt[3]{2} + 3}.$$

*Hướng dẫn:* Ở đây việc nhân các lượng liên hợp là không khả thi. Hãy tìm các đa thức $$u(x), v(x) \in \mathbb{Q}[x]$$ sao cho $$u(x)(x^2 + x + 3) + v(x)(x^3 - 2) = 1$$. Để làm điều này có thể dùng bước ngược lại của thuật toán Euclide hoặc dùng phương pháp hệ số bất định.

b) Chứng minh định lý 2.

Theo định lý cơ bản của đại số, mọi đa thức trên $$\mathbb{C}$$ có bậc $$n > 0$$ có $$n$$ nghiệm nếu tính cả bội. Theo định lý dưới đây, đa thức $$\mu_\alpha^K(x)$$ không có nghiệm bội và như vậy, mỗi số đại số bậc $$n$$ có đúng $$n$$ liên hợp (kể cả chính nó).

**Định lý 3.** *Đa thức bất khả quy trên một trường con của $$\mathbb{C}$$, không có nghiệm bội phức.*

**Bài 16.** Hãy phân tích nhị thức $$x^4 - 2$$ ra thành các thừa số bất khả quy và chia các nghiệm của nó thành các lớp liên hợp trên mỗi trường số sau:

$$\mathbb{Q} \subset \mathbb{Q}(\sqrt{2}) \subset \mathbb{Q}(\sqrt[4]{2}) \subset \mathbb{Q}(\sqrt[4]{2}, i).$$

Các căn của đơn vị có một vai trò quan trọng. Như ta đã biết, nghiệm phức của phương trình $$x^n = 1$$ có dạng

$$1, \varepsilon_n, \varepsilon_n^2, \ldots, \varepsilon_n^{n-1},$$

trong đó $$\varepsilon_n = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}$$ (đây là trường hợp riêng của công thức Moivre). Ta chia chúng ra thành các nhóm liên hợp trên trường $$\mathbb{Q}$$. Để làm điều này cần phân tích nhị thức $$x^n - 1$$ thành các thừa số bất khả quy trên $$\mathbb{Q}$$: Nghiệm của mỗi nhân tử bất khả quy sẽ tạo thành lớp các số đại số liên hợp. Ta thử thực hiện điều này với các giá trị $$n$$ nhỏ. Trên hình 3, các thừa số bất khả quy và nghiệm của chúng được tô bởi cùng một màu.

![Hình 3: Phân tích nhị thức x^n - 1 và các căn đơn vị](/public/epsilon/so-19/figures/fig16-3.svg)

Ở đây ta cần giải thích tính bất khả quy của $$x^4 + x^3 + x^2 + x + 1$$. Ta có một kết quả tổng quát như sau:

**Bài 17.** Chứng minh rằng với mọi số nguyên tố $$p$$ đa thức

$$\Phi_p = x^{p-1} + x^{p-2} + \cdots + 1,$$

bất khả quy trên $$\mathbb{Q}$$.

*Hướng dẫn:* Sử dụng tiêu chuẩn Eisenstein. Suy nghĩ xem làm sao áp dụng, bởi vì tất cả các hệ số của $$\Phi_p(x)$$ bằng $$1$$.

**Bài 18.** Hãy phân tích nhị thức $$x^{12} - 1$$ thành các thừa số bất khả quy trên $$\mathbb{Q}$$ và vẽ hình vẽ tương tự hình 3.

Gọi $$\varepsilon$$ là căn đơn vị. *Cấp* của nó là số nguyên dương $$n$$ nhỏ nhất sao cho $$\varepsilon^n = 1$$. Căn đơn vị cấp $$n$$ được gọi là *căn nguyên thủy bậc $$n$$*. Dễ dàng chứng minh được rằng nếu $$\varepsilon_n$$ là căn nguyên thủy bậc $$n$$ thì tất cả các căn nguyên thủy bậc $$n$$ sẽ có dạng $$\varepsilon_n^k$$ với $$k$$ nguyên tố cùng nhau với $$n$$. Số các số giữa các số $$1, 2, \ldots, n$$, nguyên tố cùng nhau với $$n$$, được ký hiệu là $$\varphi(n)$$, hàm số $$\varphi$$ được gọi là *Phi-hàm Euler*.

**Định lý 4.** *Căn bậc $$n$$ của đơn vị liên hợp trên $$\mathbb{Q}$$ khi và chỉ khi chúng có cùng cấp. Nói riêng, $$\deg_{\mathbb{Q}}(\varepsilon_n) = \varphi(n)$$ với mọi $$n \in \mathbb{N}$$.*

Định lý này tương đương với tính bất khả quy trên $$\mathbb{Q}$$ của cái gọi là *đa thức chia đường tròn*

$$\Phi_n(x) = \prod_{1 \leqslant k \leqslant n, \, (k, n) = 1} (x - \varepsilon_n^k).$$

Bài toán 17 chỉ là trường hợp riêng đơn giản. Trong trường hợp tổng quát, ngay cả sự kiện các hệ số của $$\Phi_n(x)$$ hữu tỷ cũng không thật hiển nhiên. Chứng minh định lý 4 ở dạng tổng quát có thể chứng minh ở hội nghị. Nhưng trong mọi trường hợp chúng ta có thể sử dụng nó.

Với định lý 4, ta có thể giải nhanh chóng bài toán 3.

Bây giờ ta sẽ thử giải bài 2 c). Ta đi tìm $$\mu_{\sqrt[3]{4} + \sqrt[3]{2}}(x)$$ (khi không nói gì thì ta hiểu rằng trên trường $$\mathbb{Q}$$). Ý tưởng chính là ở chỗ $$\sqrt[3]{2}$$ là nghiệm của đa thức $$\mu_{\sqrt[3]{4} + \sqrt[3]{2}}(x^2 + x)$$, mà như vậy, chia hết cho $$\mu_{\sqrt[3]{2}}(x) = x^3 - 2$$. Và như thế $$\mu_{\sqrt[3]{4} + \sqrt[3]{2}}(x^2 + x)$$ còn có thêm nghiệm nữa là $$\sqrt[3]{2}\varepsilon$$ và $$\sqrt[3]{2}\varepsilon^2$$, trong đó $$\varepsilon = \varepsilon_3$$. Suy ra các số

$$\sqrt[3]{4} + \sqrt[3]{2}, \qquad \sqrt[3]{4}\varepsilon^2 + \sqrt[3]{2}\varepsilon, \qquad \sqrt[3]{4}\varepsilon + \sqrt[3]{2}\varepsilon^2,$$

liên hợp. Tiếp theo, chúng đều khác nhau (tại sao?). Bây giờ chỉ còn cần chứng minh là đa thức

$$(x - \sqrt[3]{4} - \sqrt[3]{2})(x - \sqrt[3]{4}\varepsilon^2 - \sqrt[3]{2}\varepsilon)(x - \sqrt[3]{4}\varepsilon - \sqrt[3]{2}\varepsilon^2),$$

có hệ số hữu tỷ, và đó sẽ chính là $$\mu_{\sqrt[3]{4} + \sqrt[3]{2}}(x)$$. Hãy chứng tỏ điều này.

Tổng quát của lập luận này chính là định lý sau đây, một trong những định lý chính của dự án:

**Định lý 5.** *Nếu $$\alpha = \alpha_1, \ldots, \alpha_n$$ là tất cả các liên hợp của số $$\alpha$$ trên trường $$K$$, thì với mọi đa thức $$f(x) \in K[x]$$ số $$f(\alpha)$$ đại số trên $$K$$ và các liên hợp của nó sẽ là $$f(\alpha_1), \ldots, f(\alpha_n)$$, và trong danh sách này có thể có sự trùng lặp, khi đó mỗi phần tử sẽ lặp lại với số lần như nhau.*

**Bài 19.** Chứng minh định lý 5:

a) Trong trường hợp $$\alpha$$ là nghiệm của nhị thức bất khả quy.

b) Trong trường hợp tổng quát (để nghiên cứu tính độc lập tuyến tính của các căn thức ta chỉ cần mục a), sẽ dễ chứng minh hơn. Trong mục b) có thể sử dụng định lý cơ bản về đa thức đối xứng).

*Kế hoạch chứng minh như sau:*

1) Để chứng minh $$f(\alpha)$$ đại số và các liên hợp của nó nằm trong các số $$f(\alpha_1), \ldots, f(\alpha_n)$$, hãy xét đa thức

$$F(x) = (x - f(\alpha_1)) \cdots (x - f(\alpha_n)),$$

và chứng minh $$F(x) \in K[x]$$.

2) Để chứng minh rằng tất cả các số $$f(\alpha_1), \ldots, f(\alpha_n)$$ liên hợp trên $$K$$, hãy xét đa thức $$\mu_{f(\alpha)}(x)$$.

3) Chứng minh tất cả các nghiệm của $$F(x)$$ có bậc giống nhau bằng cách xét $$\frac{F(x)}{\mu_{f(\alpha)}(x)}$$.

**Bài 20.** Tìm tất cả các số nguyên dương $$n$$ sao cho số $$\cos\frac{2\pi}{n}$$:

a) Hữu tỷ.

b) Có thể biểu diễn được dưới dạng $$a + \sqrt{b}$$ với $$a, b \in \mathbb{Q}$$, tức là $$\deg_{\mathbb{Q}}(\cos\frac{2\pi}{n}) \leqslant 2$$.

## 3. Phép dựng đa giác đều $$n$$ cạnh

Hãy suy nghĩ cách giải bài toán 2 i) bằng định lý 4 và định lý 5. Bài toán này là bài toán chìa khóa để chứng minh phần "chỉ khi" của định lý Gauss-Wantzel: *Đa giác đều $$n$$ cạnh dựng được bằng thước và com-pa khi và chỉ khi $$\varphi(n)$$ là lũy thừa của $$2$$, tức là nếu $$n$$ là tích của lũy thừa của $$2$$ với các số nguyên tố Fermat.* Số Fermat là các số có dạng $$2^{2^k} + 1$$. Ta có 5 số Fermat đầu tiên nguyên tố: $$3, 5, 17, 257, 65537$$.

**Bài 21.** Hãy dựng bằng thước và com-pa các đa giác đều:

a) 5 cạnh.

b) 17 cạnh.

**Bài 22.** Hãy thiết kế giải thuật và viết chương trình trên máy tính để dựng một đa giác đều có $$p$$ cạnh với:

a) $$p = 17$$.

b) $$p = 257$$.

c) $$p = 65537$$.

Gauss đã dựng đa giác đều 17 cạnh và chứng minh rằng với mọi số nguyên tố Fermat, đa giác đều $$p$$ cạnh có thể dựng được. Trường hợp này (mục a)) không chỉ có giá trị đơn lẻ mà còn là một nấc thang quan trọng và vì thế chúng tôi đề nghị các bạn vừa làm bằng tay, vừa làm bằng chương trình trên máy tính.

Đa giác đều 257 cạnh được dựng bởi Richelot vào thế kỷ XIX, trong thế kỷ XXI, các tính toán tốt hơn là nên giao cho máy tính. Chương trình dành cho $$p = 257$$ sẽ được đánh giá bởi một bằng khen riêng. Chương trình dành cho $$p = 65537$$ sẽ là một kết quả mới và có thể gửi đăng tạp chí khoa học.

**Bài 23.** Bằng cách dùng thước, com-pa và trisector (dụng cụ cho phép chia ba một góc) hãy dựng nghiệm của các đa thức:

a) $$8x^3 - 6x + 1$$.

b) $$512x^9 - 1152x^7 + 864x^5 - 240x^3 + 18x + 1$$.

Điều này liên quan đến đa giác đều 9 cạnh và 27 cạnh.

**Bài 24.** Tìm tất cả các số nguyên tố $$p$$ sao cho tồn tại duy nhất $$a \in \{1, \ldots, p - 1\}$$ thỏa mãn điều kiện $$p \mid a^3 - 3a + 1$$.

**Bài 25.** Sử dụng thước, com-pa và trisector hãy dựng đa giác đều:

a) 7 cạnh.

b) 13 cạnh.

"Một nghiên cứu sinh làm giáo sư hướng dẫn của anh ta ngán đến nỗi ông nói với anh *'Hãy đi mà tìm cách dựng đa giác đều 65537 cạnh'*. Anh này đi thật và sau 20 năm trở lại với cách dựng tương ứng" (J. Littlewood, *"Thập cẩm toán học"*). Còn bản thảo của I.G. Germes, được viết năm 1894 sau hơn 10 năm nghiên cứu chứa phép dựng đa giác đều 65537 cạnh, được lưu giữ ở thư viện Đại học Goettingen và gồm hơn 200 trang. Nhưng bây giờ, với sự giúp đỡ của máy tính thì kết quả này có thể thu được với thời gian ít hơn đáng kể.

## 4. Tính độc lập tuyến tính của các căn thức

**Định lý 6.** *Cho $$N, k_1, \ldots, k_N \in \mathbb{N}^*$$, $$N > 1$$, $$Q_1, \ldots, Q_N \in \mathbb{Q}_+$$, trong đó $$\frac{\sqrt[k_i]{Q_i}}{\sqrt[k_j]{Q_j}} \notin \mathbb{Q}$$ với mọi $$i \neq j$$. Khi đó đẳng thức*

$$a_1\sqrt[k_1]{Q_1} + \cdots + a_N\sqrt[k_N]{Q_N} = 0, \qquad a_1, \ldots, a_N \in \mathbb{Q},$$

*chỉ có thể xảy ra với $$a_1 = \cdots = a_N = 0$$.*

Nói riêng, với $$Q_1 = 1$$ ta thu được tổng $$\sqrt[k_2]{Q_2} + \cdots + \sqrt[k_N]{Q_N}$$ vô tỷ, bởi vì đẳng thức

$$a_1\sqrt[k_1]{1} + \sqrt[k_2]{Q_2} + \cdots + \sqrt[k_N]{Q_N} = 0,$$

không thể xảy ra với bất kỳ $$a_1 \in \mathbb{Q}$$.

Tính vô tỷ của một căn thức là một câu hỏi đơn giản, thuần túy số học dẫn đến tính duy nhất trong khai triển ra thừa số nguyên tố.

**Bổ đề 1.** *Với mọi số nguyên dương $$k$$ và số hữu tỷ $$Q$$ ta có: $$\sqrt[k]{Q} \in \mathbb{Q}$$ khi và chỉ khi bậc của các ước nguyên tố của tử số và mẫu số trong cách viết tối giản của $$Q$$ đều là bội của $$k$$.*

**Bài 26.** Chứng minh bổ đề 1.

**Bài 27.** Dùng định lý 6 và bổ đề 1 hãy suy ra tính vô tỷ của các số ở bài toán 1.

Không mất tính tổng quát, trong định lý 6 có thể giả sử tất cả các $$Q_i$$ là số nguyên dương và tất cả các $$k_i$$ bằng nhau và chứng minh định lý tương đương sau:

**Định lý 7.** *Cho các số nguyên dương $$k, n$$ và $$p_1, \ldots, p_n$$ là các số nguyên tố phân biệt $$r_i = \sqrt[k]{p_i}$$. Khi đó hệ $$\left\{r_1^{l_1} \cdots r_n^{l_n} \;\mid\; 0 \leqslant l_1, \ldots, l_n < k\right\}$$ gồm $$k^n$$ số độc lập tuyến tính trên $$\mathbb{Q}$$.*

Sẽ tiện lợi minh họa hệ này dưới dạng dàn $$n$$ chiều, xem ví dụ ở hình 2 và hình 4.

![Hình 4: Dàn 2 chiều của các căn bậc ba của 2 và 3](/public/epsilon/so-19/figures/fig16-4.svg)

**Bài 28.** Hãy từ định lý 6 suy ra định lý 7 và ngược lại.

**Bài 29.** Như trong bài toán 12, đưa định lý 7 với $$k = 2$$ về mệnh đề sau và hãy chứng minh nó:

$$\sqrt{p_n} \notin \mathbb{Q}(\sqrt{p_1}, \ldots, \sqrt{p_{n-1}}).$$

Chúng tôi khuyên các bạn sử dụng bước chuyển sang các số liên hợp. Điều này sẽ giúp hiểu trường hợp $$k > 2$$ dễ dàng hơn.

**Bài 30.** Chứng minh rằng định lý 7 tương đương với **định lý 7'**: *Với các ký hiệu của định lý 7, các lũy thừa $$1, r_n, \ldots, r_n^{k-1}$$ độc lập tuyến tính trên trường $$\mathbb{Q}(r_1, \ldots, r_{n-1})$$.*

**Bài 31.** Cho $$K$$ là trường con của $$\mathbb{R}$$, $$r^k \in K$$ và $$r, \ldots, r^{k-1} \notin K$$. Hãy chứng minh rằng nhị thức $$x^k - r^k$$ bất khả quy trên $$K$$ và các lũy thừa $$1, r, \ldots, r^{k-1}$$ độc lập tuyến tính trên $$K$$.

Như vậy, định lý 7' được đưa về **định lý 7''**: *Trong các ký hiệu như ở định lý 7, $$r_n^l \notin \mathbb{Q}(r_1, \ldots, r_{n-1})$$ với mọi $$l \in \{1, \ldots, k - 1\}$$.*

Giả sử điều ngược lại. Khi đó, theo giả thiết quy nạp, mỗi số thuộc trường $$\mathbb{Q}(r_1, \ldots, r_{n-1})$$ biểu diễn được một cách duy nhất dưới dạng tổng của các tích có dạng $$ar_1^{l_1} \cdots r_{n-1}^{l_{n-1}}$$, trong đó $$a \in \mathbb{Q}$$ và mọi $$l_i \in \{0, \ldots, k - 1\}$$.

**Bài 32.** Hãy suy ra mâu thuẫn trong trường hợp tổng chỉ có một số hạng.

Trong trường hợp tổng có ít nhất hai số hạng thì thay đổi thứ tự các căn thức $$r_1, \ldots, r_{n-1}$$ nếu cần, ta có thể giả sử

$$r_n^l = A_0 + A_1r_{n-1} + \cdots + A_{k-1}r_{n-1}^{k-1}, \qquad A_0, \ldots, A_{k-1} \in \mathbb{Q}(r_1, \ldots, r_{n-2}), \tag{1}$$

trong đó giữa các số $$A_0, \ldots, A_{k-1}$$ có ít nhất hai số khác $$0$$.

**Bài 33.** a) Chứng minh rằng $$A_0 = 0$$.

b) Giả sử $$A_j$$ là hệ số đầu tiên khác $$0$$ trong $$(1)$$. Hãy đi đến mâu thuẫn bằng cách chứng minh rằng $$A_j = 0$$ (hãy nghĩ cách để đưa bài toán về mục trước). Điều này hoàn tất phép chứng minh định lý 7.

**Bài 34.** Định lý 7 có còn đúng không nếu dưới mỗi $$r_j$$ ($$j = 1, \ldots, n$$) ta hiểu một giá trị phức nào đó của $$\sqrt[k]{p_j}$$?

## 5. Chiều của mở rộng trường

Để hiểu sâu hơn về số đại số và giải quyết được các bài toán khó hơn, chúng ta sẽ làm quen với khái niệm không gian véc-tơ, chiều của nó và học kỹ thuật mở rộng trường (tất cả đều dành cho các tập hợp số).

Tập hợp $$V \subset \mathbb{C}$$, chứa trường $$K$$ được gọi là *không gian véc-tơ* trên $$K$$ và các phần tử của nó được gọi là *véc-tơ*, nếu $$V$$ đóng đối với phép nhân với các số từ $$K$$ và phép cộng tức là $$a + b, ka \in V$$ với mọi $$a, b \in V$$ và $$k \in K$$. Ví dụ mọi trường đều là không gian véc-tơ trên mọi trường con của nó.

Giả sử rằng không gian $$V \subset \mathbb{C}$$, trên trường $$K$$ chứa các số $$e_1, \ldots, e_n$$, sao cho mọi $$\alpha \in V$$ đều biểu diễn được dưới dạng

$$\alpha = k_1e_1 + \cdots + k_ne_n, \tag{2}$$

với các hệ số $$k_1, \ldots, k_n \in K$$ được xác định một cách duy nhất. Khi đó hệ $$e_1, \ldots, e_n$$ được gọi là *cơ sở* của không gian $$V$$ trên $$K$$, và đẳng thức $$(2)$$ được gọi là *khai triển* của số $$\alpha$$ theo cơ sở này.

**Bài 35.** Chứng minh rằng cơ sở của không gian có thể được định nghĩa như hệ tối đại theo nghĩa bao hàm các véc-tơ độc lập tuyến tính.

Nói cách khác, hệ $$e_1, \ldots, e_n$$ là cơ sở trong $$V$$ trên $$K$$ khi và chỉ khi nó độc lập tuyến tính trên $$K$$, còn hệ $$e_1, \ldots, e_n, \alpha$$ phụ thuộc tuyến tính trên $$K$$ với mọi $$\alpha \in V$$.

Không gian có cơ sở hữu hạn được gọi là *không gian hữu hạn chiều*, và mở rộng trường có cơ sở hữu hạn được gọi là *mở rộng hữu hạn*. Số phần tử của cơ sở trong không gian $$V$$ trên $$K$$ được gọi là *chiều* của nó và ký hiệu là $$\dim_K V$$. Tính hợp lý của định nghĩa này, nói cách khác, sự không phụ thuộc của chiều vào cách chọn cơ sở được suy ra từ bổ đề sau:

**Bổ đề 2 (Bổ đề cơ bản về phụ thuộc tuyến tính).** *Nếu như các số $$f_1, \ldots, f_m$$ có thể biểu diễn tuyến tính trên $$K$$ qua các véc-tơ $$e_1, \ldots, e_n$$ và $$m > n$$ thì các số $$f_1, \ldots, f_m$$ phụ thuộc tuyến tính trên $$K$$.*

Cho $$U \subseteq V$$ là các không gian véc-tơ hữu hạn chiều trên trường $$K$$. Không khó để kiểm tra rằng mọi cơ sở trong $$U$$ có thể được bổ sung thành cơ sở trong $$V$$. Như vậy $$\dim_K U \leqslant \dim_K V$$ và $$\dim_K U = \dim_K V \iff U = V$$.

Nếu như $$K$$ là trường con của trường $$L$$, thì ta sẽ nói về *mở rộng trường* $$L / K$$. Hiển nhiên là trong trường hợp này, $$L$$ là không gian véc-tơ trên $$K$$. Chiều của mở rộng hữu hạn $$L / K$$ còn được gọi là *bậc* của nó và ký hiệu là $$[L : K]$$.

**Bài 36.** Cho $$L / K$$ là mở rộng hữu hạn. Chứng minh rằng $$[L : K] = 2 \iff L = K(\alpha)$$ với một số $$\alpha \in L \setminus K$$ sao cho $$\alpha^2 \in K$$.

**Bài 37.** Chứng minh rằng các số $$1, \alpha, \ldots, \alpha^{n-1}$$ tạo thành cơ sở của mở rộng $$K(\alpha) / K$$ nếu và chỉ nếu $$\alpha$$ đại số trên $$K$$ và có bậc $$n$$. Như vậy nếu $$\alpha$$ đại số trên $$K$$ thì $$\deg_K(\alpha) = [K(\alpha) : K]$$.

Một công cụ hữu ích trong lý thuyết mở rộng hữu hạn là định lý sau đây (hãy chứng minh nó):

**Định lý 8 (Bậc của tháp).** *Nếu $$K \subseteq P \subseteq L$$ là các mở rộng hữu hạn thì*

$$\dim_K L = \dim_K P \cdot \dim_P L.$$

Hãy so sánh với tính chất của logarit: $$\log_a c = \log_a b \cdot \log_b c$$.

Hãy quay trở lại với bài toán điểm tâm 1 c).

**Bài 38.** Hãy tìm tất cả các trường con của các trường sau:

a) $$\mathbb{Q}(\sqrt[11]{1024})$$.

b) $$\mathbb{Q}(\sqrt[4]{3})$$.

c) $$\mathbb{Q}(\varepsilon_5)$$.

d) $$\mathbb{Q}(\varepsilon_8)$$.

**Bài 39.** Đặt $$\varepsilon = \varepsilon_{17}$$. Từ định lý 2 và bài toán 17 suy ra rằng $$\deg(\varepsilon) = 16$$. Tìm tất cả $$\alpha \in \mathbb{Q}(\varepsilon)$$ sao cho $$\deg(\alpha) = 2, 4, 8$$.

*Hướng dẫn:* Hãy sử dụng định lý 5 và xét cơ sở $$\varepsilon, \varepsilon^3, \varepsilon^{3^2}, \ldots, \varepsilon^{3^{15}}$$ trong $$\mathbb{Q}(\varepsilon)$$ trên $$\mathbb{Q}$$ (chứng minh rằng đây là cơ sở). Cách sắp thứ tự này thuộc về Gauss.

**Bài 40.** Tìm tất cả các liên hợp trên $$\mathbb{Q}$$ của các số:

a) $$\sqrt{6} + \sqrt{10} + \sqrt{15}$$.

b) $$\sqrt[3]{2} + \sqrt[3]{3}$$.

c) Giả sử $$U_k = \{\alpha \in \mathbb{Q}(\varepsilon) \mid k \mid \deg(\alpha)\}$$, $$k = 1, 2, 4, 8, 16$$. Nói riêng $$U_1 = \mathbb{Q}$$ và $$U_{16} = \mathbb{Q}(\varepsilon)$$. Chứng minh rằng $$U_1 \subset U_2 \subset U_4 \subset U_8 \subset U_{16}$$ là chuỗi các mở rộng trường bậc hai. Bằng cách như vậy ta có thể dựng được đa giác đều 17 cạnh bằng thước và com-pa (kết quả của Gauss).

## 6. Bài toán nghiên cứu

**Bài 41.** Ta có thể dựng được các $$n$$-giác đều nào bằng thước, com-pa và trisector? Các trường hợp riêng: $$n = 7, 13, 19, 37$$.

**Bài 42.** Xây dựng thuật toán tìm bậc của mỗi số đại số từ mở rộng trường $$\mathbb{Q}(\sqrt[k]{p_1}, \ldots, \sqrt[k]{p_n})$$ với $$p_1, \ldots, p_n$$ là các số nguyên tố phân biệt. Các trường hợp đặc biệt: $$k = 2$$, hoặc $$k$$ là số nguyên tố.
