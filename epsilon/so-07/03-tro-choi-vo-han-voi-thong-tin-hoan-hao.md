---
layout: epsilon_article
issue_slug: "so-07"
slug: "03-tro-choi-vo-han-voi-thong-tin-hoan-hao"
section: "Toán học hiện đại"
title: "Trò chơi vô hạn với thông tin hoàn hảo"
author: "Lý Ngọc Tuệ"
pages: "23–34"
year: 2016
lang: vi
permalink: /epsilon/so-07/tro-choi-vo-han-voi-thong-tin-hoan-hao/
---

*Lý Ngọc Tuệ (Đại học Brandeis, Massachusetts, Mỹ)*

> Lý thuyết trò chơi hiện nay ngày càng trở nên phổ biến, với rất nhiều ứng dụng trong các ngành kinh tế học, tâm lý học, xã hội học, khoa học máy tính, ... Nhân dịp Tết Bính Thân năm nay, chúng tôi xin giới thiệu với độc giả của Epsilon về một nhánh ít được biết đến của lý thuyết trò chơi mà trong đấy đối tượng nghiên cứu chính là các trò chơi vô hạn với thông tin hoàn hảo.

## 1. Trò chơi với thông tin hoàn hảo

Trò chơi với thông tin hoàn hảo là trò chơi theo lượt gồm có hai người chơi, Bình và An, và trong đấy cả hai đều biết được toàn bộ các thông tin sau:
- (i) các bước đã đi,
- (ii) các lựa chọn cho bước tiếp theo mà đối thủ (hoàn toàn) có thể thực hiện.

Cờ vua, cờ tướng, cờ vây, ô ăn quan, ... là các ví dụ phổ biến về trò chơi với thông tin hoàn hảo. Còn cờ cá ngựa, cờ tỉ phú, ... không phải là trò chơi với thông tin hoàn hảo, vì xác suất đóng vai trò chính trong việc quyết định bước đi tiếp theo. Các trò đánh bài như poker cũng không phải là trò chơi với thông tin hoàn hảo vì người chơi không biết được bài của đối thủ, nên không xác định được chính xác các bước tiếp theo của đối thủ.

Tuy đã được phổ biến hàng ngàn năm, mãi đến đầu thế kỉ 17 trò chơi với thông tin hoàn hảo mới lần đầu tiên được mô tả dưới dạng toán học bởi nhà toán học người Pháp Claude Gaspard Bachet de Méziriac [1] thông qua trò chơi tổ hợp như sau:
- (i) Bình và An thay phiên nhau chọn một trong các số từ $$1$$ đến $$10$$.
- (ii) Người cuối cùng thực hiện bước đi sao cho tổng các số đã chọn bằng $$100$$ là người chiến thắng.

Các trò chơi dạng như trên được gọi là Nim trở nên rất phổ biến trong thế kỷ 17–19, và đến đầu thế kỷ 20, lý thuyết toán học về những trò chơi Nim đã được hoàn thiện bởi nhà toán học Charles Leonard Bouton [2]. Đến năm 1913, trong khi nghiên cứu về cờ vua, nhà toán học Ernst Zermelo đã chứng minh kết quả tổng quát đầu tiên của lý thuyết trò chơi với thông tin hoàn hảo sau:

**Định lý 1 (Định lý Zermelo [25]).** *Các trò chơi hữu hạn với thông tin hoàn hảo là xác định. Nói một cách khác, nếu như một trò chơi hữu hạn với thông tin hoàn hảo không có hòa, thì một trong hai người chơi, Bình hoặc An, sẽ có chiến lược để thắng.*

Trong những năm 1920, các công trình nghiên cứu của Émile Borel, John von Neumann, và Hugo Steinhaus đã đặt nền móng cho lý thuyết trò chơi phát triển sau này. Đến năm 1944, khái niệm trò chơi vị trí (hữu hạn) với thông tin hoàn hảo được định nghĩa chính thức trong tác phẩm kinh điển “*Theory of games and economic behavior*” [16] của nhà toán học John von Neumann và nhà kinh tế học Oskar Morgenstern.

Các trò chơi được xét đến trong các công trình nghiên cứu ở trên đều có số lượt đi là hữu hạn. Ví dụ về trò chơi với thông tin hoàn hảo có số lượt đi vô hạn xuất hiện đầu tiên vào năm 1935, và hiện nay được biết đến với tên gọi *trò chơi Banach–Mazur*.

## 2. Trò chơi Banach–Mazur và Phạm trù Baire

Vào những năm 1930, các nhà toán học Ba Lan của trường toán Łwów[^1] thường gặp nhau ở quán Scottish Café để thảo luận. Tại đây, vào năm 1935, nhà toán học nổi tiếng Stefan Banach đã đặt ra một quyển sổ dày, gọi là *Scottish Book*, để mọi người ghi lại các bài toán hay cùng với lời giải hoàn thiện hoặc ý tưởng tiếp cận vấn đề. Bài toán thứ 43 trong quyển Scottish Book được đưa ra bởi nhà toán học Stanisław Mazur là về một trò chơi vô hạn được mô tả như sau:

- (i) Đầu tiên, Bình chọn một đoạn đóng bị chặn $$B_1 = [a_1, b_1]$$ tùy ý có độ dài khác $$0$$.
- (ii) Sau đấy, An và Bình thay phiên nhau chọn các đoạn đóng có độ dài khác $$0$$ nằm trong đoạn mà đối thủ chọn trước đấy. Nói một cách khác, nếu như $$A_n$$ và $$B_n$$ là lựa chọn tương ứng của An và Bình ở lượt đi thứ $$n$$ thì $$B_{n+1} \subseteq A_n \subseteq B_n$$.
- (iii) Tập con $$S \subseteq \mathbb{R}$$ được cho trước sẽ là tập mục tiêu của An. An sẽ thắng nếu như giao của tất cả các đoạn đã chọn và $$S$$ giao nhau:

$$S \cap \left(\bigcap_{n=1}^{\infty} A_n\right) = S \cap \left(\bigcap_{n=1}^{\infty} B_n\right) \ne \emptyset,$$

còn nếu không thì Bình thắng.

Tập con $$S \subseteq \mathbb{R}$$ được gọi là một *tập thắng cuộc* nếu như An có chiến lược (sẽ được định nghĩa chi tiết hơn trong phần sau) để chắc chắn thắng, bất kể Bình có đi như thế nào. Nếu Bình có chiến lược để chắc chắn thắng, bất kể An có đi như thế nào đi nữa thì tập $$S$$ sẽ được gọi là một *tập thua cuộc*. Còn nếu cả An và Bình đều không có chiến lược để thắng, thì tập $$S$$ sẽ được gọi là một *tập không xác định*.

Một quan sát đơn giản là nếu như tập $$S$$ không trù mật[^2], nghĩa là tồn tại một đoạn mở $$(a, b)$$ không giao với $$S$$: $$(a, b) \cap S = \emptyset$$, thì Bình có thể luôn luôn thắng bằng cách chọn $$B_1 \subseteq (a, b)$$. Mở rộng quan sát trên, nếu như $$S = \bigcup_{n=1}^{\infty} S_n$$ là một hợp đếm được các tập không đâu trù mật[^3] $$S_n$$, thì Bình luôn có thể chọn các đoạn $$B_1 \supseteq B_2 \supseteq B_3 \supseteq \cdots$$ sao cho $$B_n \cap S_n = \emptyset$$. Với chiến lược này, Bình sẽ chiến thắng vì:

$$S \cap \left(\bigcap_{n=1}^{\infty} B_n\right) = \left(\bigcup_{m=1}^{\infty} S_m\right) \cap \left(\bigcap_{n=1}^{\infty} B_n\right) = \bigcup_{m=1}^{\infty} \left(S_m \cap \bigcap_{n=1}^{\infty} B_n\right) \subseteq \bigcup_{m=1}^{\infty} (S_m \cap B_m) = \emptyset.$$

Những tập $$S$$ như ở trên còn được gọi là thuộc *phạm trù thứ nhất*. Lập luận tương tự như trên, nếu như phần bù của $$S$$ thuộc phạm trù thứ nhất trong $$\mathbb{R}$$ thì $$S$$ sẽ là một tập thắng cuộc. Mazur đã nhận ra mối liên hệ này giữa tính chất thắng cuộc và phạm trù Baire, và ông đã phỏng đoán rằng điều kiện đủ cho tập $$S$$ là tập thắng cuộc này cũng đồng thời là điều kiện cần. Vấn đề này là bài toán thứ 43 được ghi lại trong quyển Scottish Book, và nó đã được chứng minh bởi chính Banach (vì thế nên có tên gọi trò chơi Banach–Mazur):

**Định lý 2 (Banach 1935).**
*(i) $$S$$ là tập thắng cuộc khi và chỉ khi $$S$$ có phần bù thuộc phạm trù thứ nhất trong $$\mathbb{R}$$.*
*(ii) $$S$$ là tập thua cuộc khi và chỉ khi tồn tại một đoạn mở $$I \subseteq \mathbb{R}$$ sao cho $$S \cap I$$ thuộc phạm trù thứ nhất trên $$I$$.*

Dựa vào định lý trên, nếu như với mọi đoạn mở $$I \subseteq \mathbb{R}$$, cả $$S \cap I$$ và $$I \setminus S$$ đều không thuộc phạm trù thứ nhất thì cả An và Bình đều không có chiến lược để chắc chắn thắng; nói một cách khác, $$S$$ là một tập không xác định. Với Tiên đề Chọn, ta có thể xây dựng được các tập $$S$$ không xác định, với 2 ví dụ tiêu biểu sau:
- (i) **Tập Vitali:** tập $$V$$ bao gồm một và chỉ một đại diện của mỗi phần tử của $$\mathbb{R}/\mathbb{Q}$$. Lưu ý rằng $$V$$ có thể không trù mật, khi đấy Bình luôn luôn có thể thắng. Nếu như $$V$$ trù mật thì trò chơi Banach–Mazur với $$S = V$$ sẽ là không xác định. Mặt khác, $$S = \mathbb{R} \setminus V$$ luôn luôn không xác định.
- (ii) **Tập Bernstein:** tập $$B$$ sao cho cả $$B$$ và phần bù của $$B$$ đều giao với mọi tập đóng không đếm được.

Bạn đọc có thể tham khảo chứng minh đầy đủ của Định lý 2 trong sách của Oxtoby [17] (chương 6).

Từ sau Thế chiến thứ 2, khoảng những năm 1950 cho đến nay, có rất nhiều biến thể của trò chơi Banach–Mazur (thường được gọi chung là các *trò chơi topo*[^4]) được giới thiệu và ứng dụng vào việc mô tả và phân loại các tính chất của tập hợp trong lý thuyết topo tổng quát, lý thuyết mô tả tập hợp, lý thuyết tính toán, ...

## 3. Trò chơi Gale–Stewart và Bài toán xác định

Mãi gần 20 năm sau khi trò chơi Banach–Mazur được phát hiện, cơ sở của lý thuyết trò chơi vô hạn với thông tin hoàn hảo mới được xây dựng một cách độc lập bởi Gale và Stewart [8] vào năm 1953 ở Mỹ, và bởi Mycielski và Zięba [15] vào năm 1955 ở Ba Lan.

Trong trò chơi vô hạn tổng quát của Gale và Stewart (gọi là *trò chơi Gale–Stewart*), An và Bình sẽ chơi trên một tập không rỗng $$E$$, gọi là tập các vị trí, cùng với topo rời rạc trên $$E$$. Tập hợp các dãy hữu hạn và vô hạn trong $$E$$ sẽ được ký hiệu lần lượt là $$E^*$$ và $$E^\mathbb{N}$$. Các phần tử của $$E^* \cup E^\mathbb{N}$$ sẽ được gọi là các *ván đấu*. Độ dài của mỗi ván đấu $$\omega \in E^* \cup E^\mathbb{N}$$ sẽ được ký hiệu là $$\lvert \omega \rvert$$ ($$\lvert \omega \rvert = \infty$$ nếu $$\omega \in E^\mathbb{N}$$).

Để cho tiện, chúng tôi sẽ sử dụng ký hiệu $$E^0 = \{\omega_0\}$$, với $$\omega_0 \in E$$, cho vị trí bắt đầu của trò chơi (chẳng hạn như bàn cờ trống trong cờ vây, hay vị trí đầu tiên của bàn cờ vua). Tất cả các ván đấu đều bắt đầu bằng $$\omega_0$$, nên ta có thể bỏ qua $$\omega_0$$ khi ghi lại vị trí của một ván đấu nào đó.

Luật chơi của trò chơi Gale–Stewart khi đấy được xác định bằng một hàm:

$$\Gamma : \coprod_{n \in \mathbb{N}} E^{n-1} \to \mathcal{P}^*(E),$$

với $$\mathcal{P}^*(E)$$ là họ các tập con không rỗng[^5] của $$E$$. Một ván đấu $$\omega \in E^* \cup E^\mathbb{N}$$ được gọi là *hợp lệ* nếu như:

$$\omega_n \in \Gamma(\omega_1, \dots, \omega_{n-1}) \quad \text{với mọi } n \le \lvert \omega \rvert.$$

Tập các ván đấu hợp lệ sẽ được ký hiệu là $$E_\Gamma^* \cup E_\Gamma^\mathbb{N}$$.

Cho trước một tập các ván đấu hợp lệ có độ dài vô hạn $$S \subseteq E_\Gamma^\mathbb{N}$$ làm tập mục tiêu của An, trò chơi Gale–Stewart $$(E, \Gamma, S)$$ giữa An và Bình có thể được mô tả như sau:
- (i) An và Bình thay phiên nhau chọn các phần tử của $$E$$: Bình chọn $$\omega_1, \omega_3, \omega_5, \dots$$ và An chọn $$\omega_2, \omega_4, \omega_6, \dots$$ một cách hợp lệ: $$(\omega_1, \dots, \omega_n) \in E_\Gamma^*$$ với mọi $$n \in \mathbb{N}$$.
- (ii) An sẽ thắng nếu như kết quả $$\omega = (\omega_1, \omega_2, \dots) \in S$$, nếu không thì Bình thắng.

Chiến lược chơi của An có thể được hiểu nôm na là một cách cố định chọn bước đi hợp lệ tiếp theo ở mỗi lượt dựa trên các bước đi đã được thực hiện trước đấy. Áp dụng ký hiệu như ở trên, chúng ta có thể định nghĩa một *chiến lược của An* là một hàm:

$$\sigma_A : \coprod_{n \in \mathbb{N}} E_\Gamma^{2n-1} \to E \quad \text{sao cho } \sigma_A(\omega) \in \Gamma(\omega) \text{ với mọi } \omega \in \coprod_{n=0}^{\infty} E_\Gamma^{2n+1}.$$

Tương tự như vậy, một *chiến lược của Bình* là một hàm

$$\sigma_B : \coprod_{n=0}^{\infty} E_\Gamma^{2n} \to E \quad \text{sao cho } \sigma_B(\omega) \in \Gamma(\omega) \text{ với mọi } \omega \in \coprod_{n=0}^{\infty} E_\Gamma^{2n}.$$

Nếu như An chọn chiến lược $$\sigma_A$$ và Bình chọn chiến lược $$\sigma_B$$, chúng ta sẽ có được một ván đấu vô hạn tương ứng, ký hiệu là $$(\sigma_A, \sigma_B)$$:

$$(\sigma_A, \sigma_B) = \big(\sigma_B(\omega_0), \sigma_A(\sigma_B(\omega_0)), \sigma_B(\sigma_B(\omega_0), \sigma_A(\sigma_B(\omega_0))), \dots\big) \in E_\Gamma^\mathbb{N}.$$

Với ký hiệu như trên, tập $$S$$ sẽ là một tập thắng cuộc khi và chỉ khi tồn tại một chiến lược $$\sigma_A$$ của An sao cho với mọi chiến lược $$\sigma_B$$ của Bình, $$(\sigma_A, \sigma_B) \in S$$:

$$R_{\sigma_A} := \{(\sigma_A, \sigma_B) : \sigma_B \text{ là một chiến lược của Bình}\} \subseteq S.$$

Tương tự như vậy, $$S$$ sẽ là một tập thua cuộc khi và chỉ khi tồn tại một chiến lược $$\sigma_B$$ của Bình sao cho với mọi chiến lược $$\sigma_A$$ của An, $$(\sigma_A, \sigma_B) \notin S$$:

$$R_{\sigma_B} := \{(\sigma_A, \sigma_B) : \sigma_A \text{ là một chiến lược của An}\} \subseteq E_\Gamma^\mathbb{N} \setminus S,$$

và trò chơi $$(E, \Gamma, S)$$ sẽ là không xác định nếu như không tồn tại $$\sigma_A$$ hay $$\sigma_B$$ như trên.

Trang bị tập $$E^\mathbb{N}$$ với topo tích, và $$E_\Gamma^\mathbb{N}$$ với topo không gian con thừa hưởng từ $$E^\mathbb{N}$$, Gale và Stewart đã chứng minh định lý tổng quát đầu tiên về tính xác định của trò chơi Gale–Stewart như sau:

**Định lý 3 (Gale–Stewart [8]).** *Nếu như $$S \subseteq E_\Gamma^\mathbb{N}$$ là một tập mở hoặc tập đóng, thì trò chơi $$(E, \Gamma, S)$$ là xác định, hay nói một cách khác, khi đấy An hoặc Bình có chiến lược để thắng.*

Định lý 3 có thể được xem là mở rộng của Định lý 1 thông qua cách hình dung trò chơi Gale–Stewart $$(E, \Gamma, S)$$ như một cây vô hạn như sau:
- (i) Vị trí bắt đầu của trò chơi $$\omega_0$$ tương ứng với gốc của cây.
- (ii) Các phần tử của $$E_\Gamma^n$$ tương ứng với các đỉnh mà khoảng cách tới $$\omega_0$$ bằng $$n$$.
- (iii) Với mỗi đỉnh hữu hạn của cây tương ứng với $$\omega$$, phần tử $$e \in \Gamma(\omega)$$ tương ứng với cạnh nối từ $$\omega \in E_\Gamma^{\lvert \omega \rvert}$$ đến $$(\omega, e) \in E_\Gamma^{\lvert \omega \rvert + 1}$$.
- (iv) Các phần tử của $$E_\Gamma^\mathbb{N}$$ sẽ tương ứng với các đường đi dài vô hạn không lặp lại đỉnh bắt đầu từ $$\omega_0$$.

Tương tự như vậy, mỗi trò chơi hữu hạn với thông tin hoàn hảo có thể xem như một cây hữu hạn (mặc dù có thể là rất lớn), và ta có thể mở rộng cây hữu hạn này ra thành vô hạn bằng cách kéo dài tất cả các lá ra thành dài vô hạn (chẳng hạn như bước đi tiếp theo duy nhất của cả An và Bình khi một bàn cờ vua đã kết thúc là giữ các quân cờ ở nguyên vị trí).

Với mỗi cây vô hạn như vậy, tập tất cả các nhánh con dài vô hạn của một đỉnh là một tập vừa đóng vừa mở trong $$E_\Gamma^\mathbb{N}$$, và họ các tập như vậy tạo thành một cơ sở của topo trên $$E_\Gamma^\mathbb{N}$$. Khi ta mở rộng một trò chơi hữu hạn ra thành vô hạn như ở trên, ta có thể thấy rằng cơ sở của topo này bao gồm các tập chứa 1 điểm[^6] của $$E_\Gamma^\mathbb{N}$$. Nói một cách khác, topo trên $$E_\Gamma^\mathbb{N}$$ là topo rời rạc, mọi tập con của $$E_\Gamma^\mathbb{N}$$ đều là tập mở, và Định lý 3 của Gale–Stewart suy ra Định lý 1 của Zermelo.

Cũng trong bài báo [8], Gale và Stewart đặt ra câu hỏi về tính xác định của các tập hợp cao hơn trong phân cấp Borel, hay tổng quát hơn, tất cả các tập con Borel của $$E_\Gamma^\mathbb{N}$$. Câu hỏi này đã trở thành một trong những vấn đề trung tâm của lý thuyết trò chơi vô hạn với thông tin hoàn hảo trong hơn 20 năm sau đó. Chỉ trong vòng 2 năm, Định lý 3 đã được mở rộng ra cho các tập $$F_\sigma$$ và $$G_\delta$$ một cách độc lập bởi Wolfe [24] (1955) và Mycielski–Świerczkowski–Zięba [14] (1956). Tuy nhiên, tính xác định của các phân cấp Borel cao hơn trở nên phức tạp hơn rất nhiều. Mãi gần 10 năm sau, tính xác định của các tập $$F_{\sigma\delta}$$ và $$G_{\delta\sigma}$$ mới được chứng minh bởi Davis [5] vào năm 1964, và sau đấy là các tập $$F_{\sigma\delta\sigma}, G_{\delta\sigma\delta}$$ vào năm 1972 bởi Paris [18]. Cuối cùng, đến năm 1975, áp dụng Tiên đề Chọn, Donald A. Martin [10] đã chứng minh được tính xác định của các tập Borel, giải quyết trọn vẹn câu hỏi của Gale và Stewart. Kết quả này của Martin thường được gọi là *Định lý xác định Borel*[^7]:

**Định lý 4 (Martin [10]).** *Nếu như $$S \subseteq E_\Gamma^\mathbb{N}$$ là một tập Borel, thì trò chơi $$(E, \Gamma, S)$$ là xác định.*

Trở lại câu hỏi về sự tồn tại của tập mục tiêu $$S \subseteq E_\Gamma^\mathbb{N}$$ không xác định, Định lý 1 cho thấy rằng không phải tất cả các trò chơi Gale–Stewart đều tồn tại một tập $$S$$ như vậy. Nếu như $$E, \Gamma$$ không quá “suy biến”, chẳng hạn như ở mỗi bước của trò chơi, cả An và Bình đều có ít nhất 2 lựa chọn, thì với Tiên đề Chọn, chúng ta có thể xây dựng được tập $$S$$ sao cho $$(E, \Gamma, S)$$ là không xác định. Tổng quát hơn một tí, trò chơi Gale–Stewart $$(E, \Gamma)$$ được gọi là *không suy biến*[^8] nếu như với mọi dãy vô hạn $$\omega \in E_\Gamma^\mathbb{N}$$, tồn tại ít nhất một chiến lược $$\sigma_A$$ của An và một chiến lược $$\sigma_B$$ của Bình sao cho:

$$\omega \notin R_{\sigma_A} \quad \text{và} \quad \omega \notin R_{\sigma_B};$$

hay nói một cách khác, cả An và Bình đều có chiến lược để tránh $$\omega$$.

**Định lý 5 (Gale–Stewart [8]).** *Nếu như $$(E, \Gamma)$$ là không suy biến thì với Tiên đề Chọn, tồn tại tập $$S \subseteq E_\Gamma^\mathbb{N}$$ sao cho trò chơi $$(E, \Gamma, S)$$ là không xác định. Hay cụ thể hơn, khi tập $$S$$ là một tập Bernstein của $$E_\Gamma^\mathbb{N}$$.*

Vào năm 1962, Mycielski và Steinhaus [13] đặt ra một tiên đề mới gọi là *Tiên đề Xác định (AD)*[^9] như sau:

**Tiên đề Xác định (AD).** *Xét trò chơi Gale–Stewart với An và Bình chọn các số tự nhiên bất kỳ: $$E = \mathbb{N}$$, $$\Gamma(\omega) = \mathbb{N}$$ với mọi $$\omega \in E^*$$. Mọi tập mục tiêu $$S \subseteq \mathbb{N}^\mathbb{N}$$ đều là tập xác định.*

Theo như Định lý 5 thì Tiên đề Xác định mâu thuẫn với Tiên đề Chọn, tuy nhiên Mycielski và Steinhaus chứng minh rằng Tiên đề Xác định không mâu thuẫn với các tiên đề tập hợp của Zermelo–Fraenkel, và mô hình lý thuyết tập hợp $$(\text{ZF}+\text{AD})$$ trở thành một nhánh nghiên cứu thú vị trong lý thuyết mô tả tập hợp[^10]. Một số hệ quả thú vị của Tiên đề Xác định:
- (i) Tiên đề Chọn đếm được[^11], một phiên bản yếu hơn của Tiên đề Chọn.
- (ii) Mọi tập con của tập số thực $$\mathbb{R}$$ đều (Lebesgue) đo được (Solovay [21]).
- (iii) Tập Vitali (hay là $$\mathbb{R}/\mathbb{Q}$$) có lực lượng lớn hơn lực lượng của tập số thực $$\mathbb{R}$$.
- (iv) Mọi tập con không đếm được của $$\mathbb{R}$$ đều chứa một tập hoàn hảo.
- (v) Mọi tập con của $$\mathbb{R}$$ đều có tính chất Baire.

Bạn đọc có thể tham khảo thêm về Tiên đề Xác định và các phiên bản khác của nó trong sách của Moschovakis [12] hoặc Kechris [9].

## 4. Trò chơi Schmidt và Số học metric

Vào năm 1966, W. M. Schmidt [19] giới thiệu một biến thể của trò chơi Banach–Mazur và áp dụng nó vào trong xấp xỉ Diophantine. Hơn 40 năm sau, trò chơi của Schmidt và các biến thể của nó đã trở thành một trong những công cụ mạnh nhất của lý thuyết xấp xỉ Diophantine và được ứng dụng trong động học thuần nhất[^12], hình học hyperbolic, không gian moduli, ...

Gọi $$(X, d)$$ là một không gian metric đầy đủ. Cho trước 2 số thực $$\alpha$$ và $$\beta$$ với $$0 < \alpha, \beta < 1$$. An và Bình chơi trò chơi $$(\alpha, \beta)$$ của Schmidt trên $$X$$ với tập đối tượng $$S \subseteq X$$ của An, ký hiệu là $$(\alpha, \beta, S)$$ như sau:
- (i) Bình chọn một quả bóng (đóng) bất kỳ $$B_1$$ có bán kính $$r(B_1) > 0$$.
- (ii) Ở bước thứ $$n$$ của An, An chọn quả bóng bất kỳ $$A_n$$ nằm trong quả bóng $$B_n$$ trước đấy của Bình với bán kính $$r(A_n) = \alpha r(B_n)$$.
- (iii) Ở bước thứ $$n + 1$$ của Bình, Bình chọn quả bóng bất kỳ $$B_{n+1}$$ nằm trong quả bóng $$A_n$$ trước đấy của An với bán kính $$r(B_{n+1}) = \beta r(A_n)$$.
- (iv) Vì $$(X, d)$$ là một không gian metric đầy đủ, và các quả bóng đã được chọn lồng nhau $$B_1 \supseteq A_1 \supseteq B_2 \supseteq A_2 \supseteq \cdots$$ với bán kính tiến về $$0$$, kết quả của một ván đấu giữa An với Bình là một điểm duy nhất:

$$\{x_1\} = \bigcap_{n=1}^{\infty} B_n = \bigcap_{n=1}^{\infty} A_n.$$

- (v) An thắng nếu như $$x_1 \in S$$, và ngược lại, Bình thắng nếu như $$x_1 \notin S$$.

Lưu ý rằng, khi $$X$$ không phải là một không gian Banach, thì chúng ta dùng các *quả bóng hình thức*[^13] (các phần tử của $$X \times \mathbb{R}_{>0}$$) cùng với một phép thực hiện topo $$I : X \times \mathbb{R}_{>0} \to \mathcal{P}(X)$$ như sau:

$$I(x, \rho) := \{y \in X : d(x, y) \le \rho\}.$$

Khi đấy, quả bóng (hình thức) $$A = (c_A, \rho_A)$$ được gọi là nằm trong $$B = (c_B, \rho_B)$$, ký hiệu là $$A \preceq B$$ khi và chỉ khi:

$$d(c_A, c_B) \le \rho_B - \rho_A.$$

Hiển nhiên $$A \preceq B$$ suy ra $$I(A) \subseteq I(B)$$, nhưng chiều ngược lại có thể sai khi $$X$$ không phải là một không gian Banach. Khi $$X$$ là một không gian Banach thì 2 quan hệ nằm trong này là tương đương nhau.

Đặt hàm tâm và bán kính của các quả bóng hình thức $$c : X \times \mathbb{R}_{>0} \to X$$, $$r : X \times \mathbb{R}_{>0} \to \mathbb{R}_{>0}$$ như sau:

$$c(x, \rho) = x \quad \text{và} \quad r(x, \rho) = \rho.$$

Với ký hiệu như trên, chúng ta có thể xây dựng một trò chơi Gale–Stewart $$(E, \Gamma, S^*)$$ đi kèm với trò chơi $$(\alpha, \beta)$$ của Schmidt trên $$X$$ như sau:
- (i) $$E = X \times \mathbb{R}_{>0}$$.
- (ii) $$\Gamma(\omega_0) = E$$.
- (iii) $$\Gamma(\omega_1, \dots, \omega_{2n-1}) = \{A \in E : A \preceq \omega_{2n-1} \text{ và } r(A) = \alpha r(\omega_{2n-1})\}$$, với $$n \in \mathbb{N}$$.
- (iv) $$\Gamma(\omega_1, \dots, \omega_{2n}) = \{B \in E : B \preceq \omega_{2n} \text{ và } r(B) = \beta r(\omega_{2n})\}$$, với $$n \in \mathbb{N}$$.
- (v) $$S^* = \left\{\omega \in E_\Gamma^\mathbb{N} : S \cap \bigcap_{n=1}^{\infty} I(\omega_n) \ne \emptyset\right\}$$.

Khi đấy ta có thể thấy rằng An (Bình) có chiến lược để thắng trong trò chơi $$(\alpha, \beta, S)$$ của Schmidt khi và chỉ khi An (Bình) có chiến lược để thắng trong trò chơi Gale–Stewart $$(E, \Gamma, S^*)$$.

Vậy tính xác định của trò chơi $$(\alpha, \beta, S)$$ của Schmidt như thế nào? Có 2 trường hợp đơn giản như sau:
- (i) Khi $$1 + \alpha\beta \le 2\alpha$$ thì dù An có đi như thế nào, Bình vẫn luôn luôn có thể cố định tâm của các quả bóng $$B_n$$. Như vậy, nếu như $$S \ne X$$, thì Bình luôn luôn thắng, và ngược lại, thì đương nhiên An luôn thắng.
- (ii) Tương tự như vậy, khi $$1 + \alpha\beta \le 2\beta$$ thì dù Bình có đi như thế nào, An vẫn luôn luôn có thể cố định tâm của các quả bóng $$A_n$$. Như vậy, nếu như $$S$$ trù mật trong $$X$$ thì An luôn luôn thắng, và nếu không thì Bình luôn thắng.

Tuy nhiên, ngoài 2 trường hợp hiển nhiên trên, thì việc phân loại hoàn toàn các tập thắng cuộc và thua cuộc của trò chơi $$(\alpha, \beta)$$ của Schmidt vẫn là một vấn đề mở cho đến nay.

Ý tưởng đặc biệt nhất khi Schmidt nghĩ ra trò chơi $$(\alpha, \beta)$$ là áp dụng nó vào trong xấp xỉ Diophantine thông qua những định nghĩa sau:
- (i) $$S$$ được gọi là một tập $$(\alpha, \beta)$$-thắng cuộc nếu như An có chiến lược để thắng trong trò chơi $$(\alpha, \beta, S)$$.
- (ii) $$S$$ được gọi là một tập $$\alpha$$-thắng cuộc nếu như $$S$$ là một tập $$(\alpha, \beta)$$-thắng cuộc với mọi $$0 < \beta < 1$$.
- (iii) $$S$$ được gọi là một tập thắng cuộc nếu như $$S$$ là một tập $$\alpha$$-thắng cuộc với một $$0 < \alpha < 1$$ bất kỳ.

Schmidt [19] đã chứng minh rằng các tập thắng cuộc sở hữu những tính chất đặc biệt sau:

**Định lý 6 (Schmidt [19]).**
*(i) Nếu như $$X$$ là một tập con mở của một không gian Banach, và $$S$$ là một tập $$\alpha$$-thắng cuộc, thì $$S$$ có cùng số chiều Hausdorff với $$X$$.*
*(ii) Nếu như $$S_1, S_2, \dots$$ là các tập $$\alpha$$-thắng cuộc, thì giao của chúng $$\bigcap_{n=1}^{\infty} S_n$$ cũng là một tập $$\alpha$$-thắng cuộc.*
*(iii) Nếu như $$f$$ là một phép biến đổi affine khả nghịch trên $$\mathbb{R}^n$$, và $$S$$ là một tập $$\alpha$$-thắng cuộc, thì $$f(S)$$ cũng là một tập $$\alpha$$-thắng cuộc.*
*(iv) Nếu như $$f_1, f_2, \dots : \mathbb{R} \to \mathbb{R}$$ là các vi phôi[^14], và $$S$$ là một tập thắng cuộc, thì $$\bigcap_{n=1}^{\infty} f_n(S)$$ cũng là một tập thắng cuộc.*

Ví dụ đầu tiên về ứng dụng của trò chơi của Schmidt trong số học metric như sau: Một số thực $$x$$ được gọi là *chuẩn trong cơ số $$b$$*[^15] nếu như khi viết số $$x$$ dưới dạng mở rộng theo cơ số $$b$$:

$$x = a_n b^n + a_{n-1} b^{n-1} + \cdots + a_0 + a_{-1} b^{-1} + a_{-2} b^{-2} + \cdots,$$

các chữ số $$a_n, a_{n-1}, \dots$$ được phân phối đều:

$$\lim_{N \to \infty} \frac{\#\{-N < i \le n : a_i = k\}}{N + n} = \frac{1}{b} \quad \text{với } k = 0, 1, \dots, b - 1.$$

Chúng ta có thể chứng minh được rằng hầu hết (theo độ đo Lebesgue) các số thực là chuẩn trong mọi cơ số $$b$$. Như vậy, tập các số không chuẩn trong một cơ số $$b$$ nào đó có độ đo Lebesgue bằng $$0$$. Áp dụng Định lý 6, Schmidt đã chứng minh rằng tập các số thực không chuẩn trong mọi cơ số $$b$$[^16] (ký hiệu là $$\mathbf{NN}$$) có chiều Hausdorff bằng $$1$$:

**Định lý 7 (Schmidt [19]).** *Với mọi cơ số $$b$$, tập các số không chuẩn theo cơ số $$b$$ là một tập $$1/2$$-thắng cuộc. Và vì thế, tập $$\mathbf{NN}$$ các số không chuẩn theo mọi cơ số là một tập thắng cuộc.*

Một ứng dụng khác của trò chơi Schmidt trong bài báo [19] là tập $$\mathbf{BA}$$ của các số xấp xỉ kém. Nhắc lại rằng một số vô tỉ $$x \in \mathbb{R} \setminus \mathbb{Q}$$ được gọi là *xấp xỉ kém* nếu như tồn tại một hằng số $$c > 0$$ (tùy thuộc vào $$x$$) sao cho với mọi số hữu tỉ $$\frac{p}{q} \in \mathbb{Q}$$,

$$\left\lvert x - \frac{p}{q} \right\rvert > \frac{c}{q^2}.$$

Theo như Định lý Khintchine trong xấp xỉ Diophantine, tập $$\mathbf{BA}$$ có độ đo Lebesgue bằng $$0$$. Hơn thế nữa, tập $$\mathbf{BA}$$ còn là một tập thuộc phạm trù thứ nhất, bởi vì ta có thể phân tích tập $$\mathbf{BA}$$ thành ra như sau:

$$\mathbf{BA} = \bigcup_{c > 0} \left(\mathbb{R} \setminus \left(\bigcup_{\frac{p}{q} \in \mathbb{Q}} \left[\frac{p}{q} - \frac{c}{q^2}, \frac{p}{q} + \frac{c}{q^2}\right]\right)\right),$$

với các tập không đâu trù mật:

$$\mathbf{BA}_c := \mathbb{R} \setminus \left(\bigcup_{\frac{p}{q} \in \mathbb{Q}} \left[\frac{p}{q} - \frac{c}{q^2}, \frac{p}{q} + \frac{c}{q^2}\right]\right).$$

Theo như Định lý 2, $$\mathbf{BA}$$ là một tập thua cuộc trong trò chơi Banach–Mazur. Như vậy xét theo 2 tiêu chí độ dài (độ đo Lebesgue) và phạm trù Baire, $$\mathbf{BA}$$ là một tập nhỏ. Với một tập nhỏ như vậy, nếu như ta xê dịch $$\mathbf{BA}$$ đi một tí, chưa chắc $$\mathbf{BA} + c$$ có giao với $$\mathbf{BA}$$. Tuy nhiên, Schmidt đã chứng minh rằng $$\mathbf{BA}$$ là một tập $$(\alpha, \beta)$$-thắng cuộc với mọi $$\alpha, \beta$$ không hiển nhiên, dẫn đến một hệ quả thú vị sau về tập $$\mathbf{BA}$$:

**Định lý 8 (Schmidt [19]).** *Nếu như $$f_1, f_2, \dots$$ là các biến đổi affine khả nghịch, hay tổng quát hơn nữa là các vi phôi trên $$\mathbb{R}$$, thì giao của ảnh của $$\mathbf{BA}$$ dưới $$f_n$$ có chiều Hausdorff bằng $$1$$:*

$$\dim_H \left(\bigcap_{n=1}^{\infty} f_n(\mathbf{BA})\right) = 1.$$

Hơn thế nữa, Fishman còn áp dụng trò chơi của Schmidt để chứng minh rằng, nếu như $$K$$ là một fractal “tốt” trên $$\mathbb{R}$$, chẳng hạn như tập Cantor, thì giao của $$\mathbf{BA}$$ và $$K$$ cũng vẫn là một tập thắng cuộc, và có chiều Hausdorff bằng với chiều Hausdorff của $$K$$:

**Định lý 9 (Fishman [6]).** *Nếu như $$K$$ là một fractal “tốt”, và $$f_1, f_2, \dots$$ là các vi phôi trên $$\mathbb{R}$$, thì:*

$$\dim_H \left(K \cap \bigcap_{n=1}^{\infty} f_n(\mathbf{BA})\right) = \dim_H K.$$

Các kết quả trên đã được mở rộng ra cho không gian các véc tơ $$\mathbb{R}^n$$ và không gian các ma trận $$M_{m,n}(\mathbb{R})$$ bởi Schmidt [20], Fishman và các tác giả khác [7, 3, 4] sử dụng các biến thể của trò chơi Schmidt. Trong phần 4 của loạt bài về lý thuyết xấp xỉ Diophantine, chúng ta sẽ chứng minh chi tiết những kết quả này cho tập các véc tơ xấp xỉ kém trên $$\mathbb{R}^n$$, áp dụng một biến thể của trò chơi Schmidt được giới thiệu trong [3].

## Tài liệu tham khảo

1. C. G. Bachet de Méziriac, *Problèmes plaisants et délectables, qui se font par les nombres* (1612).
2. C. L. Bouton, *Nim, a game with a complete mathematical theory*, Annals of Math. 3 (1901–1902), pp. 35–39.
3. R. Broderick, L. Fishman, D. Kleinbock, A. Reich, và B. Weiss, *The set of badly approximable vectors is strongly $$C^1$$-incompressible*, Math. Proc. Cambridge Philos. Soc. 153, no. 2 (2012), pp. 211–253.
4. R. Broderick, L. Fishman, và D. Simmons, *Badly approximable systems of affine forms and incompressibility on fractals*, J. Number Theory 133 (2013), pp. 2186–2205.
5. M. Davis, *Infinite games of perfect information*, trong *Advances in game theory*, Princeton (1964), pp. 85–101.
6. L. Fishman, *Schmidt's game on fractals*, Israel J. Math. 171 (2009), pp. 77–92.
7. L. Fishman, *Schmidt's game, badly approximable matrices and fractals*, J. Number Theory 129, no. 9 (2009), pp. 2133–2153.
8. D. Gale và F. M. Stewart, *Infinite games with perfect information*, in: *Contribution to the theory of games*, Vol. II, Annals of Math. Studies 28 (1953), pp. 245–266.
9. A. S. Kechris, *Classical Descriptive Set Theory*, Springer-Verlag (1994).
10. D. A. Martin, *Borel determinacy*, Annals of Math. 102 (1975), pp. 363–371.
11. D. A. Martin, *A purely inductive proof of Borel determinacy*, Proc. Sympos. Pure Math. 42 (1985), pp. 303–308.
12. Y. N. Moschovakis, *Descriptive Set Theory*, North Holland (1980).
13. J. Mycielski và H. Steinhaus, *A mathematical axiom contradicting the axiom of choice*, Bull. Acad. Polon. Sci. 10 (1962), pp. 1–3.
14. J. Mycielski, S. Świerczkowski, và A. Zięba, *On infinite positional games*, Bull. Acad. Polon. Sci. 4 (1956), pp. 485–488.
15. J. Mycielski và A. Zięba, *On infinite games*, Bull. Acad. Polon. Sci. 3 (1955), pp. 133–136.
16. J. von Neumann và O. Morgenstern, *Theory of games and economic behavior*, Princeton University Press (1944).
17. J. C. Oxtoby, *Measure and Category*, Graduate Texts in Mathematics 2, Springer–Verlag (1971).
18. J. B. Paris, *$$\mathrm{ZF} \vdash \Sigma_4^0$$ determinateness*, J. Symbolic Logic 37 (1972), pp. 661–667.
19. W. M. Schmidt, *On badly approximable numbers and certain games*, Trans. Amer. Math. Soc. 123 (1966), pp. 178–199.
20. W. M. Schmidt, *Badly approximable systems of linear forms*, J. Number Theory 1 (1969), pp. 139–154.
21. R. M. Solovay, *A model of set-theory in which every set of reals is Lebesgue measurable*, Ann. of Math 92 (1970), pp. 1–56.
22. R. Telgársky, *Topological games: On the 50th anniversary of the Banach–Mazur game*, Rocky Mountain Journal of Mathematics 17 (1987), pp. 227–276.
23. S. M. Ulam, *The Scottish Book* (translated and edited by S. M. Ulam), Los Alamos Scient. Lab. Monograph, Los Alamos (1977).
24. P. Wolfe, *The strict determinateness of certain infinite games*, Pacific J. Math. 5 (1955), pp. 841–847.
25. E. Zermelo, *Über eine Anwendung der Mengenlehre auf die Theorie des Schachspiels*, in: *Proc. Fifth Internat. Cong. of Mathematicians* (Cambridge 1912), Vol. II, Cambridge Univ. Press (1913), pp. 501–504.

---

[^1]: hiện nay là Lviv, Ukraine.
[^2]: dense
[^3]: nowhere dense
[^4]: topological games
[^5]: để đảm bảo An và Bình luôn có lựa chọn cho bước đi tiếp theo
[^6]: singleton
[^7]: Borel Determinacy Theorem
[^8]: non-degenerate
[^9]: Axiom of Determinacy
[^10]: Descriptive Set Theory
[^11]: Axiom of Countable Choice
[^12]: homogeneous dynamics
[^13]: formal balls
[^14]: diffeomorphism
[^15]: normal in base $$b$$
[^16]: normal to no base
