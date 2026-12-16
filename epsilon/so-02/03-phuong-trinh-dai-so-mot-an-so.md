---
layout: epsilon_article
issue_slug: "so-02"
slug: "03-phuong-trinh-dai-so-mot-an-so"
section: "Chuyên đề"
title: "Phương trình đại số một ẩn số"
author: "Ngô Bảo Châu"
pages: "15–34"
year: 2015
lang: vi
permalink: /epsilon/so-02/phuong-trinh-dai-so-mot-an-so/
---

*Ngô Bảo Châu (Đại học Chicago, Mỹ)*

> **Tóm tắt:** Từ thế kỷ 20 trước Công nguyên, người dân thành Babylon đã biết giải phương trình bậc hai. Nhưng phải đến thế kỷ 16 sau Công nguyên, các nhà toán học của thời Phục hưng: Tartaglia, Cardano, Ferrari, mới tìm ra lời giải cho phương trình bậc ba và bậc bốn. Đầu thế kỷ 19, Abel và Galois, hai thiên tài toán học bạc mệnh, chứng minh nghiệm của phương trình đại số tổng quát bậc từ năm trở đi, không thể biểu diễn được như một biểu thức đại số với căn thức như trong trường hợp đa thức bậc không quá bốn. Công trình của Galois, viết ra như lời trăng trối trước giờ đấu súng, sau đó được xem như mốc khai sinh của Đại số hiện đại.
>
> Lý thuyết Galois hiện đại được phát biểu trên cơ sở các khái niệm mở rộng trường và nhóm Galois. Những khái niệm này không dễ nắm bắt. Mục đích của bài viết này là giúp những người mới học nắm bắt những khái niệm đó, thông qua việc tìm hiểu mô thức mà chúng xuất hiện trong quá trình tìm nghiệm của những phương trình đại số cụ thể.
>
> Người viết cho rằng hầu hết khái niệm tưởng như trừu tượng đều có cội nguồn ở những thao tác toán học cụ thể và thông dụng. Người viết cũng cho rằng chỉ khi được nâng lên tầm khái niệm, các thao tác toán học mới trở thành những công cụ tư duy thật sự mạnh mẽ. Câu chuyện sắp kể về lý thuyết Galois có thể xem như một minh chứng.
>
> Để hiểu bài viết này, người đọc cần một số kiến thức cơ bản về đại số tuyến tính, trong đó đặc biệt quan trọng là khái niệm chiều của không gian vector.

## 1. Lịch sử của bài toán

Vào thế kỷ thứ bảy trước công nguyên, lời giải cho phương trình bậc hai tổng quát

$$x^2 + ax + b = 0, \qquad (3.1)$$

đã được nhà toán học Brahmagupta, người Ấn Độ, trình bày một cách tường minh ở dạng

$$x = \frac{-a \pm \sqrt{d}}{2}, \qquad (3.2)$$

với $$d = a^2 - 4b$$ là biệt thức của phương trình bậc hai.

Trước đó, từ khoảng thế kỷ 20 trước công nguyên, người Babylon đã tìm lời giải hình học cho bài toán tương đương tìm hai cạnh của hình chữ nhật biết trước chu vi và diện tích của nó. Dấu vết của những phương pháp hình học khác nhau để giải phương trình bậc hai đã được phát hiện trong hầu hết các nền văn minh cổ đại từ Babylon, Ai Cập, Hy Lạp, Ấn Độ, Trung Hoa...

Phương trình bậc ba tổng quát cũng được người Babylon nghiên cứu. Người Hy Lạp cổ đại đã thử xây dựng nghiệm phương trình bậc ba bằng thước kẻ và compa nhưng không thành công. Nhà toán học Trung Hoa Wang Xiaotong đưa ra lời giải cho 27 phương trình bậc ba khác nhau, nhưng không đưa ra phương pháp để giải phương trình bậc ba tổng quát.

Đáng kể nhất là phát hiện của nhà thơ người Ba Tư Omar Khayyam sống vào thế kỷ mười một. Ông chứng minh rằng có thể xây dựng nghiệm phương trình bậc ba bằng cách lấy giao hai đường conic. Ngoài ra, ông phát biểu rằng không thể xây dựng nghiệm phương trình bậc ba chỉ bằng thước kẻ và compa. Omar Khayyam không đưa ra một công thức cho nghiệm của phương trình bậc ba giống như công thức (3.2) cho phương trình bậc hai.

Phải chờ đến thời kỳ phục hưng, nhà toán học Tartaglia, sống ở Ý vào thế kỷ thứ mười sáu, mới đưa ra công thức tổng quát đầu tiên cho nghiệm của phương trình bậc ba

$$ax^3 + bx^2 + cx + d = 0, \qquad (3.3)$$

ở dạng

$$x = -\frac{1}{3a}\left(b + C + \frac{\Delta_0}{C}\right), \qquad (3.4)$$

trong đó

$$C = \sqrt[3]{\frac{\Delta_1 + \sqrt{\Delta_1^2 - 4\Delta_0^3}}{2}}, \qquad (3.5)$$

với $$\Delta_0, \Delta_1$$ là các đa thức tường minh với biến số $$a, b, c, d$$.

Lời giải cho phương trình bậc ba quả là rắc rối, nhưng lời giải cho phương trình bậc bốn của Ferrari còn rắc rối hơn nhiều. Nhà toán học Joseph Lagrange, người Ý, là người đưa ra một phương pháp chung để giải cả phương trình bậc ba và bậc bốn. Phương pháp của Lagrange dựa trên khái niệm giải thức mà chúng ta sẽ xem xét kỹ lưỡng.

Ruffini đã nghiên cứu phương pháp của Lagrange và nhận thấy rằng nó không thể mở rộng ra cho phương trình có bậc năm và bậc cao hơn nữa.

Abel là người đầu tiên đưa ra chứng minh chặt chẽ và khẳng định phương trình bậc năm tổng quát không thể giải được bằng căn thức. Định lý Abel–Ruffini cũng được Galois, một nhà toán học người Pháp, chứng minh một cách độc lập. Nhưng ông đi xa hơn Abel và đưa ra một khái niệm có tính chất cách mạng, đó là nhóm Galois.

## 2. Về phát biểu của bài toán

Bài toán ta quan tâm chính là việc biểu diễn nghiệm của phương trình đa thức

$$a_0 x^n + a_1 x^{n-1} + \dots = 0, \qquad (3.6)$$

dưới dạng một biểu thức với biến số $$a_0, a_1, \dots$$, mà trong đó ta được quyền dùng bốn phép toán thông thường và căn thức.

Để hiểu rõ thế nào là biểu diễn được dưới dạng một biểu thức như thế, ta sẽ cần khái niệm trường và mở rộng trường. Ví dụ như các biểu thức với biến số $$a_0, a_1, \dots, a_n$$ mà chỉ dùng bốn phép toán thông thường và với hệ số hữu tỉ, là trường sinh ra bởi $$a_0, a_1, \dots, a_n$$.

Câu hỏi biểu diễn nghiệm bằng căn thức thực ra vẫn không chuẩn. Thật vậy phương trình bậc $$n$$ có thể có tới $$n$$ nghiệm cho nên để hết mập mờ cần làm rõ ta muốn biểu diễn nghiệm nào trong số $$n$$ nghiệm đó. Dĩ nhiên trong công thức (3.2), dấu $$\pm$$ cho phép ta biểu diễn cả hai nghiệm của (3.1). Trong khi đó, công thức của Tartaglia (3.5) dường như cho ta sáu nghiệm khác nhau của phương trình bậc ba, cái rõ ràng là không thể.

Thực ra ta không có cách nào để chọn một trong $$n$$ nghiệm của phương trình (3.6). Khái niệm nhóm Galois sinh ra chính là để lượng hoá sự mập mờ này. Ngược lại, như ta sẽ phân tích, cấu trúc của nhóm Galois sẽ quyết định việc phương trình (3.6) có thể giải được bằng căn thức hay không.

## 3. Mở rộng bậc hai

Để giải phương trình bậc hai (3.1), ta thực hiện phép đổi biến $$y = x + \frac{a}{2}$$. Sau khi đổi biến, phương trình (3.1) được quy về dạng đơn giản hơn

$$y^2 - d = 0. \qquad (3.7)$$

Ta có thể coi đây là một cái mẹo để quy phương trình bậc hai tổng quát (3.1) về phương trình bậc hai rút gọn (3.7).

Ta cũng có thể thay đổi quan điểm: Không quan tâm đến việc tìm ra dạng chính xác (3.2) của nghiệm nữa, mà chỉ quan tâm đến việc nghiệm có thể biểu diễn dưới dạng biểu thức đại số của $$\sqrt{d}$$. Lập luận có thể sẽ phức tạp hơn, nhưng sẽ mở ra cho ta một tầm nhìn mới.

Để làm đơn giản vấn đề, giả sử các hệ số $$a, b$$ là số hữu tỉ. Ta biết rằng trong $$\mathbb{C}$$, phương trình (3.1) có hai nghiệm. Ta sẽ ký hiệu $$\alpha_1 \in \mathbb{C}$$ là một trong hai nghiệm của nó. Giả sử $$\alpha_1 \notin \mathbb{Q}$$, khi đó tập các số phức có dạng

$$L = \{m + n\alpha_1 \mid m, n \in \mathbb{Q}\},$$

là một không gian vector hai chiều trên $$\mathbb{Q}$$. Từ đẳng thức

$$\alpha_1^2 = -(a\alpha_1 + b),$$

ta suy ra rằng nếu $$u, v \in L$$ thì $$uv \in L$$. Ta cũng có thể chứng minh rằng nếu $$u \in L - \{0\}$$, thì $$u^{-1} \in L$$. Như vậy $$L$$ là một trường con của $$\mathbb{C}$$. Nếu xem như không gian vector trên $$\mathbb{Q}$$, nó có chiều bằng $$2$$. Vì thế ta nói rằng $$L$$ là một *mở rộng bậc hai* của $$\mathbb{Q}$$.

Ta để ý thấy nghiệm còn lại, ký hiệu là $$\alpha_2$$, của đa thức

$$P = x^2 + ax + b,$$

cũng nằm trong $$L$$. Thật vậy, đa thức bậc hai $$P$$ đã có một nghiệm $$\alpha_1 \in L$$, nghiệm còn lại $$\alpha_2$$ cũng phải nằm trong $$L$$ và cũng không là số hữu tỉ. Nói cách khác, mở rộng bậc hai sinh bởi $$\alpha_1$$, trùng với mở rộng bậc hai sinh bởi $$\alpha_2$$:

$$\{m + n\alpha_2 \mid m, n \in \mathbb{Q}\}.$$

Suy từ (3.2) ra thì cả mở rộng bậc hai sinh bởi $$\alpha_1$$ hay $$\alpha_2$$ đều trùng với mở rộng bậc hai sinh bởi căn bậc hai của biệt thức

$$\mathbb{Q}[\sqrt{d}] = \{m + n\sqrt{d} \mid m, n \in \mathbb{Q}\}. \qquad (3.8)$$

Đây cũng là một cách để diễn đạt việc cả $$\alpha_1$$ và $$\alpha_2$$ đều có thể viết được dưới dạng $$m + n\sqrt{d}$$ với $$m, n \in \mathbb{Q}$$.

**Định lý 3.1.** *Cho $$P \in \mathbb{Q}[x]$$ là một đa thức bậc hai bất khả quy, $$L$$ là mở rộng bậc hai của $$\mathbb{Q}$$ sinh bởi một trong các nghiệm của $$P$$. Khi đó $$L = \mathbb{Q}[\sqrt{d}]$$ với $$d = a^2 - 4b$$.*

Dễ thấy rằng, nếu $$L$$ là mở rộng bậc hai của $$\mathbb{Q}$$, khi đó mỗi phần tử $$\alpha \in L - \mathbb{Q}$$ là nghiệm của một phương trình bất khả quy bậc hai nào đó. Vì thế ta có thể phát biểu lại định lý trên ở dạng cô đọng hơn:

**Định lý 3.2.** *Mọi mở rộng bậc hai của $$\mathbb{Q}$$ đều có dạng $$L = \mathbb{Q}[\sqrt{d}]$$ với $$d$$ là một số hữu tỉ nào đó.*

Mở rộng ra phương trình bậc cao hơn, ta có thể định nghĩa rành rọt khái niệm phương trình giải được bằng căn thức.

## 4. Phương trình giải được bằng căn thức

Từ nay trở đi, ta sẽ thay trường các số hữu tỉ bởi một trường $$K$$ bất kỳ. Thay cho trường các số phức, ta cho trước một trường đóng đại số $$\overline{K}$$ chứa $$K$$. Xin nhắc lại rằng trường $$\overline{K}$$ được gọi là đóng đại số nếu mọi đa thức $$P \in \overline{K}[x]$$ bậc $$n$$ đều có đúng $$n$$ nghiệm trong $$\overline{K}$$, nếu ta đếm cả bội. Ta sẽ chỉ xét tới các mở rộng của $$K$$ chứa trong $$\overline{K}$$.

Đa thức bậc $$n$$

$$P = x^n + a_1 x^{n-1} + \dots + a_n \in K[x],$$

được gọi là bất khả quy nếu nó không thể phân tích được thành tích của hai đa thức có bậc nhỏ hơn. Giả sử $$P$$ là một đa thức bậc $$n$$ bất khả quy. Với mỗi nghiệm $$\alpha \in \overline{K}$$ của $$P$$, ta đặt

$$K[\alpha] = \{m_0 + m_1 \alpha + \dots + m_{n-1} \alpha^{n-1} \mid m_0, \dots, m_{n-1} \in K\}. \qquad (3.9)$$

Sử dụng đẳng thức $$\alpha^n = -(a_1 \alpha^{n-1} + \dots + a_n)$$, ta chứng minh được rằng nếu $$u, v \in K[\alpha]$$ thì $$uv \in K[\alpha]$$. Ngoài ra, nếu $$u \in K[\alpha] - \{0\}$$ thì $$u^{-1} \in K[\alpha]$$. Nói cách khác, $$K[\alpha]$$ là một trường con của $$\overline{K}$$. Sử dụng giả thiết $$P$$ là đa thức bất khả quy, ta chứng minh được rằng $$K[\alpha]$$, xem như không gian vector trên trường $$K$$, có chiều bằng $$n$$. Nói cách khác, $$K[\alpha]$$ là một mở rộng bậc $$n$$ của $$K$$.

Ta nói nghiệm $$\alpha$$ có thể biểu diễn được bằng biểu thức đại số với căn thức nếu tồn tại một chuỗi mở rộng trường liên tiếp

$$K = K_0 \subset K_1 \subset K_2 \subset \dots \subset K_r, \qquad (3.10)$$

sao cho với mọi $$i \in \{1, 2, \dots, r\}$$, $$K_i$$ là một mở rộng bậc $$n_i$$ của $$K_{i-1}$$ có dạng

$$K_i \simeq K_{i-1}[x]/(x^{n_i} - \beta_i),$$

và sao cho $$K[\alpha] \subset K_r$$.

Khái niệm mở rộng trường đã cho phép ta phát biểu rành rọt câu hỏi liệu nghiệm $$\alpha$$ của $$P$$ có thể biểu diễn dưới dạng tổ hợp đại số và căn thức hay không. Nó còn cho phép ta đặt ra những câu hỏi khác, sâu sắc hơn, về nghiệm của đa thức.

## 5. Phụ thuộc đại số giữa các nghiệm

Như ở trên, ta vẫn ký hiệu $$P \in K[x]$$ là một đa thức bất khả quy bậc $$n$$, và $$\alpha$$ là một nghiệm của $$P$$ trong $$\overline{K}$$, $$K[\alpha]$$ là mở rộng bậc $$n$$ của $$K$$ bao gồm các tổ hợp đại số của $$\alpha$$ như (3.9).

Khác với trường hợp bậc 2, khi $$n \ge 3$$, nếu $$\alpha_1$$ và $$\alpha_2$$ là hai nghiệm khác nhau của $$P$$, các trường con $$K[\alpha_1]$$ và $$K[\alpha_2]$$ của $$\overline{K}$$, có thể là khác nhau, như ta thấy trong ví dụ sau đây.

Xét trường hợp $$K = \mathbb{Q}$$ và đa thức $$P = x^3 - 2$$. Nếu $$\alpha \in \overline{K}$$ là một nghiệm của $$P$$ thì hai nghiệm còn lại sẽ là $$j\alpha$$ và $$j^2 \alpha$$. Ở đây ta sử dụng ký hiệu

$$j = \cos \frac{2\pi}{3} + i \sin \frac{2\pi}{3}, \qquad (3.11)$$

là căn bậc ba nguyên sơ của đơn vị. Dễ thấy $$\mathbb{Q}[\alpha] \neq \mathbb{Q}[j\alpha]$$ vì nếu dấu bằng xảy ra thì ta sẽ có $$j \in \mathbb{Q}[\alpha]$$. Mặt khác, mở rộng $$\mathbb{Q}[j]$$ là mở rộng bậc 2 của $$\mathbb{Q}$$ vì $$j$$ là nghiệm của đa thức bậc hai $$x^2 + x + 1$$, cho nên nó không thể nằm trong một mở rộng bậc ba. Thật vậy, nếu $$\mathbb{Q}[j] \subset \mathbb{Q}[\alpha]$$ thì $$\mathbb{Q}[\alpha]$$ sẽ là một không gian vector trên trường $$\mathbb{Q}[j]$$, cho nên chiều của nó như không gian vector trên $$\mathbb{Q}$$ phải là một số chẵn. Trong trường hợp này, các mở rộng bậc ba ứng với 3 nghiệm của $$P = x^3 - 2$$ là đôi một khác nhau:

$$\mathbb{Q}[\alpha] \neq \mathbb{Q}[j\alpha] \neq \mathbb{Q}[j^2 \alpha]. \qquad (3.12)$$

Khi $$K = \mathbb{Q}[j]$$, $$P = x^3 - 2$$ vẫn là đa thức bậc ba bất khả quy trong $$K[x]$$. Nhưng khi đó các mở rộng bậc ba của $$K$$ ứng với 3 nghiệm của $$P = x^3 - 2$$ là trùng nhau:

$$K[\alpha] = K[j\alpha] = K[j^2 \alpha]. \qquad (3.13)$$

Ta nhận thấy ở trường hợp đầu, $$\alpha$$ và $$j\alpha$$ không phụ thuộc đại số với nhau so với trường cơ sở $$K = \mathbb{Q}$$. Nói cách khác $$j\alpha$$ không thể biểu diễn được như tổ hợp đại số của $$\alpha$$ với hệ số hữu tỉ. Tuy vậy, nếu ta mở rộng trường cơ sở thành $$K = \mathbb{Q}[j]$$, thì $$\alpha$$ và $$j\alpha$$ trở nên phụ thuộc đại số.

Ví dụ này đưa ta đến với khái niệm *trường phân rã* của một đa thức bất khả quy. Trường phân rã của một đa thức là công cụ để đo sự phụ thuộc đại số giữa các nghiệm của nó. Trường phân rã sẽ lớn nếu các nghiệm có ít quan hệ đại số, trường phân rã sẽ nhỏ nếu các nghiệm có nhiều quan hệ đại số.

Đa thức bất khả quy $$P \in K[x]$$ bậc $$n$$ được gọi là *tách được* nếu nó có $$n$$ nghiệm đôi một khác nhau trong $$\overline{K}$$. Trong trường hợp đặc số không, mọi đa thức bất khả quy đều tách được. Trong trường hợp đặc số $$p > 0$$, có những đa thức bất khả quy nhưng không tách được. Trong bài này, ta sẽ chỉ xét đến những đa thức bất khả quy tách được.

Cho $$P \in K[x]$$ là một đa thức bất khả quy bậc $$n$$ tách được có hệ số đầu bằng một. Ta ký hiệu $$\alpha_1, \alpha_2, \dots, \alpha_n \in \overline{K}$$ là các nghiệm của $$P$$, và gọi trường phân rã của $$P$$ là trường con của $$\overline{K}$$ sinh bởi $$\alpha_1, \alpha_2, \dots, \alpha_n$$. Trong vành đa thức $$L[x]$$, đa thức $$P$$ phân rã hoàn toàn

$$P = (x - \alpha_1) \dots (x - \alpha_n),$$

thành tích các thừa số bậc một.

Để làm rõ ý này, ta thực hiện một khảo sát. Ký hiệu $$L$$ là trường phân rã của $$P$$, khi đó $$L$$ là trường con cực tiểu chứa tất cả các trường con $$K[\alpha_1], K[\alpha_2], \dots, K[\alpha_n]$$, còn gọi là *compositum* của $$K[\alpha_1], K[\alpha_2], \dots, K[\alpha_n]$$. Ký hiệu $$L_i$$ là compositum của $$K[\alpha_1], K[\alpha_2], \dots, K[\alpha_i]$$, khi đó ta có chuỗi mở rộng trường liên tiếp

$$K = L_0 \subset L_1 \subset \dots \subset L_n = L.$$

Ký hiệu $$l_i$$ là bậc của mở rộng $$L_i / L_{i-1}$$. Trường phân rã $$L$$ là mở rộng bậc $$l_1 l_2 \dots l_n$$ của $$K$$. Các số nguyên $$l_1, l_2, \dots, l_n$$ phản ánh mức độ phụ thuộc đại số giữa các nghiệm $$\alpha_1, \alpha_2, \dots, \alpha_n$$. Ta có thể khảo sát chúng tuần tự như sau:

- Vì $$P$$ là một đa thức bất khả quy bậc $$n$$ cho nên $$L_1$$ là mở rộng bậc $$l_1 = n$$ của $$L_0$$.
- Xét mở rộng tiếp theo $$L_2 / L_1$$. Đa thức $$P$$ xem như phần tử của $$L_1[x]$$ không còn bất khả quy nữa, mà có thể phân tích được thành

  $$P = (x - \alpha_1) Q.$$

  Thành phần $$Q$$ có thể là đa thức bất khả quy, có thể không.
- Nếu $$Q$$ là một đa thức bất khả quy, bậc $$n - 1$$, thì $$L_2$$ sẽ là một mở rộng bậc $$l_2 = n - 1$$ của $$L_1$$. Trong trường hợp này, $$\alpha_1$$ và $$\alpha_2$$ không có quan hệ đại số gì với nhau.
- Nếu $$Q \in L_1[x]$$ không phải đa thức bất khả quy, ta có thể phân tích nó thành $$Q = Q_2 Q_3$$ với $$Q_2$$ là đa thức bất khả quy có nghiệm là $$\alpha_2$$. Khi đó $$L_2$$ là mở rộng của $$L_1$$ có bậc $$l_2$$ bằng với bậc của đa thức $$Q_2$$. Trong trường hợp này $$\alpha_1$$ và $$\alpha_2$$ có phụ thuộc đại số.
- Tiếp tục với mở rộng $$L_3 / L_2 \dots$$

Qua khảo sát này ta thấy $$l_1 > l_2 > \dots$$ là một dãy số nguyên giảm thật sự và từ đó suy ra $$l_1 \dots l_n \le n!$$. Dãy số này đo mức độ phụ thuộc đại số giữa các nghiệm $$\alpha_1, \alpha_2, \dots, \alpha_n$$ của $$P$$.

## 6. Nhóm Galois của một đa thức

Cho $$P \in K[x]$$ là một đa thức bất khả quy bậc $$n$$ tách được. Nghiệm của nó trong $$\overline{K}$$ là $$\alpha_1, \alpha_2, \dots, \alpha_n$$ đôi một khác nhau. Ta ký hiệu $$L$$ là trường phân rã, trường con của $$\overline{K}$$ sinh ra bởi $$\alpha_1, \alpha_2, \dots, \alpha_n$$.

Nhóm Galois $$\Gamma_{L/K}$$ là nhóm các tự đẳng cấu mở rộng $$L/K$$: Các tự đẳng cấu của mở rộng $$L/K$$ là các song ánh $$\sigma : L \to L$$ bảo toàn cấu trúc vành và cấu trúc không gian vector của $$L$$ trên trường $$K$$. Nếu không có nguy cơ nhầm lẫn, ta viết giản lược chỉ số và ngầm hiểu $$\Gamma = \Gamma_{L/K}$$. Để nhấn mạnh sự phụ thuộc vào $$P$$, chúng ta cũng sẽ gọi $$\Gamma$$ là *nhóm Galois* của đa thức $$P$$.

Cho $$\sigma \in \Gamma$$ và $$\alpha \in L$$ là một nghiệm của $$P$$, khi đó $$\sigma(\alpha)$$ cũng là một nghiệm của $$P$$. Vì vậy nhóm Galois $$\Gamma$$ tác động lên tập hợp các nghiệm của $$P$$. Với ký hiệu đã chọn $$\{\alpha_1, \dots, \alpha_n\}$$, các nghiệm của $$P$$ đã được đánh số, tác động của $$\Gamma$$ lên chúng được cho bởi đồng cấu nhóm

$$\rho_P : \Gamma \to \Upsilon_n$$

vào trong nhóm các hoán vị cấp $$n$$.

**Định lý 6.1.** *Đồng cấu $$\rho_P : \Gamma \to \Upsilon_n$$ là đơn ánh. Tác động của $$\Gamma$$ lên tập $$\{1, 2, \dots, n\}$$ là tác động bắc cầu. Số phần tử của $$\Gamma$$ đúng bằng với bậc của mở rộng $$L/K$$.*

Chứng minh khẳng định thứ nhất không khó. Nếu $$\sigma$$ nằm trong hạch của $$\rho_P$$, thì $$\sigma(\alpha_i) = \alpha_i$$ với mọi nghiệm của $$P$$. Trong hoàn cảnh này, $$\sigma$$ tác động tầm thường lên toàn bộ $$L$$ vì $$L$$ được sinh ra bởi $$\alpha_1, \alpha_2, \dots, \alpha_n$$.

Chứng minh khẳng định thứ hai và thứ ba khó hơn một chút. Trước hết ta chứng minh rằng mọi đồng cấu $$K$$-đại số $$\xi : L \to \overline{K}$$ đều có ảnh là $$L$$. Thật vậy mọi đồng cấu như vậy đều bảo toàn tập $$\{\alpha_1, \alpha_2, \dots, \alpha_n\}$$, mà tập này sinh ra $$L$$, cho nên $$\xi(L) = L$$. Như vậy ta đã chứng minh rằng

$$\mathrm{Aut}_K(L) = \mathrm{Hom}_K(L, \overline{K}). \qquad (3.14)$$

Để chứng minh khẳng định thứ ba, ta chỉ còn cần chứng minh rằng

$$\lvert \mathrm{Hom}_K(L, \overline{K}) \rvert = \deg_K(L). \qquad (3.15)$$

Một mở rộng hữu hạn $$L$$ của $$K$$ gọi là *mở rộng tách được* nếu nó thoả mãn tính chất này.

Nếu $$L = K[x]/P$$ với $$P \in K[x]$$ là một đa thức bất khả quy bậc $$n$$ tách được thì $$L$$ là mở rộng tách được. Thật vậy, trong trường hợp này, cho một đồng cấu $$\sigma : L \to \overline{K}$$ tương đương với cho $$\sigma(x)$$ là một nghiệm của $$P$$ trong $$\overline{K}$$ và có đúng $$n$$ nghiệm khác nhau như vậy.

Có thể chứng minh được rằng compositum của mở rộng tách được $$K_1, K_2, \dots, K_n$$ với $$K \subset K_i \subset \overline{K}$$ là mở rộng tách được.[^1] Vì thế, trường phân rã của một đa thức tách được là một mở rộng tách được.

Ta quay lại chứng minh khẳng định thứ hai: Tác động của $$\Gamma$$ lên tập các nghiệm $$\{\alpha_1, \alpha_2, \dots, \alpha_n\}$$ là tác động bắc cầu. Ta sẽ chứng minh tồn tại $$\sigma \in \mathrm{Aut}_K(L)$$ sao cho $$\sigma(\alpha_1) = \alpha_2$$. Trước hết ta có đẳng cấu $$\sigma : K[\alpha_1] \to K[\alpha_2]$$ cho bởi $$\alpha_1 \mapsto \alpha_2$$ vì $$\alpha_1$$ và $$\alpha_2$$ có cùng đa thức cực tiểu là $$P$$. Ta cần chứng minh rằng $$\sigma$$ có thể thác triển thành một tự đẳng cấu $$\sigma : L \to L$$.

Để kết thúc chứng minh, ta cần sử dụng thêm một tính chất nữa của mở rộng tách được: Nếu $$L/K$$ là một mở rộng tách được, thì tồn tại $$\beta \in L$$ là phần tử sinh của $$L$$. Nói cách khác tồn tại $$\beta \in L$$ sao cho $$L = K[\beta]$$.[^2]

Mở rộng $$L/K[\alpha_1]$$ cũng là mở rộng tách được, cho nên tồn tại $$\beta_1 \in L$$ sao cho $$L = K[\alpha_1][\beta_1]$$. Ta có thể phát triển

$$\sigma : K[\alpha_1] \to K[\alpha_2],$$

thành một đồng cấu có dạng

$$\sigma : K[\alpha_1][\beta_1] \to K[\alpha_2][\beta_2],$$

với $$\beta_2 \in \overline{K}$$ được lựa chọn thích hợp. Sử dụng (3.14), ta có

$$K[\alpha_2][\beta_2] = L,$$

và $$\sigma$$ là một tự đẳng cấu của $$L$$ như ta mong muốn.

Ta có thể tóm tắt các thông tin trong mục này như sau. Mỗi đa thức bất khả quy $$P$$ ứng một nhóm Galois $$\Gamma$$. Nếu các nghiệm của $$P$$ trong $$\overline{K}$$ được đánh số thì có thể coi $$\Gamma$$ như một nhóm con của nhóm đối xứng cấp $$n$$, có tác động bắc cầu lên tập $$\{1, 2, \dots, n\}$$. Số phần tử của $$\Gamma$$ đúng bằng bậc của trường phân rã.

## 7. Tương ứng Galois

Như ta đã thấy trong mục trước, nếu $$L$$ là trường phân rã của đa thức bất khả quy tách được $$P \in K[x]$$, thì mở rộng $$L/K$$ có tính chất số phần tử của nhóm $$\mathrm{Aut}_K(L)$$ đúng bằng với bậc của mở rộng. Mở rộng $$L/K$$ được gọi là *mở rộng Galois* nếu tính chất này được thoả mãn. Trường phân rã của một đa thức bất khả quy luôn luôn là mở rộng Galois.

Mở rộng $$L/K$$ gọi là mở rộng tách được nếu tồn tại một đa thức bất khả quy $$P \in K[x]$$ tách được sao cho $$L \simeq K[x]/(P)$$, tất nhiên có thể có nhiều đa thức $$P$$ như thế. Dễ thấy nếu $$L = K[x]/(P)$$ là mở rộng tách được như trên và là mở rộng Galois, thì $$L$$ là trường phân rã của $$P$$. Nói cách khác mở rộng Galois là trường phân rã của một đa thức nào đó. Mặt khác, nó có thể đồng thời là trường phân rã của nhiều đa thức khác nhau.

Không phải mở rộng nào cũng là mở rộng Galois. Quay lại ví dụ (3.12) mở rộng bậc ba $$\mathbb{Q}[\alpha]$$ của $$\mathbb{Q}$$, với $$\alpha$$ là một nghiệm của $$x^3 - 2$$. Nếu $$\sigma \in \mathrm{Aut}_{\mathbb{Q}}(\mathbb{Q}[\alpha])$$ thì $$\sigma(\alpha)$$ cũng phải là một nghiệm của $$x^3 - 2$$. Theo (3.12) thì $$\sigma$$ không thể là một tự đẳng cấu của $$\mathbb{Q}[\alpha]$$ trừ trường hợp $$\sigma = 1$$. Nói cách khác $$\mathbb{Q}[\alpha]$$ không phải mở rộng Galois.

Ngược lại, theo (3.13) thì $$K[\alpha]/K$$ là mở rộng Galois với $$K = \mathbb{Q}[j]$$ với $$j$$ là căn nguyên sơ bậc ba của đơn vị (3.11). Tổng quát hơn:

**Định lý 7.1.** *Nếu $$x^n - a \in K[x]$$ là một đa thức bất khả quy tách được, khi đó nếu $$K$$ chứa căn nguyên sơ bậc $$n$$ của đơn vị, thì với mọi nghiệm $$\alpha \in \overline{K}$$ của đa thức $$x^n - a$$, mở rộng $$L = K[\alpha]$$ của $$K$$ là mở rộng Galois.*

Các mở rộng trung gian giữa $$K$$ và $$L$$ có thể được phân loại dựa vào $$\Gamma$$. Đây thường được coi là mệnh đề quan trọng nhất trong lý thuyết Galois, và được gọi là *tương ứng Galois*. Vấn đề cái gì quan trọng nhất luôn luôn có thể bàn cãi.

**Định lý 7.2.** *Mỗi mở rộng trung gian $$K \subset L' \subset L$$ ứng với một nhóm con $$\Gamma'$$ của $$\Gamma$$ bao gồm các phần tử $$\gamma \in \Gamma$$ tác động lên $$L'$$ như một ánh xạ $$L'$$-tuyến tính. Tương ứng ngược lại được cho bởi $$L' = L^{\Gamma'}$$. Hơn nữa, $$L'$$ là mở rộng Galois của $$K$$ khi và chỉ khi $$\Gamma'$$ là nhóm con chuẩn tắc của $$\Gamma$$.[^3] Trong trường hợp đó, ta có $$\Gamma_{L'/K} = \Gamma/\Gamma'$$.*

Trong mục 5, ta đã khảo sát trường phân rã $$L$$ của một đa thức bất khả quy $$P \in K[x]$$ thông qua chuỗi mở rộng liên tiếp

$$K = L_0 \subset L_1 \subset L_2 \subset \dots \subset L_n = L,$$

với $$L_i$$ là compositum của $$K[\alpha_1], K[\alpha_2], \dots, K[\alpha_i]$$. Chuỗi mở rộng tương ứng với chuỗi các nhóm con của $$\Gamma$$

$$\Gamma = \Gamma_0 \supset \Gamma_1 \supset \dots \supset \Gamma_n = 0. \qquad (3.16)$$

Có thể chứng minh được rằng $$\Gamma_i = \Gamma \cap \Upsilon_{n-i}$$ với mọi $$i = 1, 2, \dots, n$$, trong đó $$\Upsilon_{n-i}$$ là nhóm con các phần tử của $$\Upsilon_n$$ cố định các phần tử $$1, 2, \dots, i$$ trong tập $$\{1, 2, \dots, n\}$$.

Các nhóm con $$\Gamma_1, \Gamma_2, \dots$$ nói chung không phải là nhóm con chuẩn tắc của $$\Gamma$$, và $$L_1, L_2, \dots$$ không phải là mở rộng Galois của $$K$$. Trong một mục sau, mục 8, chúng ta sẽ khảo sát kỹ trường hợp chuỗi mở rộng Galois.

## 8. Tiêu chuẩn để giải được phương trình bằng căn thức

Xét ví dụ cho bởi chuỗi các mở rộng căn thức như ở (3.10)

$$K = K_0 \subset K_1 \subset \dots \subset K_r, \qquad (3.17)$$

với $$K_i \simeq K_{i-1}[x]/(x^{n_i} - \beta_i)$$. Giả thiết rằng $$K$$ chứa các căn nguyên sơ của đơn vị bậc $$n_1, n_2, \dots, n_r$$. Khi đó với mọi $$i$$, $$K_i$$ là mở rộng Galois của $$K_{i-1}$$, và từ đó ta có thể suy ra $$K_r$$ là mở rộng Galois của $$K$$. Ký hiệu $$\Gamma_i = \Gamma_{K_r/K_i}$$, ta sẽ có chuỗi các nhóm con chuẩn tắc như sau:

$$\Gamma = \Gamma_0 \supset \Gamma_1 \supset \Gamma_2 \supset \dots$$

với

$$\Gamma_{i-1}/\Gamma_i = \Gamma_{K_i/K_{i-1}} \simeq \mathbb{Z}/n_i\mathbb{Z}.$$

Nói cách khác, nhóm $$\Gamma$$ là *nhóm giải được*.

**Định lý 8.1.** *Cho $$P \in K[x]$$ là một đa thức bất khả quy bậc $$n$$ tách được với hệ số trong trường $$K$$ có căn nguyên sơ của đơn vị ở mọi cấp $$r \le n$$. Điều kiện cần và đủ để nghiệm của $$P$$ có thể biểu diễn như một biểu thức đại số với căn thức là nhóm Galois của $$P$$ là nhóm giải được.*

Cho $$\alpha \in \overline{K}$$ là một nghiệm của $$P$$. Như đã phân tích trong mục 4, $$\alpha$$ biểu diễn được dưới dạng biểu thức đại số có căn thức tương đương với việc tồn tại một chuỗi mở rộng liên tiếp như (3.17), với $$K_i \simeq K_{i-1}[x]/(x^{n_i} - \beta_i)$$, và $$K[\alpha] \subset K_r$$. Vì trường phân rã $$L$$ của $$P$$ là mở rộng Galois nhỏ nhất chứa $$K[\alpha]$$ cho nên:

$$K \subset L \subset K_r.$$

Điều này kéo theo $$\Gamma_P = \Gamma_{L/K}$$ là thương của $$\Gamma$$. Với điều kiện trường cơ sở $$K$$ chứa đủ căn nguyên sơ của đơn vị, ta đã chỉ ra ở trên là $$\Gamma$$ là nhóm giải được. Vì vậy nhóm Galois $$\Gamma_P$$ của đa thức $$P$$ cũng là nhóm giải được. $$\Gamma_P$$ là nhóm giải được là điều kiện cần để $$\alpha$$ biểu diễn được như một biểu thức đại số với căn thức.

Để chứng minh điều kiện này cũng là điều kiện đủ, ta cần chứng minh rằng nếu $$K$$ là một trường có nghiệm nguyên sơ cấp $$n$$ của đơn vị và nếu $$L/K$$ là mở rộng Galois có nhóm Galois đẳng cấu với $$\mathbb{Z}/n\mathbb{Z}$$, thì tồn tại $$\beta \in K$$ để sao cho

$$L \simeq K[x]/(x^n - \beta).$$

Giả sử mở rộng $$L$$ là trường phân rã của một đa thức bất khả quy $$P \in K[x]$$ có bậc $$n$$. Nếu $$\alpha_1, \alpha_2, \dots, \alpha_n$$ là các nghiệm của $$P$$ ở trong $$\overline{K}$$ thì $$L$$ là mở rộng của $$K$$ sinh bởi các nghiệm này.

Chọn một phần tử sinh $$\sigma$$ của nhóm Galois $$\Gamma_{L/K} = \mathbb{Z}/n\mathbb{Z}$$. Vì tác động của $$\Gamma_{L/K}$$ lên tập $$\{\alpha_1, \alpha_2, \dots, \alpha_n\}$$ là tác động bắc cầu, cho nên $$\sigma$$ tương ứng với một hoán vị $$n$$-chu trình. Ta có thể giả sử

$$\sigma(\alpha_1) = \alpha_2, \quad \sigma(\alpha_2) = \alpha_3, \quad \dots, \quad \sigma(\alpha_n) = \alpha_1.$$

Chọn $$\zeta \in K$$ là một căn nguyên sơ cấp $$n$$ của đơn vị và thiết lập giải thức Lagrange:

$$\xi = \alpha_1 + \zeta\alpha_2 + \dots + \zeta^{n-1}\alpha_n.$$

Lập luận như trong trường hợp $$n = 3$$, ta thấy $$\xi^n = \beta$$ là một phần tử của $$K$$ và từ đó suy ra rằng

$$L \simeq K[x]/(x^n - \beta).$$

Để biết một phương trình có thể giải được bằng căn thức hay không, ta “chỉ cần” biết xem nhóm Galois của nó có thể giải được hay không. Tính nhóm Galois của một đa thức $$P$$ tuỳ ý hoàn toàn không dễ. Quy trình khảo sát trình bày trong mục 5, cho ta một số thông tin về nhóm Galois, trong đó có một chuỗi nhóm con (3.16), nhưng đó thường là những nhóm con không chuẩn tắc. Trong trường hợp của đa thức tổng quát

$$P = x^n + a_1 x^{n-1} + \dots + a_n \in K[x], \qquad (3.18)$$

với $$K = k(a_1, a_2, \dots, a_n)$$ là trường các phân thức với biến số $$a_1, a_2, \dots, a_n$$, lập luận như trong mục 9, ta thấy $$\Gamma_P = \Upsilon_n$$. Như vậy đối với phương trình tổng quát, ta cần tìm hiểu với $$n$$ nào thì nhóm đối xứng $$\Upsilon_n$$ là nhóm giải được. Ta sẽ chỉ ra rằng các nhóm $$\Upsilon_3, \Upsilon_4$$ là giải được và nhờ đó có thể tìm ra công thức biểu diễn nghiệm của phương trình bậc ba và bậc bốn. Trong khi đó $$\Upsilon_n$$ là nhóm không giải được với mọi $$n \ge 5$$.

## 9. Phương trình bậc ba

Lời giải phương trình bậc ba của Tartaglia khá phức tạp và nó giống như một cái gì từ trên trời rơi xuống. Lời giải phương trình bậc bốn của Ferrari còn phức tạp hơn nữa. Sau này, Lagrange đưa ra phương pháp rất đẹp để tìm ra phương pháp chung cho lời giải của Tartaglia, Cardano và Ferrari. Ông sáng tạo ra một công cụ mới, gọi là *resolvent*, mà chúng ta sẽ tạm chuyển ngữ thành “giải thức”.

Để minh hoạ cho công dụng của phương pháp Lagrange, ta sẽ trình bày lời giải phương trình bậc ba tổng quát theo phương pháp này với chút ít hỗ trợ của lý thuyết Galois. Mặc dù phương pháp giải thức của Lagrange có thể diễn giải dễ dàng bằng lý thuyết Galois, ta cũng nên lưu ý là nhóm Galois sinh ra sau phương pháp giải thức Lagrange.

Trong đại số hiện đại, ta có thể gán cho chữ *tổng quát* một nghĩa chính xác: Ta chọn trường cơ sở

$$K = k(a, b, c) \supset R = k[a, b, c],$$

là trường các biểu thức hữu tỉ với biến số $$a, b, c$$ và hệ số nằm trong một trường $$k$$ nào đó. Đa thức bậc ba tổng quát là đa thức

$$P = x^3 + ax^2 + bx + c \in R[x].$$

Ta sẽ giả sử rằng trường $$k$$ có căn nguyên sơ bậc ba của đơn vị. Nói cách khác đa thức $$x^3 - 1 \in k[x]$$ phân rã hoàn toàn thành:

$$x^3 - 1 = (x - 1)(x - j)(x - j^2),$$

với $$j \in k$$ là căn nguyên sơ bậc ba của đơn vị. Lấy ví dụ, ta có thể chọn $$k = \mathbb{Q}[j]$$ với $$j$$ như trong (3.11).

Cho $$\overline{K}$$ là một trường đóng đại số chứa $$K$$, và gọi $$\alpha_1, \alpha_2, \alpha_3$$ là các nghiệm của $$P$$ ở trong $$\overline{K}$$. Trường phân rã của $$P$$:

$$L = k(\alpha_1, \alpha_2, \alpha_3) \supset S = k[\alpha_1, \alpha_2, \alpha_3],$$

là trường các thương của các đa thức có biến số $$\alpha_1, \alpha_2, \alpha_3$$ thoả

$$\begin{aligned}
-a &= \alpha_1 + \alpha_2 + \alpha_3 \\
b &= \alpha_1\alpha_2 + \alpha_2\alpha_3 + \alpha_3\alpha_1 \\
-c &= \alpha_1\alpha_2\alpha_3.
\end{aligned}$$

Có thể chứng minh được rằng $$S$$ là module tự do cấp sáu trên vành $$R$$ và $$L$$ là không gian vector có chiều bằng sáu trên trường $$K$$. Như vậy nhóm Galois $$\Gamma$$ của $$P$$ có sáu phần tử và vì vậy nó chỉ có thể là toàn bộ nhóm đối xứng $$\Upsilon_3$$. Để giải phương trình bậc ba tổng quát, ta sẽ khảo sát nhóm đối xứng $$\Upsilon_3$$. Ta sẽ thể hiện một hoán vị cấp ba như trong ví dụ sau: $$(2, 3, 1)$$ là hoán vị $$1 \to 2, 2 \to 3, 3 \to 1$$. Các phần tử của $$\Upsilon_3$$ có thể được phân loại như sau:

- Phần tử đơn vị $$(1, 2, 3)$$.
- Phần tử có 2-chu trình $$(2, 1, 3), (1, 3, 2), (3, 2, 1)$$.
- Phần tử 3-chu trình $$(2, 3, 1), (3, 1, 2)$$.

Đồng cấu dấu $$\mathrm{sgn} : \Upsilon_3 \to \{\pm 1\}$$ gán cho ba phần tử có 2-chu trình dấu $$-1$$ và gán cho ba phần tử còn lại dấu $$+1$$. Hạch của đồng cấu dấu $$\mathrm{sgn} : \Upsilon_3 \to \{\pm 1\}$$ là nhóm luân phiên $$\Theta_3$$. Nhóm này có 3 phần tử:

$$\Theta_3 = \{(1, 2, 3), (2, 3, 1), (3, 1, 2)\}$$

và đẳng cấu với nhóm xích $$\mathbb{Z}/3\mathbb{Z}$$. Tóm lại ta có dãy khớp

$$0 \to \Theta_3 \to \Upsilon_3 \to \mathbb{Z}/2\mathbb{Z} \to 0 \qquad (3.19)$$

với $$\Theta_3 \simeq \mathbb{Z}/3\mathbb{Z}$$. Nhóm $$\Upsilon_3$$ là nhóm giải được.

Nhóm con $$\Theta_3$$ tương ứng với mở rộng trung gian $$K^+ = L^{\Theta_3}$$ bao gồm các phần tử của $$L$$ cố định dưới tác động của $$\Theta_3$$. Ta có chuỗi các mở rộng liên tiếp

$$K \subset K^+ \subset L,$$

với $$K^+/K$$ là mở rộng Galois cấp hai có nhóm Galois $$\mathbb{Z}/2\mathbb{Z}$$, và $$L/K^+$$ là mở rộng Galois cấp ba có nhóm Galois $$\mathbb{Z}/3\mathbb{Z}$$.

Quá trình biểu diễn nghiệm của phương trình bậc ba tổng quát như biểu thức đại số có căn thức có thể chia thành hai bước:

- Sử dụng dãy khớp (3.19) để xây dựng mở rộng trung gian $$K \subset K^+ \subset L$$ với $$K^+/K$$ là mở rộng Galois cấp hai có nhóm Galois $$\mathbb{Z}/2\mathbb{Z}$$, và $$L/K^+$$ là mở rộng Galois cấp ba có nhóm Galois $$\mathbb{Z}/3\mathbb{Z}$$.
- Biểu diễn các mở rộng trung gian $$K^+/K$$ dưới dạng

  $$K^+ = K[x]/(x^2 - \beta_1),$$

  và $$L/K^+$$ dưới dạng $$L = K^+[x]/(x^3 - \beta_2)$$.

Ta có thể viết tường minh một phần tử của $$K^+$$:

$$\delta = (\alpha_1 - \alpha_2)(\alpha_2 - \alpha_3)(\alpha_3 - \alpha_1).$$

Dễ thấy $$\delta$$ là ổn định dưới tác động của $$\Theta_3$$. Ta cũng để ý ngay thấy $$\delta^2 = -d$$ với

$$d = \prod_{i \neq j} (\alpha_i - \alpha_j),$$

là biệt thức của $$P$$. Biệt thức $$d$$ là một phần tử của $$K$$ và ta có

$$K^+ \simeq K[x]/(x^2 + d). \qquad (3.20)$$

Thật vậy, ta có đồng cấu trường:

$$K[x]/(x^2 + d) \to K^+,$$

xác định bởi $$x \mapsto \delta$$. Vì cả hai vế đều là không gian vector hai chiều trên $$K$$, vì đồng cấu trường luôn là đơn ánh, cho nên nó bắt buộc phải là song ánh.

Nói cách khác, mọi phần tử của $$K^+$$ đều có thể biểu diễn một cách duy nhất dưới dạng $$m + n\delta$$ với $$m, n \in K$$.

Để chứng tỏ phương trình tổng quát bậc ba có thể giải được bằng căn thức, ta chỉ còn cần chứng minh rằng mở rộng $$L/K^+$$ có thể biểu diễn được dưới dạng phương trình

$$L = K^+[x]/(x^3 - \beta),$$

với một phần tử $$\beta \in K^+$$ nào đó. Ký hiệu $$\sigma = (2, 3, 1)$$ là hoán vị tác động lên các nghiệm của $$P$$ như sau: $$\sigma(\alpha_1) = \alpha_2$$, $$\sigma(\alpha_2) = \alpha_3$$ và $$\sigma(\alpha_3) = \alpha_1$$. Giải thức Lagrange có dạng:

$$\xi = \alpha_1 + j\alpha_2 + j^2\alpha_3.$$

Ta nhận thấy rằng:

$$\sigma(\xi) = j^{-1}\xi \quad \text{và} \quad \sigma^2(\xi) = j^{-2}\xi,$$

và từ đó suy ra

$$\beta = \xi \sigma(\xi) \sigma^2(\xi) = \xi^3.$$

Phần tử $$\beta$$ biểu diễn như tích $$\xi \sigma(\xi) \sigma^2(\xi)$$ hiển nhiên có tính ổn định dưới tác động của $$\sigma$$. Vì vậy $$\beta \in K^+$$.

Ta khẳng định rằng

$$L \simeq K^+[x]/(x^3 - \beta). \qquad (3.21)$$

Thật vậy ta có đồng cấu vành

$$\varphi : K^+[x]/(x^3 - \beta) \to L,$$

xác định bởi $$x \mapsto \xi$$ vì $$\xi^3 = \beta$$. Vì $$\sigma(\xi) \neq \xi$$, cho nên $$\xi \notin K^+$$, và ảnh của đồng cấu $$\varphi$$ là một mở rộng trung gian

$$K^+ \subset \mathrm{im}(\varphi) \subset L$$

với $$K^+ \neq \mathrm{im}(\varphi)$$. Ta nhận thấy chiều của $$\mathrm{im}(\varphi)$$ như không gian vector trên $$K^+$$ phải bằng ba vì mở rộng bậc ba $$L$$ không thể chứa trong nó một mở rộng bậc hai.

Nói cách khác, đồng cấu $$\varphi$$ là toàn ánh. Vì không gian nguồn và đích có cùng số chiều, $$\varphi$$ là đẳng cấu. Như vậy mọi phần tử của $$L$$, trong đó có $$\alpha_1, \alpha_2, \alpha_3$$, có thể biểu diễn một cách duy nhất dưới dạng

$$m_0 + m_1 \xi + m_2 \xi^2, \quad \text{với } m_0, m_1, m_2 \in K^+.$$

Bản thân $$\xi$$ thoả mãn phương trình $$\xi^3 = \beta$$ với $$\beta \in K^+$$. Mọi phần tử của $$K^+$$ đều có thể biểu diễn một cách duy nhất dưới dạng $$m + n\delta$$ với $$m, n \in K$$ và $$\delta^2 = -d$$. Chịu khó tường minh hoá các hệ số $$m, n, m_0, m_1, m_2$$, ta sẽ tìm lại được công thức Tartaglia (3.5) cho nghiệm của phương trình bậc ba tổng quát

$$x^3 + ax^2 + bx + c = 0.$$

## 10. Phương trình bậc bốn

**Định lý 10.1.** *Nhóm $$\Upsilon_4$$ là nhóm giải được.*

Ký hiệu $$S$$ là tập $$\{1, 2, 3, 4\}$$ và $$\Psi_2(S)$$ là tập các tập con của $$S$$ có đúng hai phần tử. Tập này có 6 phần tử chia thành ba cặp các tập con đối nhau:

$$\{1, 2\}, \{3, 4\} \qquad \{1, 3\}, \{2, 4\} \qquad \{1, 4\}, \{2, 3\}$$

và gọi $$\Phi_2(S)$$ là tập các cặp tập con đối nhau như trên. Ta có ánh xạ 2-1

$$\Psi_2(S) \to \Phi_2(S). \qquad (3.22)$$

Nhóm $$\Upsilon_4$$ các hoán vị của $$S$$, tác động một cách tương thích lên $$\Phi_2(S)$$ và $$\Psi_2(S)$$. Tác động của $$\Upsilon_4$$ lên $$\Phi_2(S)$$ cho ta một đồng cấu $$\Upsilon_4 \to \Upsilon_3$$. Khảo sát kỹ hơn tác động $$\Upsilon_4$$ lên $$\Phi_2(S)$$ và $$\Psi_2(S)$$ ta có dãy khớp

$$0 \to (\mathbb{Z}/2\mathbb{Z})^2 \to \Upsilon_4 \to \Upsilon_3 \to 0 \qquad (3.23)$$

và từ đó suy ra rằng nhóm $$\Upsilon_4$$ là nhóm giải được.

Bạn đọc có thể dùng giải thức Lagrange để tìm ra biểu thức căn thức cho nghiệm phương trình bậc bốn tổng quát, giống như trường hợp phương trình bậc ba đã trình bày ở mục 9.

## 11. Phương trình bậc năm trở lên

**Định lý 11.1.** *Với mọi $$n \ge 5$$, $$\Upsilon_n$$ không phải là nhóm giải được.*

Nhóm đối xứng $$\Upsilon_n$$ có đồng cấu dấu với hạch là nhóm luân phiên $$\Theta_n$$

$$0 \to \Theta_n \to \Upsilon_n \to \{\pm 1\} \to 0. \qquad (3.24)$$

Có thể chứng minh rằng với mọi $$n \ge 5$$, nhóm luân phiên $$\Theta_n$$ là nhóm đơn, tức là một nhóm không có nhóm con chuẩn tắc, ngoài nhóm tầm thường và chính nó.

Nhóm con chuẩn tắc là hợp của một số lớp liên hợp và số phần tử của nhóm con bằng với tổng số phần tử của một số lớp liên hợp. Mặt khác, tổng số này phải là ước của số phần tử của $$\Theta_5$$. Bằng cách liệt kê tất cả các lớp liên hợp của $$\Theta_5$$ và lực lượng của chúng, ta nhận ra rằng tổng lực lượng của một số lớp liên hợp của $$\Theta_5$$ không thể đúng bằng một ước thực sự của $$60$$. Vì thế nhóm $$\Theta_5$$ không có nhóm con chuẩn tắc nào ngoài chính nó và nhóm tầm thường.

Bạn đọc có thể chứng minh bằng quy nạp rằng $$\Theta_n$$ là nhóm đơn với mọi $$n \ge 5$$ xuất phát từ trường hợp $$n = 5$$.

---

[^1]: Xem chứng minh trong sách *Algebra* của Lang.
[^2]: Xem chứng minh trong sách *Algebra* của Lang.
[^3]: Nhóm con $$\Gamma' \subset \Gamma$$ được gọi là nhóm con chuẩn tắc nếu với mọi $$\gamma \in \Gamma$$, ta có $$\gamma\Gamma'\gamma^{-1} = \Gamma'$$.
