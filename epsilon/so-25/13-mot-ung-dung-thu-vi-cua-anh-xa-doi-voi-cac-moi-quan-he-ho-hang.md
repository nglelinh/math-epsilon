---
layout: epsilon_article
issue_slug: "so-25"
slug: "13-mot-ung-dung-thu-vi-cua-anh-xa-doi-voi-cac-moi-quan-he-ho-hang"
section: "Toán học thường thức"
title: "Một ứng dụng thú vị của ánh xạ đối với các mối quan hệ họ hàng"
author: "Lâm Gia Bảo"
pages: "176–183"
year: 2025
lang: vi
permalink: /epsilon/so-25/mot-ung-dung-thu-vi-cua-anh-xa-doi-voi-cac-moi-quan-he-ho-hang/
---

*Lâm Gia Bảo*

## 1. Đặt vấn đề

Quan hệ họ hàng - một trong những mối quan hệ cơ bản và quan trọng nhất giữa con người với nhau. Quan hệ họ hàng có thể chỉ xuất phát từ những mối quan hệ rất gần gũi như Cha, Mẹ, Anh, Chị, Em, đến cả những mối quan hệ "xa hơn" một chút như Ông, Bà, Cô, Chú, Bác, Dì, Cậu, Mợ, Thím, Dượng,... hay thậm chí là Vợ/Chồng, Anh/Em/Con rể, Chị/Em/Con dâu, Sui gia,...

Quan hệ họ hàng, dòng dõi, gia tộc, hậu duệ,... từ xưa đến nay vốn là một chủ đề được nghiên cứu rất nhiều trong các lĩnh vực về Nhân chủng học, Gia phả học,... và đó là những môn khoa học mang tính chất xã hội. Nhưng sẽ ra sao nếu chúng ta thử "mô hình hóa" lĩnh vực này, cụ thể ở đây là các mối quan hệ họ hàng, bằng Toán học - một ngôn ngữ đẹp đẽ tưởng rằng chỉ được sử dụng trong các lĩnh vực tự nhiên?

Dưới đây sẽ là một vài suy nghĩ vu vơ của tác giả trong việc cố gắng mô hình hóa các mối quan hệ họ hàng bằng Toán học. Trước hết ta nhận ra rằng, một mối quan hệ họ hàng liệu có liên quan gì đó đến khái niệm Ánh xạ - một trong những khái niệm cơ bản nhất của Toán học hay không?

## 2. Một số định nghĩa

Dĩ nhiên, khi muốn xây dựng một lý thuyết nào đó trong Toán học nói riêng và các môn khoa học nói chung, thì những dòng định nghĩa chính là những viên gạch cốt lõi không thể thiếu. Dưới đây tác giả sẽ đưa ra một vài định nghĩa và ký hiệu đơn giản nhất.

### 2.1. Một số định nghĩa cơ bản

- **Tập nhân loại (People set):** Là tập hợp tất cả mọi người trên thế giới, ký hiệu $$P$$. Như vậy, bạn đọc, tác giả và bất cứ ai khác đều thuộc vào tập nhân loại này.
- **Mối quan hệ họ hàng:** Là những ánh xạ (đơn trị hoặc đa trị) kết nối giữa người với người thông qua những quan hệ cơ bản như Cha, Mẹ, Anh, Chị, Em, Con, Vợ/Chồng,... và những quan hệ được mở rộng từ các quan hệ trên như Ông, Bà, Cô, Chú,...
- **Tập quan hệ họ hàng đơn trị:** Là tập hợp tất cả các mối quan hệ họ hàng mà là ánh xạ đơn trị (tạm gọi tắt là quan hệ đơn trị), xin được ký hiệu $$S$$.
- **Tập quan hệ họ hàng đa trị:** Là tập hợp tất cả các mối quan hệ họ hàng mà là ánh xạ đa trị (tạm gọi tắt là quan hệ đa trị, chứa các mối quan hệ đơn trị), xin được ký hiệu $$M$$.
- **Tập quan hệ họ hàng (nói chung):** Xin được ký hiệu $$R = S \cup M$$.

### 2.2. Một số ký hiệu về quan hệ họ hàng

Dùng những định nghĩa và tính chất đã biết về ánh xạ, tác giả xin ký hiệu một số mối quan hệ như sau:

#### 2.2.1. Các mối quan hệ cơ bản nhất

Xét $$X \in P$$, ta ký hiệu:

- Bản thân $$X$$: $$i(X) = X$$.
- Ba của $$X$$: $$b(X)$$.
- Mẹ của $$X$$: $$m(X)$$.
- Bạn đời của $$X$$: $$l(X)$$ (Vợ của $$X$$, nếu $$X$$ là nam, và Chồng của $$X$$, nếu $$X$$ là nữ).

#### 2.2.2. Các mối quan hệ sâu xa hơn

Xét $$X \in P$$, ta ký hiệu:

- Ông nội của $$X$$: $$b(b(X)) := b^2(X)$$.
- Bà nội của $$X$$: $$m(b(X)) := m b(X)$$.
- Ông ngoại của $$X$$: $$b(m(X)) := b m(X)$$.
- Bà ngoại của $$X$$: $$m(m(X)) := m^2(X)$$.
- ...

#### 2.2.3. Các mối quan hệ là ánh xạ đa trị

Xét $$X \in P$$, ta ký hiệu:

- Phụ huynh của $$X$$ (Gồm ba và mẹ): $$p(X) = \{b(X), m(X)\}$$.
- Các anh chị em của $$X$$ (gồm cả $$X$$): $$s(X)$$.
- Các con của $$X$$: $$c(X)$$.

Để cho thuận tiện, tác giả xin gọi các mối quan hệ $$i(X), b(X), m(X), l(X)$$, $$c t(X) \in c(X)$$, $$s t(X) \in s(X)$$ là những mối quan hệ trực tiếp.

#### 2.2.4. Một số mối quan hệ khác

Xét $$X \in P$$.

- **Hợp của các mối quan hệ đơn trị:** Với $$f \in S$$, ta định nghĩa:

$$f^n(X) := f \circ f \circ \cdots \circ f(X) \quad (n \text{ lần}, n \in \mathbb{N})$$

- **Tổ tiên:** Được định nghĩa tổng quát như sau:

$$p^0(X) = \{X\}, \quad p^1(X) = p(X),$$

$$p^n(X) := \{p_1 \circ p_2 \circ \cdots \circ p_n(X), p_i(X) \in p(X), i = 1, n\} \quad (n > 1)$$

Ví dụ: $$p^2(X) = \{b m(X), m b(X), b^2(X), m^2(X)\}$$ gồm ông bà nội và ông bà ngoại của $$X$$. Ngoài ra, với $$p^0(X) = \{X\}, p^1(X) = p(X)$$ thì $$p^n(X) \; (n > 1)$$ có thể được định nghĩa đệ quy như sau:

$$p^n(X) := \bigcup_{Y \in p^{n-1}(X)} p(Y)$$

### 2.3. Quan hệ họ hàng và quan hệ huyết thống giữa hai người

Dưới đây tác giả sẽ đưa ra những định nghĩa hoàn chỉnh nhất đối với quan hệ họ hàng và huyết thống.

#### 2.3.1. Quan hệ họ hàng giữa hai người

**Định nghĩa:** Cho $$A, B \in P$$, ta nói $$A$$ có quan hệ họ hàng với $$B$$ (ngắn gọn hơn: $$A$$ có họ hàng với $$B$$), ký hiệu $$A \sim B$$, nếu tồn tại một mối quan hệ họ hàng đơn trị giữa người này với người kia. Tức:

$$A \sim B \iff \exists f \in S : P \to P \quad \text{sao cho} \quad A \mapsto B = f(A)$$

Có thể kiểm chứng rằng $$\sim$$ là một quan hệ tương đương. Lớp tương đương của $$X \in P$$ theo quan hệ $$\sim$$, ký hiệu $$[X]_{\sim}$$, khi đó sẽ là tập hợp những người có quan hệ họ hàng với $$X$$.

*Ví dụ:* $$A$$ có họ hàng với bà nội của $$A$$, $$B$$ có họ hàng với em trai của ba $$B$$,...

Định nghĩa này đã thành công trong việc mô hình hóa việc "có quan hệ họ hàng" giữa hai người. Lưu ý rằng trong bài báo này, để tránh phiền phức, tác giả đã quy ước hai người có họ hàng chỉ thông qua việc tồn tại một mối quan hệ họ hàng đơn trị. Thật ra nếu quan hệ đó là đa trị thì về mặt xã hội vẫn có thể xem như hai người đó có họ hàng, nhưng cần để ý rằng các mối quan hệ đa trị về cơ bản cũng chứa các mối quan hệ đơn trị, và lại quay về định nghĩa ban đầu.

#### 2.3.2. Quan hệ huyết thống giữa hai người

Huyết thống nghĩa là cùng dòng máu, cùng dòng máu nghĩa là có cùng tổ tiên. Từ đây tác giả đưa ra một định nghĩa sau khá thú vị:

**Định nghĩa:** Cho $$A, B \in P$$, ta nói $$A$$ có cùng huyết thống với $$B$$, ký hiệu $$A \bowtie B$$, nếu $$\exists m, n \in \mathbb{N}$$ sao cho $$p^m(A) \cap p^n(B) \ne \emptyset$$.

*Ví dụ:* $$A$$ và bố của $$A$$ (tức $$b(A)$$) có cùng huyết thống vì $$p^2(A) \cap p(b(A)) = \{m b(A), b^2(A)\} \ne \emptyset$$. Ta viết $$A \bowtie b(A)$$.

*Ví dụ:* $$A$$ và $$l(A)$$ không có cùng huyết thống.

*Nhận xét:* Quan hệ huyết thống không phải là một quan hệ tương đương. Nhưng rõ ràng nếu hai người có quan hệ huyết thống với nhau thì cũng có quan hệ họ hàng với nhau.

### 2.4. Một số kết quả thu được

#### 2.4.1. Về các mối quan hệ đơn trị

Từ một số kinh nghiệm thực tiễn, chúng ta có thể dễ dàng suy ra các quy tắc đối với các mối quan hệ họ hàng như sau:

- Bản thân của bản thân thì vẫn là bản thân:

$$i^n(X) = X, \quad \forall n \in \mathbb{N}$$

- Cha/mẹ của anh chị em ta cũng chính là cha mẹ của ta:

$$p(s'(X)) = p(X), \quad \forall s'(X) \in s(X)$$

- Bạn đời của ba là mẹ, bạn đời của mẹ là ba:

$$l(b(X)) = m(X), \quad l(m(X)) = b(X)$$

- Bạn đời của bạn đời của ta là chính ta (không xét trường hợp ly dị):

$$l(l(X)) = X$$

- Con của ba mình cũng là con của mẹ mình:

$$c(b(X)) = c(m(X)), \quad c(l(X)) = c(X)$$

- Anh chị em của anh chị em mình vẫn là anh chị em của mình:

$$s(s'(X)) = s(X), \quad \forall s'(X) \in s(X)$$

- Mình thuộc vào tập các con của ba mẹ mình:

$$X \in c(p'(X)), \quad \forall p'(X) \in p(X)$$

- Mình thuộc vào tập các anh chị em của mình:

$$X \in s(X)$$

#### 2.4.2. Một số định lý

Dưới đây là một số định lý mà tác giả đã đúc kết và chứng minh được. Phần chứng minh có thể sẽ có sai sót do năng lực của tác giả có hạn.

**Định lý:** Tập các quan hệ đơn trị cùng với phép hợp ánh xạ, tức $$(S, \circ)$$, là một nhóm (không giao hoán).

*Chứng minh:* Dành cho bạn đọc.

**Định lý:** $$Y \in c(X)$$ khi và chỉ khi $$s(Y) = c(X)$$.

*Chứng minh:*

- Chiều đảo: Hiển nhiên $$Y \in s(Y)$$, do $$s(Y) = c(X)$$ nên $$Y \in c(X)$$.
- Chiều thuận: Với $$Y \in c(X)$$, ta cần chứng minh $$c(X) \subset s(Y)$$ và $$s(Y) \subset c(X)$$. Lấy $$Z \in c(X)$$, khi đó $$\{Z, Y\} \subset c(X)$$, nghĩa là $$Z$$ và $$Y$$ có chung cha/mẹ là $$X$$, dẫn đến việc họ là anh chị em ruột với nhau, tức $$Z \in s(Y) \implies c(X) \subset s(Y)$$. Ngược lại, lấy $$T \in s(Y)$$, tức $$T$$ với $$Y$$ là anh chị em ruột, nên có cùng cha mẹ, mà $$Y \in c(X)$$ nên $$X$$ là cha/mẹ của $$Y$$, cũng là cha/mẹ của $$T$$, nên $$T \in c(X) \implies s(Y) \subset c(X)$$.

**Định lý:** Xét $$X \in P$$, khi đó: $$\forall n \in \mathbb{N}, \exists A \in P : A \in p^n(X)$$.

*Chứng minh:* Trước hết, định lý trên có thể phát biểu lại như sau: Xét $$X \in P$$, khi đó: $$\forall n \in \mathbb{N}, p^n(X) \ne \emptyset$$. Ta sẽ chứng minh bằng phương pháp quy nạp.

- Hiển nhiên $$p^0(X) = \{X\} \ne \emptyset$$, $$p^1(X) = \{b(X), m(X)\} \ne \emptyset$$ (vì nếu không có ba mẹ ta thì sẽ không ai sinh ra ta).
- Giả sử $$p^i(X) \ne \emptyset$$ với mọi $$i = 1, k$$, ta chứng minh $$p^{k+1}(X) \ne \emptyset$$.
- Thật vậy, theo định nghĩa đệ quy của $$p^{k+1}(X)$$:

$$p^{k+1}(X) := \bigcup_{Y \in p^k(X)} p(Y)$$

Do tất cả các $$p^i(Y), i = 1, k$$ đều khác rỗng nên hợp của chúng cũng khác rỗng, dẫn đến $$p^{k+1}(X) \ne \emptyset$$.

**Định lý:** Xét $$X \in P$$. Mọi mối quan hệ $$f \in S$$ của $$X$$ đều có thể phân tích được thành 1 trong các mối quan hệ sau:

$$f(X) = g \circ p_i(X); \quad f(X) = g \circ l(X);$$

$$f(X) = g \circ s_i(X); \quad f(X) = g \circ c_i(X)$$

với $$p_i(X) \in p(X), c_i(X) \in c(X), s_i(X) \in s(X)$$ và $$g$$ là một quan hệ đơn trị bất kỳ.

Định lý trên còn có thể được phát biểu dưới dạng: Mọi mối quan hệ $$f \in S$$ của $$X$$ có thể phân tích được dưới dạng $$f(X) = g \circ h(X)$$, với $$g$$ là một quan hệ đơn trị bất kỳ và $$h$$ là một quan hệ trực tiếp.

*Chứng minh:* Dành cho bạn đọc.

*Ví dụ:* Định nghĩa $$e r'(X)$$ là một người em rể (chồng của em gái) của $$X$$. Khi đó có thể phân tích: $$e r'(X) := l \circ e'(X)$$, với $$e'(X) \in s(X)$$ đại diện cho một người em gái của $$X$$, là một quan hệ trực tiếp của $$X$$.

## 3. Đôi lời của tác giả

### 3.1. Một số hạn chế của lý thuyết trên

Những ý tưởng tác giả đã suy nghĩ và trình bày cho bạn đọc vừa rồi vẫn còn khá sơ sài và tồn đọng những hạn chế như sau:

- Lý thuyết chưa mở rộng mối quan hệ cho các trường hợp của con nuôi, con riêng, cha mẹ kế... mà theo lý thuyết vẫn có thể được tính là họ hàng (một cách miễn cưỡng hoặc không).
- Lý thuyết chưa đề cập đến các trường hợp khá đặc biệt hoặc hy hữu như hai chị em ruột của gia đình này, mỗi người kết hôn với một trong hai anh em ruột của gia đình nọ; hay trường hợp chênh lệch tuổi tác, vai vế khi kết hôn,...
- ...

### 3.2. Một số hướng phát triển tiếp theo

Dựa trên những gì tác giả đã đặt nền móng (hoặc không), bạn đọc có thể mở rộng lý thuyết trên cho những vấn đề như sau:

- Vấn đề về thế hệ (Generation), vai vế,...
- Những trường hợp "hy hữu" như tác giả đã đề cập ở trên.
- Lý thuyết về việc "giải phương trình", tìm các mối quan hệ họ hàng bị ẩn từ "phương trình" cho trước.
- ...

Tác giả hy vọng bạn đọc đã cảm thấy một chút hứng thú đối với những gì tác giả đã trình bày ở trên. Những nội dung trình bày ở trên chỉ mang tính tham khảo và "giải trí" cho những ai muốn khám phá những thứ mới lạ hơn trong lĩnh vực Toán học.

Lời cuối cùng xin được chúc tất cả các bạn luôn dồi dào sức khỏe và luôn giữ được lòng yêu mến đối với Toán học của mình.

Thân ái!
