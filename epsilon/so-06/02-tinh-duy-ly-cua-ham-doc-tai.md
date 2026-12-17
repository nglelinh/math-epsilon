---
layout: epsilon_article
issue_slug: "so-06"
slug: "02-tinh-duy-ly-cua-ham-doc-tai"
section: "Toán học hiện đại"
title: "Tính duy lý của hàm độc tài"
author: "Ngô Quang Hưng (Đại học Buffalo, Mỹ)"
pages: "7–20"
year: 2015
lang: vi
permalink: /epsilon/so-06/tinh-duy-ly-cua-ham-doc-tai/
---

*Bài viết này chứng minh một định lý kinh điển của Kinh tế học, gọi là định lý bất khả thi của Arrow. Định lý có nhiều chứng minh ngắn gọn, chỉ khoảng nửa trang. Nhưng chúng ta sẽ chọn một con đường tương đối dài để đến cùng kết luận. Đích đến, như người ta thường nói, đôi khi không thú vị bằng đường đi.*

## 1. Định lý bất khả thi của Arrow

Marquis de Condorcet là một triết gia, nhà toán học, và nhà khoa học chính trị người Pháp sống ở thế kỷ 18. Năm 1785, ông viết bài *"Essay on the Application of Analysis to the Probability of Majority Decisions"* có ảnh hưởng sâu rộng đến lý thuyết chọn lựa xã hội, kinh tế học, và đến các thuật toán xếp hạng quảng cáo trên mạng. Condorcet là một trong những người đầu tiên mang (tính chặt chẽ của) Toán học vào nghiên cứu khoa học xã hội. Ông tham gia cách mạng Pháp, viết vài quyển sách bất hủ ủng hộ cho tinh thần Khai Sáng. Ông bị bắt giam gần một năm, và mất trong tù. Nhiều khả năng là do tự uống thuốc độc.

Ông khám phá ra "nghịch lý Condorcet". Đại để cái nghịch lý này như sau. Giả sử nhà nước cần đầu tư vào ngành giao thông (GT), y tế (YT), hoặc giáo dục (GD). Nhà nước làm trưng cầu dân ý. Mỗi người dân bỏ phiếu xếp hạng của riêng mình về tầm quan trọng của ba ngành này. Ví dụ, anh A bảo tôi nghĩ GD trước, rồi đến GT, rồi đến YT. Anh B chọn $$\text{YT} > \text{GD} > \text{GT}$$, vân vân. Thì khả năng sau đây có thể xảy ra: đa số mọi người xếp GD trên YT, đa số xếp YT trên GT, và đa số xếp GT trên GD. Đó là tính phi lý của chọn lựa xã hội. Khi biết cái nghịch lý Condorcet rồi, chúng ta đọc các thống kê xã hội cẩn thận hơn. Obama với McCain cãi nhau, đều lôi thống kê ra. Một ông bảo phải đầu tư cái này do đa số dân chúng ủng hộ cái này hơn cái kia, McCain bảo cái kia hơn cái nọ. Chúng ta nên nghĩ ngay đến khả năng vô lý của chọn lựa xã hội. Có khả năng cả Obama lẫn McCain đều đúng, nhưng đều... vô lý.

Đến năm 1950, Kenneth Arrow (giải Nobel kinh tế 1972) viết một bài báo rất nổi tiếng về các luật bầu cử [1], trong đó ông chứng minh một định lý nay ta gọi là định lý bất khả thi Arrow[^1]. Định lý Arrow nói rằng "hàm độc tài" là luật bầu cử duy nhất có tính "duy lý" tuyệt đối. Để phát biểu định lý này, ta định nghĩa thế nào là "độc tài", và thế nào là "duy lý".

Để đơn giản (nhưng không mất tính tổng quát) ta giả sử xã hội có 3 chọn lựa $$A$$–$$B$$–$$C$$ cần xếp hạng bằng bầu cử (GD–YT–GT, hoặc anh Ba–anh Tư–anh Sáu, hoặc bánh mì–sữa–bia). Mỗi phiếu bầu gồm ba đề mục. Đề mục thứ nhất xếp hạng $$A$$ hơn $$B$$ hoặc $$B$$ hơn $$A$$. Đề mục thứ hai xếp hạng cặp $$B, C$$; và đề mục thứ ba xếp hạng cặp $$A$$ và $$C$$. Nếu anh nào xếp hạng vòng tròn ($$A$$ hơn $$B$$, $$B$$ hơn $$C$$, và $$C$$ hơn $$A$$) thì anh ấy bị chập cheng, không cho bầu. Nói cách khác, ta giả sử tất cả các phiếu bầu đều hợp lệ, nghĩa là không phiếu nào xếp hạng vòng tròn.

Sau khi có tất cả các phiếu bầu thì xã hội sẽ dựa trên một luật bầu cử để có xếp hạng toàn xã hội của bộ ba $$A, B$$, và $$C$$, nghĩa là quyết định xem xã hội thích chọn lựa nào hơn giữa $$A$$ và $$B$$, giữa $$B$$ và $$C$$, và giữa $$C$$ và $$A$$. Luật bầu cử sẽ phải thỏa mãn một số tiên đề nhất định:

1. **Tính độc lập của các chọn lựa không liên quan**[^2] (IIA): việc xã hội xếp hạng $$A$$ hơn $$B$$ hay $$B$$ hơn $$A$$ thì độc lập với việc mọi người xếp $$C$$ cao thấp thế nào.
2. **Tính nhất trí** (còn gọi là hiệu suất Pareto): nếu mọi người đều thích $$A$$ hơn $$B$$ thì xã hội cũng phải chọn $$A$$ hơn $$B$$.
3. **Tính duy lý**: xã hội không thể xếp hạng quẩn quanh theo vòng tròn ($$A$$ hơn $$B$$, $$B$$ hơn $$C$$, và $$C$$ hơn $$A$$).
4. **Không độc tài**: xếp hạng của xã hội không thể luôn giống hệt như xếp hạng của một anh Tám Tàng nào đó mà không đếm xỉa gì đến phần còn lại của xã hội.

Arrow chứng minh rằng không có luật bầu cử nào thỏa cả bốn điều kiện trên, nếu như tất cả các phiếu cá nhân đều hợp lệ. (Bài báo của Arrow khá là dài dòng văn tự. Với mỗi giả thuyết, tiên đề, ông lại đá sang triết lý và vài kết quả trước đó.) Định lý của Arrow thật sự là một định lý mang tính tổ hợp, và có các chứng minh tổ hợp ngắn gọn.

Phần mô tả ở trên không đủ cụ thể về mặt Toán học để ta chứng minh. Một kỹ năng quan trọng mà người làm Toán ứng dụng cần có là khả năng "Toán học hoá" đối tượng được nghiên cứu trong ngành ứng dụng. Bước "Toán học hoá" vấn đề này đôi khi quan trọng không kém bước giải quyết vấn đề.

Một mô hình Toán học của vấn đề chọn lựa xã hội này như sau. Giả sử có $$n$$ phiếu bầu. Phiếu bầu thứ $$i$$ được đại diện bằng một bộ ba $$(x_i, y_i, z_i) \in \{-1, 1\}^3$$, trong đó

$$x_i = \begin{cases} 1 & \text{nếu phiếu } i \text{ chọn } A > B \\ -1 & \text{nếu phiếu } i \text{ chọn } B > A \end{cases}$$

$$y_i = \begin{cases} 1 & \text{nếu phiếu } i \text{ chọn } B > C \\ -1 & \text{nếu phiếu } i \text{ chọn } C > B \end{cases}$$

$$z_i = \begin{cases} 1 & \text{nếu phiếu } i \text{ chọn } C > A \\ -1 & \text{nếu phiếu } i \text{ chọn } A > C \end{cases}$$

(Lý do ta chọn $$\{-1, 1\}$$ thay vì $$\{0, 1\}$$, $$\{\text{true}, \text{false}\}$$ sẽ trở nên rõ ràng hơn dưới đây.) Định nghĩa hàm $$\mathrm{NAE} : \{-1, 1\}^3 \to \{0, 1\}$$ như sau[^3]: $$\mathrm{NAE}(a, b, c) = 0$$ nếu và chỉ nếu $$a = b = c$$. Khi đó, phiếu $$(x_i, y_i, z_i)$$ là phiếu hợp lệ nếu $$\mathrm{NAE}(x_i, y_i, z_i) = 1$$. Với $$n$$ phiếu bầu thì ta có ba vectors $$\mathbf{x} = (x_i)_{i=1}^n$$, $$\mathbf{y} = (y_i)_{i=1}^n$$, $$\mathbf{z} = (z_i)_{i=1}^n \in \{-1, 1\}^n$$. Bây giờ ta mô hình xem bốn tính chất trên phát biểu về mặt toán học như thế nào:

1. Tính chất IIA nói rằng chọn lựa của xã hội có thể đúc kết bằng ba hàm số $$f, g, h : \{-1, 1\}^n \to \{-1, 1\}$$, trong đó

$$f(\mathbf{x}) = \begin{cases} 1 & \text{nếu xã hội chọn } A > B \\ -1 & \text{nếu xã hội chọn } B > A \end{cases}$$

$$g(\mathbf{y}) = \begin{cases} 1 & \text{nếu xã hội chọn } B > C \\ -1 & \text{nếu xã hội chọn } C > B \end{cases}$$

$$h(\mathbf{z}) = \begin{cases} 1 & \text{nếu xã hội chọn } C > A \\ -1 & \text{nếu xã hội chọn } A > C \end{cases}$$

2. Tính nhất trí nói là với mọi $$x \in \{-1, 1\}$$, thì $$f(x, \dots, x) = x$$, $$g(x, \dots, x) = x$$ và $$h(x, \dots, x) = x$$.
3. Tính duy lý nói là không tồn tại bộ phiếu hợp lệ $$(\mathbf{x}, \mathbf{y}, \mathbf{z})$$ mà lại cho ra chọn lựa xã hội không hợp lệ $$f(\mathbf{x}) = g(\mathbf{y}) = h(\mathbf{z})$$.
4. Tính không độc tài mô hình hoá như sau. Với $$i \in [n]$$, gọi $$\mathrm{Dict}_i$$ là hàm độc tài[^4] thứ $$i$$, trả về phiếu bầu của $$x_i$$, nghĩa là $$\mathrm{Dict}_i(\mathbf{x}) = x_i$$. Tính không độc tài nói rằng $$f, g, h \neq \mathrm{Dict}_i$$, với mọi $$i \in [n]$$.

Từ tính nhất trí và tính duy lý có thể suy ra rằng $$f \equiv g \equiv h$$. Ta lập luận như sau. Xét bộ ba $$\mathbf{x}$$, $$\mathbf{y} = -\mathbf{x}$$, và $$\mathbf{z} = (f(\mathbf{x}), \cdots, f(\mathbf{x}))$$. Do tính nhất trí ta có $$h(\mathbf{z}) = f(\mathbf{x})$$. Như vậy để cho chọn lựa xã hội có tính duy lý thì $$g(\mathbf{y}) \neq f(\mathbf{x})$$; nghĩa là $$g(-\mathbf{x}) = -f(\mathbf{x})$$ với mọi $$\mathbf{x}$$. Tương tự ta có $$g(-\mathbf{x}) = -h(\mathbf{x})$$ với mọi $$\mathbf{x}$$. Do đó $$f \equiv h$$. Lập luận đối xứng dẫn đến $$f \equiv g \equiv h$$.

Tóm lại, chọn lựa của toàn xã hội có thể được mô tả bằng **một** hàm số $$f : \{-1, 1\}^n \to \{-1, 1\}$$. Và ta cần tìm một hàm $$f$$ sao cho

- Nếu $$(\mathbf{x}, \mathbf{y}, \mathbf{z})$$ là bộ phiếu hợp lệ thì $$\mathrm{NAE}(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z})) = 1$$. (Đây là tính duy lý của chọn lựa xã hội.)
- $$f \neq \mathrm{Dict}_i$$ với mọi $$i \in [n]$$. (Hàm chọn lựa xã hội không nên là hàm độc tài.)

Định lý Arrow nói rằng không có hàm $$f$$ nào thoả hai tính chất trên cùng một lúc. (Lưu ý rằng tất cả các hàm độc tài đều là các hàm duy lý!) Chúng ta sẽ chứng minh định lý Arrow bằng phân tích Fourier của các hàm nhị phân. Chứng minh này là phát kiến tuyệt vời của Gil Kalai [2]. Việc nghiên cứu các hàm nhị phân (còn gọi là hàm Bool[^5]) là một đề tài quan trọng trong lý thuyết máy tính. Nó quan trọng một cách hiển nhiên vì máy tính xử lý các bít nhị phân $$\{0, 1\}$$. Nhưng cụ thể hơn, môn giải tích các hàm nhị phân có ứng dụng rất cụ thể trong lý thuyết tính toán hiện đại. Phương pháp giải tích để nghiên cứu các hàm nhị phân là ta tìm cách viết chúng thành tổ hợp tuyến tính của các hàm đơn giản hơn. Để làm được điều này ta cần biến đổi Fourier rời rạc (DFT). Để mô tả DFT một cách tổng quát ta cần lý thuyết biểu diễn nhóm. Do đó ta bắt đầu với lý thuyết biểu diễn.

## 2. Sơ lược lý thuyết biểu diễn nhóm

Lý thuyết biểu diễn nhóm cho phép ta nghiên cứu các nhóm (trong đại số trừu tượng) dùng đại số tuyến tính. (Đại số tuyến tính vạn tuế!) Bằng cách này, một số vấn đề, đặc tính của các nhóm trừu tượng có thể được giải quyết và tìm hiểu dùng các công cụ của đại số tuyến tính. Từ góc nhìn tổ hợp, quyển "Nhóm đối xứng" của Bruce Sagan rất thú vị [3].

Trước hết ta định nghĩa *biểu diễn ma trận*[^6] của một nhóm. Một biểu diễn ma trận $$n$$ chiều của một nhóm $$G$$ là một phép đồng cấu[^7] $$\rho : G \to \mathrm{GL}_n(\mathbb{F})$$ trong đó $$\mathbb{F}$$ là một trường đại số, ví dụ như trường số phức, còn $$\mathrm{GL}_n(\mathbb{F})$$ là nhóm tuyến tính tổng quát[^8] bậc $$n$$ trên trường $$\mathbb{F}$$. Tổng quát hơn, ta không nhất thiết phải biểu diễn nhóm bằng các ma trận. Gọi $$V$$ là một không gian vector có số chiều hữu hạn. Gọi $$\mathrm{GL}(V)$$ là nhóm các biến đổi tuyến tính trên $$V$$ (nghĩa là $$\mathrm{GL}(V)$$ là tập hợp các ánh xạ tuyến tính khả nghịch). Một phép biểu diễn của nhóm $$G$$ trên không gian $$V$$ là phép đồng cấu

$$\rho : G \to \mathrm{GL}(V).$$

Nói cách khác, một biểu diễn là một luật gán: ta gán cho mỗi phần tử $$g$$ của nhóm $$G$$ một ánh xạ $$\rho(g) \in \mathrm{GL}(V)$$ sao cho phép gán này tương thích với các hoạt động của nhóm $$G$$. Nếu có một bộ vector cơ sở của $$V$$ thì ta có thể dễ dàng chuyển $$\rho$$ thành một phép biểu diễn ma trận. (Trong trường hợp đó, mỗi phần tử $$g \in G$$ sẽ có tương ứng một ma trận khả nghịch $$\rho(g)$$.)

**Ví dụ 1.** *Xét nhóm $$G = \mathbb{Z}_n$$. Ánh xạ $$\rho : G \to \mathrm{GL}_m(\mathbb{R})$$ gán mỗi phần tử $$k \in \{0, \dots, n-1\}$$ một ma trận $$\rho(k)$$ khả nghịch $$m \times m$$, sao cho, với mọi $$j, k \in \mathbb{Z}_n$$, ta có*

$$\rho(j + k) = \rho(j)\rho(k).$$

*(Đây là định nghĩa của phép đồng cấu.) Do đó, $$\rho(0)$$ phải là ma trận đơn vị. Và, với mọi $$k$$ ta có $$\rho(k) = \rho(1)^k$$. Nghĩa là, sau khi đã chọn ma trận khả nghịch $$\rho(1)$$ sao cho $$\rho(1)^n = \rho(0) = \mathbf{I}_m$$ (nếu được) thì phần còn lại của $$\rho$$ là hoàn toàn xác định.*

Trong phần còn lại của bài này, để đơn giản vấn đề ta chỉ xét $$V$$ là một không gian tuyến tính $$m$$ chiều trên trường số phức (hiểu là $$V = \mathbb{C}^m$$). Như hầu hết các đối tượng trừu tượng khác trong toán học, ta tìm cách chia một phép biểu diễn nhóm thành các thành phần nhỏ hơn, cho đến khi "tối giản". Từ đó, ta có thể nghiên cứu một cấu trúc lớn bằng các cấu trúc tối giản, với hy vọng là nhiều câu hỏi dễ trả lời hơn.

Một không gian con $$W$$ của $$V$$ được gọi là *$$G$$-bất biến* nếu các phần tử của $$G$$ tương ứng với các ánh xạ từ $$W$$ vào $$W$$. Cụ thể hơn, nếu với mọi $$\mathbf{w} \in W$$ và $$g \in G$$ ta có $$\rho(g)\mathbf{w} \in W$$ thì $$W$$ được gọi là $$G$$-bất biến. Tất nhiên, nếu $$W$$ là $$G$$-bất biến thì ánh xạ thu hẹp của $$\rho$$ trên $$W$$ cũng là một biểu diễn của $$G$$.

Hai không gian bất biến tầm thường là $$V$$ và $$\{\vec{0}\}$$. Nếu ngoài hai không gian tầm thường này ra, $$V$$ không còn không gian con $$G$$-bất biến nào khác, thì $$\rho$$ được gọi là một *biểu diễn tối giản* của $$G$$.

Nếu $$V$$ là tổng trực tiếp[^9] của hai không gian con $$G$$-bất biến $$W_1$$ và $$W_2$$, ký hiệu là $$V = W_1 \oplus W_2$$, thì phép biểu diễn $$\rho$$ trên $$V$$ là tổng trực tiếp của $$\rho_1$$ và $$\rho_2$$, viết là $$\rho = \rho_1 \oplus \rho_2$$, trong đó $$\rho_1$$ và $$\rho_2$$ là các thu hẹp của $$\rho$$ trên $$W_1$$ và $$W_2$$, theo thứ tự. Nếu $$\rho$$ là phép biểu diễn tối giản $$\rho$$ không phải là tổng trực tiếp của các phép biểu diễn khác, ngoại trừ cái tổng tầm thường $$V \oplus \{\vec{O}\}$$.

**Ví dụ 2.** *Xét nhóm $$G = \mathbb{Z}_{2n}$$, và ánh xạ $$\rho : G \to \mathrm{GL}_2(\mathbb{C})$$ định nghĩa như sau:*

$$\begin{aligned}
\rho(0) &= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = \mathbf{I}_2 \\
\rho(1) &= \begin{bmatrix} e^{\pi i / n} & 0 \\ 0 & -e^{\pi i / n} \end{bmatrix} \\
\rho(k) &= \rho(1)^k, \quad k \in \mathbb{Z}_{2n}.
\end{aligned}$$

*(Lưu ý rằng $$i$$ là số phức và $$\rho(1)^{2n} = \rho(0)$$ như ý.) Trong ví dụ này thì $$V = \mathbb{C}^2$$. Xét*

$$W_1 = \left\{\begin{bmatrix} a \\ 0 \end{bmatrix} : a \in \mathbb{C}\right\} \qquad W_2 = \left\{\begin{bmatrix} 0 \\ b \end{bmatrix} : b \in \mathbb{C}\right\}.$$

*Dễ thấy $$W_1$$ là một không gian $$G$$-bất biến, tại vì với mọi $$k \in \mathbb{Z}_{2n}$$ và mọi $$\mathbf{w} = \begin{bmatrix} a \\ 0 \end{bmatrix} \in W_1$$, ta có*

$$\rho(k)\mathbf{w} = \begin{bmatrix} e^{k\pi i / n} & 0 \\ 0 & -e^{k\pi i / n} \end{bmatrix} \begin{bmatrix} a \\ 0 \end{bmatrix} = \begin{bmatrix} a e^{k\pi i / n} \\ 0 \end{bmatrix} \in W_1.$$

*Tương tự, $$W_2$$ cũng bất biến. Ngoài ra $$\mathbb{C}^2 = W_1 \oplus W_2$$ vì*

$$\begin{bmatrix} a \\ b \end{bmatrix} = \begin{bmatrix} a \\ 0 \end{bmatrix} + \begin{bmatrix} 0 \\ b \end{bmatrix}$$

*với mọi vector $$\begin{bmatrix} a \\ b \end{bmatrix} \in \mathbb{C}^2$$. Vì thế, $$\rho$$ không phải là biểu diễn tối giản. Hai thu hẹp $$\rho_1$$ và $$\rho_2$$ của $$\rho$$ định nghĩa như sau:*

$$\begin{aligned}
\rho_1(0) &= \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} & \rho_2(0) &= \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} \\
\rho_1(k) &= \begin{bmatrix} e^{\pi i k / n} & 0 \\ 0 & 0 \end{bmatrix} & \rho_2(k) &= \begin{bmatrix} 0 & 0 \\ 0 & -e^{\pi i k / n} \end{bmatrix}
\end{aligned}$$

*là các biểu diễn tối giản có số chiều bằng 1.*

Đến đây ta có đủ kiến thức để phát biểu một định lý cực kỳ đơn giản và quan trọng của lý thuyết biểu diễn: định lý Maschke. Định lý này tương tự như định lý "phân tích ra thừa số nguyên tố", hoặc định lý cơ bản của đại số rằng các đa thức đều là tích của đơn thức tuyến tính. Heinrich Maschke (1853–1908) là một nhà Toán học người Đức. Ông từng theo học các người khổng lồ Weierstrass, Kummer và Kronecker. Tốt nghiệp năm 1880, không tìm được vị trí ở Đức, ông di cư sang Mỹ, nhận được một vị trí trong khoa Toán mới mở của Đại Học Chicago, nơi một nhà Toán học lừng danh của Việt Nam hiện nay đang làm việc; anh cũng là một chuyên gia về lý thuyết biểu diễn.

**Định lý 2.1 (Định lý Maschke).** *Bất kỳ phép biểu diễn (phức) nào trên một nhóm hữu hạn $$G$$ đều là tổng của các phép biểu diễn tối giản.*

*Chứng minh.* Ta chỉ cần chứng minh rằng, nếu $$\rho$$ chưa tối giản thì $$\rho = \rho_1 \oplus \rho_2$$ và $$\rho_1, \rho_2$$ có số chiều nhỏ hơn. Giả sử $$W \subseteq V$$ là một không gian con $$G$$-bất biến không tầm thường. Ta chứng minh rằng tồn tại $$W^\perp$$ sao cho $$W \oplus W^\perp = V$$ và $$W^\perp$$ cũng $$G$$-bất biến. Gọi $$\{\cdot, \cdot\}$$ là một dạng Hermit[^10] tuỳ ý trên không gian $$V$$, dễ chứng minh rằng dạng song tuyến sau đây

$$\langle \mathbf{v}, \mathbf{w} \rangle = \frac{1}{\lvert G \rvert} \sum_{g \in G} \{\rho(g)\mathbf{v}, \rho(g)\mathbf{w}\}$$

là $$G$$-bất biến: $$\langle \mathbf{v}, \mathbf{w} \rangle = \langle \rho(g)\mathbf{v}, \rho(g)\mathbf{w} \rangle$$, $$\forall g \in G, \mathbf{v}, \mathbf{w} \in V$$. Từ đó, không gian trực giao $$W^\perp$$ của $$W$$ định nghĩa theo dạng song tuyến này[^11] cũng là $$G$$-bất biến. $$\square$$

Như vậy, ta có thể nghiên cứu các phép biểu diễn dùng các phép biểu diễn "đơn giản hơn" một chút. Tuy nhiên, một phép biểu diễn vẫn là một đối tượng rất phức tạp để mô tả (nó là một phép đồng cấu thỏa mãn một số tính chất đại số, hoặc cũng có thể xem nó là một ma trận nếu ta chọn trước một hệ cơ sở trên không gian $$V$$). Thậm chí, có bao nhiêu phép biểu diễn (không đẳng cấu[^12] với nhau) ta cũng không biết. Có thể có vô hạn các phép biểu diễn không? Làm thế nào để phân loại chúng?

Để phân loại các phép biểu diễn, có một cách để loại bỏ đa số thông tin về phép biểu diễn, chỉ giữ lại một vài con số! Các con số này chứa rất nhiều thông tin về phép biểu diễn, và ta có thể dùng chúng để phân loại các phép biểu diễn. Kết quả này là một trong những định lý đẹp nhất trong đại số.

Các con số "kỳ diệu" này được chứa trong một hàm gọi là *hàm đặc trưng*[^13] của phép biểu diễn. Hàm đặc trưng $$\chi$$ của phép biểu diễn $$\rho$$ trên nhóm $$G$$ là một hàm $$\chi : G \to \mathbb{C}$$ định nghĩa như sau

$$\chi(g) = \mathrm{trace}(\rho(g)).$$

(Nhớ rằng $$\rho(g)$$ là một toán tử tuyến tính khả nghịch trên không gian phức $$V$$, cái vết[^14] $$\mathrm{trace}(\rho(g))$$ của $$\rho(g)$$ là tổng các trị đặc trưng của nó. Hàm đặc trưng $$\chi$$ cũng là một vector mà các tọa độ được đánh chỉ số bởi các thành viên của nhóm $$G$$.)

**Ví dụ 3.** *Lại xét nhóm $$G = \mathbb{Z}_n$$ và một biểu diễn $$\rho : G \to \mathrm{GL}_m(\mathbb{C})$$. Gọi $$\chi$$ là hàm đặc trưng của biểu diễn này, thì*

$$\chi(0) = \mathrm{trace}(\rho(0)) = \mathrm{trace}(\mathbf{I}_m) = m.$$

*Và với mọi $$k \in \mathbb{Z}_n$$ ta có*

$$\chi(k) = \mathrm{trace}(\rho(k)) = \mathrm{trace}(\rho(1)^k) = \sum_{i=1}^m \lambda_i^k$$

*trong đó $$\lambda_i$$ là các trị đặc trưng của $$\rho(1)$$. Xét vector đặc trưng $$\mathbf{v} \in \mathbb{C}^m$$ tương ứng với $$\lambda_i$$, thì $$\rho(1)\mathbf{v} = \lambda_i\mathbf{v}$$. Do đó, $$\rho(1)^n\mathbf{v} = \lambda_i^n\mathbf{v}$$. Mà $$\rho(1)^n = \mathbf{I}_m$$. Do đó, $$\lambda_i$$ là một trong các căn bậc $$n$$ của $$1$$.*

Tổng quát hơn, định nghĩa số chiều của một hàm đặc trưng là số chiều của không gian $$V$$ của phép biểu diễn. Định nghĩa một tích vô hướng Hermit giữa các hàm đặc trưng như sau:

$$\langle \chi, \chi' \rangle = \frac{1}{\lvert G \rvert} \sum_{g \in G} \overline{\chi(g)}\chi'(g). \tag{2.1}$$

($$\overline{a}$$ là liên hợp phức của $$a$$.) Hàm đặc trưng của phép biểu diễn chứa cực kỳ nhiều thông tin về phép biểu diễn. Sau đây là vài kết luận quan trọng:

- $$\chi(\mathbf{1})$$ chính là số chiều của phép biểu diễn. (Lưu ý rằng $$\mathbf{1}$$ là phần tử đơn vị của nhóm $$G$$. Nếu $$G = \mathbb{Z}_n$$ thì $$\mathbf{1}$$ là số nguyên $$0$$.)
- $$\chi(g) = \chi(hgh^{-1})$$, với mọi phần tử $$g, h \in G$$, nghĩa là hàm đặc trưng có giá trị như nhau trên mỗi lớp liên hợp[^15] của nhóm.
- $$\chi(g^{-1}) = \overline{\chi(g)}$$
- Hàm đặc trưng của $$\rho \oplus \rho'$$ là tổng $$\chi + \chi'$$ của các hàm đặc trưng thành phần $$\chi, \chi'$$.
- Gọi $$N = \lvert G \rvert$$, và $$\rho_1, \rho_2, \dots$$ là các đại diện của các lớp đẳng cấu của các phép biểu diễn tối giản trên $$G$$, và gọi $$\chi_i$$ là hàm đặc trưng của $$\rho_i$$. Ta có:
  - Các vectors $$\chi_i$$ vuông góc với nhau và có chiều dài đơn vị. Gọi $$c$$ là tổng số các lớp liên hợp của nhóm. Gọi $$\mathcal{C}$$ là không gian vector của các hàm $$f : G \to \mathbb{C}$$ sao cho $$f$$ có giá trị như nhau trên mỗi lớp liên hợp của $$G$$. Ta có, các hàm đặc trưng $$\chi_i$$ tạo thành một hệ cơ sở trực chuẩn của $$\mathcal{C}$$. (Ta sẽ dùng tính chất này để nói thêm về biến đổi Fourier rời rạc trên các nhóm Abel trong đề mục tới.)
  - Tổng số các lớp đẳng cấu của các phép biểu diễn tối giản bằng với tổng số các lớp liên hợp của nhóm $$G$$. Gọi $$r$$ là tổng số này.
  - Gọi $$d_i$$ là số chiều của $$\rho_i$$, ta có $$d_i$$ chia hết cho $$N$$, và

    $$N = d_1^2 + \cdots + d_r^2.$$

- Một hàm đặc trưng bất kỳ của nhóm đều có thể biểu diễn (theo một cách duy nhất) thành tổ hợp tuyến tính của các hàm đặc trưng tối giản.
- Hai phép biểu diễn có hàm đặc trưng giống nhau thì đẳng cấu với nhau.
- Một hàm đặc trưng $$\chi$$ là tối giản nếu và chỉ nếu nó có chiều dài đơn vị (nghĩa là $$\langle \chi, \chi \rangle = 1$$).
- Nếu $$G$$ là một nhóm Abel thì các biểu diễn tối giản của nó đều có số chiều bằng 1.

Có một hệ quả tuyệt đẹp của lý thuyết biểu diễn nhóm khi $$G$$ là nhóm các hoán vị của $$n$$ phần tử. Gọi $$f^\lambda$$ là số các *standard Young tableaux* dạng $$\lambda$$. Ta có:

$$\sum_{\lambda \vdash n} (f^\lambda)^2 = n!$$

Định lý này cũng có thể chứng minh bằng giải thuật Robinson-Schensted.

## 3. Biến đổi Fourier rời rạc

Tôi học về biến đổi Fourier rời rạc (DFT) lần đầu tiên vào khoảng năm 1993. Học xong thấy rất hoang mang, theo kiểu: nếu lấy vector này, tính toán thế này, thì ra các hệ số thế kia, nhưng không hiểu ý tưởng nằm sau các công thức đó. Sau khám phá ra là DFT chẳng qua là một phép thay đổi cơ sở trong không gian tuyến tính. Từ đó thấy mọi thứ rõ ràng, dễ hiểu hẳn ra.

### 3.1. Biểu diễn nhóm Abel hữu hạn

Các biểu diễn tối giản của một nhóm Abel bất kỳ đều là các biểu diễn với số chiều bằng một. Nếu nhóm có $$n$$ phần tử thì có $$n$$ hàm đặc trưng trực giao. Nhóm tuần hoàn là một nhóm Abel. Nhóm tuần hoàn $$\mathbb{Z}_n$$ có đúng $$n$$ hàm đặc trưng tối giản $$\chi_a, a \in \mathbb{Z}_n$$. Mỗi hàm đặc trưng $$\chi_a$$ là một vector trong trường vector phức $$\mathbb{C}^n$$, định nghĩa là $$\chi_a(b) = \omega_n^{ab}$$, trong đó $$\omega_n = e^{2\pi i / n}$$ là căn nguyên thuỷ. Các hàm đặc trưng này là một hệ trực chuẩn theo tích Hermit (2.1):

$$\langle \chi_a, \chi_b \rangle = \frac{1}{n} \sum_{c \in \mathbb{Z}_n} \overline{\chi_a(c)}\chi_b(c) = \delta_{ab}.$$

($$\delta_{ab} = 1$$ nếu $$a = b$$ và $$0$$ nếu $$a \neq b$$.)

Định lý cơ bản của các nhóm Abel hữu hạn nói rằng các nhóm Abel hữu hạn $$G$$ đều có thể viết dưới dạng tổng trực tiếp của các nhóm tuần hoàn: $$G \cong \mathbb{Z}_{m_1} \oplus \cdots \oplus \mathbb{Z}_{m_k}$$. Các biểu diễn tối giản của nhóm $$G$$ là tăng sờ của các biểu diễn tối giản của các nhóm tuần hoàn $$\mathbb{Z}_{m_i}$$. Các hàm đặc trưng tối giản của nhóm $$G$$ là tích tăng sờ của các hàm đặc trưng tối giản của các nhóm tuần hoàn $$\mathbb{Z}_{m_i}$$. Với mỗi phần tử $$\mathbf{a} = (a_1, \cdots, a_k) \in \mathbb{Z}_{m_1} \oplus \cdots \oplus \mathbb{Z}_{m_k}$$, ta có một hàm đặc trưng tối giản $$\chi_{\mathbf{a}}$$ của nhóm $$G$$ định nghĩa như sau: với một "tọa độ" $$\mathbf{b} = (b_1, \cdots, b_k) \in \mathbb{Z}_{m_1} \oplus \cdots \oplus \mathbb{Z}_{m_k}$$ thì

$$\chi_{\mathbf{a}}(\mathbf{b}) = \prod_{i=1}^k \omega_{m_i}^{a_i b_i} = \omega_{m_1}^{a_1 b_1} \cdots \omega_{m_k}^{a_k b_k}.$$

Một trường hợp đặc biệt của nhóm Abel hữu hạn rất quan trọng trong bài này và trong khoa học Máy Tính nói chung là $$G = \mathbb{Z}_2^n = \{0, 1\}^n$$. Mỗi phần tử của $$G$$ là một đỉnh của khối lập phương $$n$$-chiều, là một phép gán sự thật[^16] vào $$n$$ biến nhị phân, hoặc là một tập con $$S \subseteq [n]$$ trong đó $$S$$ là tập các tọa độ bằng 1 của phần tử. Ở đây, nhóm $$G$$ có $$N = 2^n$$ phần tử, và vì thế $$N$$ hàm đặc trưng. Do $$\omega_2 = -1$$, với mỗi cặp $$\mathbf{a}, \mathbf{b} \in \mathbb{Z}_2^n$$ ta có $$\chi_{\mathbf{a}}(\mathbf{b}) = (-1)^{\mathbf{a}\cdot\mathbf{b}}$$.

Thay vì dùng $$\mathbf{a}, \mathbf{b}$$ để đánh số các hàm đặc trưng và các tọa độ của chúng, ta có thể dùng các tập con $$A, B$$ của $$[n]$$ để đánh chỉ số, trong đó $$A = \{i \mid a_i = 1\}$$, và $$B = \{i \mid b_i = 1\}$$. Theo cách này, bộ các hàm đặc trưng có thể định nghĩa bằng $$\chi_A(B) = (-1)^{\lvert A \cap B \rvert}$$. Còn nếu chúng ta dùng $$\mathbf{b} \in \mathbb{Z}_2^n$$ làm tham số thì $$\chi_A(\mathbf{b}) = (-1)^{\sum_{i \in A} b_i}$$. Bạn nên làm quen với việc chuyển qua lại giữa các tập con và các vectors của $$\mathbb{Z}_2^n$$.

Lý do chính chúng ta quan tâm đến các hàm đặc trưng tối giản của nhóm $$\mathbb{Z}_2^n$$ là như sau. Ta cần nghiên cứu các hàm nhị phân gồm $$n$$ biến nhị phân kiểu như $$f : \{0, 1\}^n \to \{0, 1\}$$. Mỗi hàm loại này có thể xem là một vector trong không gian $$\{0, 1\}^N$$. Dĩ nhiên, chúng cũng là các vectors trong không gian $$\mathbb{R}^N$$ và $$\mathbb{C}^N$$. Như đã phân tích ở trên, các hàm đặc trưng tối giản là một cơ sở trực chuẩn của không gian $$\mathbb{C}^N$$. Vì thế, một hàm nhị phân $$n$$ biến bất kỳ, nếu viết thành một vector trong không gian $$\mathbb{C}^N$$, đều là tổ hợp tuyến tính của các hàm đặc trưng tối giản.

Thay vì làm việc trên không gian vector $$\mathbb{C}^N$$, một cách tương đương chúng ta cũng có thể làm việc trên không gian (tuyến tính) của hàm số $$f : \{0, 1\}^n \to \mathbb{C}$$. Hàm $$f : \{0, 1\}^n \to \mathbb{C}$$ bất kỳ đều có thể biểu diễn dưới dạng

$$f(\mathbf{y}) = \sum_{S \subseteq [n]} \hat{f}_S \chi_S(\mathbf{y}) = \sum_{S \subseteq [n]} \hat{f}_S (-1)^{\sum_{i \in S} y_i}.$$

Để cái đám $$y_i$$ trên số mũ thì hơi khó chịu. Chúng ta đổi biến. Đặt $$x_i = (-1)^{y_i}$$. Nghĩa là nếu $$y_i = 0$$ (FALSE) thì $$x_i = 1$$, còn $$y_i = 1$$ (TRUE) thì $$x_i = -1$$. Thì ta có phát biểu sau đây:

**Bổ đề 1.** *Mọi hàm $$f : \{-1, 1\}^n \to \mathbb{C}$$ đều có thể viết dưới dạng*

$$f(\mathbf{x}) = \sum_{S \subseteq [n]} \hat{f}_S \chi_S(\mathbf{x}),$$

*trong đó (lạm dụng ký hiệu một chút) $$\chi_S : \{-1, 1\}^n \to \{-1, 1\}$$ là một hàm đơn thức[^17]*

$$\chi_S(\mathbf{x}) = \chi_S(x_1, \cdots, x_n) = \prod_{i \in S} x_i.$$

Đám hàm $$\chi_S$$ bây giờ gọi là *hệ cơ sở đơn thức* của các hàm $$f : \{-1, 1\}^n \to \mathbb{C}$$. Nhớ rằng cái hệ cơ sở đơn thức này là một hệ cơ sở trực chuẩn của không gian các hàm $$f : \{-1, 1\}^n \to \mathbb{C}$$. Trong đó, "tích vô hướng" của hai hàm $$f, g$$ bất kỳ được định nghĩa là

$$\langle f, g \rangle = \frac{1}{2^n} \sum_{\mathbf{x} \in \{-1, 1\}^n} f(\mathbf{x})\overline{g(\mathbf{x})} = \underset{\mathbf{x}}{\mathbb{E}}\left[f(\mathbf{x})\overline{g(\mathbf{x})}\right],$$

trong đó trị kỳ vọng ở vế phải tính trên phân bố đều của các vectors $$\mathbf{x} \in \{-1, 1\}^n$$. Chúng ta sẽ thấy rằng hiểu tích vô hướng của hai hàm là trị kỳ vọng của tích như trên rất hữu dụng về sau.

### 3.2. Biến đổi Fourier rời rạc

Ý tưởng chính của biến đổi Fourier rời rạc chỉ là một phát biểu cơ bản của đại số tuyến tính: các vector trong một không gian vector đều là tổ hợp tuyến tính của một hệ cơ sở bất kỳ của không gian đó. (Xem thêm bài của Terry Tao giới thiệu về biến đổi Fourier nói chung, và quyển sách tuyệt vời của anh Vũ Hà Văn và Terry Tao có các ứng dụng của giải tích đồng điều trong toán tổ hợp [4]).

Trong ngữ cảnh của chúng ta, mỗi hàm $$f : \{-1, 1\}^n \to \mathbb{R}$$ đều là tổ hợp tuyến tính của các hàm đơn thức:

$$f(\mathbf{x}) = \sum_{S \subseteq [n]} \hat{f}_S \chi_S(\mathbf{x}),$$

Tổ hợp này là duy nhất. Các hệ số $$\hat{f}_S = \langle f, \chi_S \rangle$$ gọi là các *hệ số Fourier* của $$f$$. Chúng là các số thực vì $$f$$ và $$\chi_S$$ là các vectors thực. Từ giờ trở đi chúng ta có thể làm việc luôn trên không gian $$\mathbb{R}^N$$ thay vì $$\mathbb{C}^N$$ và không cần cái liên hợp khi tính tích vô hướng của hai vectors nữa. Hệ cơ sở đơn thức $$\chi_S$$ cũng được gọi là *hệ cơ sở Fourier*.

Hai đẳng thức cơ bản nhất của biến đổi Fourier là

- **đẳng thức Plancherel**

  $$\underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x})g(\mathbf{x})] = \langle f, g \rangle = \sum_{S \subseteq [n]} \hat{f}_S \hat{g}_S = N\langle \hat{f}, \hat{g} \rangle$$

- và trường hợp đặc biệt là **đẳng thức Parseval**

  $$\underset{\mathbf{x}}{\mathbb{E}}[f^2(\mathbf{x})] = \langle f, f \rangle = \sum_{S \subseteq [n]} \hat{f}_S^2.$$

Dễ chứng minh hai đẳng thức trên từ định nghĩa và tính trực chuẩn của các $$\chi_S$$. (Đôi khi, để đảm bảo tính đối xứng người ta định nghĩa tích vô hướng như trên nhưng chia cho căn bậc hai của $$N$$.)

## 4. Luật bầu cử và biến đổi Fourier cho các hàm nhị phân

### 4.1. Luật bầu cử nói chung

Trong trường hợp hàm nhị phân $$f : \{-1, 1\}^n \to \{-1, 1\}$$ thì $$f^2(\mathbf{x}) = 1$$ với mọi $$\mathbf{x}$$, vì thế đẳng thức Parseval nói rằng

$$\sum_{S \subseteq [n]} \hat{f}_S^2 = 1.$$

Một hàm nhị phân như một "luật" bầu cử. Có $$n$$ phiếu bầu $$x_i$$ cho hai ứng cử viên $$1$$ và $$-1$$. Hàm $$f$$ trả về người thắng cử. Sau đây là một số hàm (luật) bầu cử hay thấy trên thực tế:

- $$\mathrm{Maj}_n$$ là hàm bầu đa số, chỉ định nghĩa với $$n$$ lẻ, trả về $$1$$ nếu đa số các "phiếu" là $$1$$, và trả về $$-1$$ nếu đa số các phiếu là $$-1$$.
- $$\mathrm{Dict}_i$$ là hàm độc tài (đã định nghĩa), trả về phiếu bầu của $$x_i$$, nghĩa là $$\mathrm{Dict}_i(\mathbf{x}) = x_i$$.
- $$\mathrm{Const}_1$$ và $$\mathrm{Const}_{-1}$$ là các hàm hằng số (hay hàm "đảng cử, dân bầu"), luôn trả về giá trị đảng cử $$1$$ hoặc $$-1$$.

Ta cũng có thể định nghĩa một số hàm khác như hàm chẵn lẻ, hàm "electoral college" (như trong luật bầu cử của Mỹ), vân vân. Xem bài của Ryan O'Donnell để thêm một số ví dụ.

Với một luật bầu cử nhất định, chúng ta muốn biết nhiều thuộc tính của nó.

- *Nó có thiên vị không?* Thiên vị ở đây được hiểu như sau, nếu ta lấy một bộ $$n$$ phiếu bầu ngẫu nhiên thì xác suất mà kết quả là $$1$$ hoặc $$-1$$ khác nhau cỡ nào. Một luật bầu là "công bằng" nếu hai xác suất này bằng nhau. Do đó, ta định nghĩa sự thiên vị của hàm $$f$$ bằng

  $$\underset{\mathbf{x}}{\mathsf{P}}[f(\mathbf{x}) = 1] - \underset{\mathbf{x}}{\mathsf{P}}[f(\mathbf{x}) = -1] = \underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x})].$$

  Đến đây thì ta thấy phân tích Fourier có lợi thế nào. Do hàm $$\chi_\emptyset = 1$$, độ thiên vị của $$f$$ là

  $$\underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x})] = \underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x})\chi_\emptyset(\mathbf{x})] = \hat{f}_\emptyset.$$

  Độ thiên vị của $$f$$ chính bằng với hệ số Fourier thứ nhất! Dễ thấy rằng các hàm đảng cử/dân bầu có thiên vị là $$\pm 1$$. Các hàm độc tài và hàm đa số có độ thiên vị bằng 0.

- *Ảnh hưởng của một phiếu nào đó ra sao?* Nếu Tám Tàng đổi phiếu từ $$-1$$ sang $$1$$ thì kết quả bị đổi thế nào? Với bộ phiếu $$\mathbf{x}$$, gọi $$\mathbf{x}^{\oplus i}$$ là bộ phiếu mà ta đổi phiếu $$x_i$$ lại. Thì tầm ảnh hưởng (Influence) của phiếu thứ $$i$$ trên kết quả được định nghĩa là

  $$\mathsf{Inf}_i(f) := \underset{\mathbf{x}}{\mathsf{P}}[f(\mathbf{x}) \neq f(\mathbf{x}^{\oplus i})].$$

  Trong lý thuyết chọn lựa xã hội thì tầm ảnh hưởng này còn được gọi là *chỉ số sức mạnh Banzhaf* hoặc chỉ số Banzhaf-Penrose index. Chỉ số này đã có một ít ảnh hưởng trong một vài phiên tòa về bầu cử.

  **Bài tập 1.** *Chứng minh rằng $$\mathsf{Inf}_i(f) = \sum_{i \in S} \hat{f}_S^2$$.*

  Dễ thấy rằng tầm ảnh hưởng của các hàm đảng cử là $$0$$, tầm ảnh hưởng của hàm độc tài là $$0$$ cho tất cả trừ anh độc tài có ảnh hưởng bằng $$1$$. Tầm ảnh hưởng của hàm đa số thì mất công hơn một chút. Dùng xấp xỉ Stirling ta cũng tính được nó bằng khoảng $$\sqrt{\frac{2}{\pi n}}$$.

- *Ảnh hưởng của nhiễu ra sao?* Khi ghi lại cả triệu phiếu bầu thì xác suất mà một phiếu bị ghi sai không bỏ qua được. Gọi xác suất này là $$\epsilon$$ chẳng hạn. Giả sử ta lấy một bộ phiếu bầu $$\mathbf{x}$$ hoàn toàn ngẫu nhiên. Gọi $$\mathbf{y}$$ là bộ phiếu đạt được bằng cách lật mỗi phiếu $$x_i$$ với xác suất $$\epsilon$$. Dễ thấy, với mọi $$i$$,

  $$\underset{\mathbf{x}}{\mathbb{E}}[x_i y_i] = 1 - 2\epsilon.$$

  Do đó cặp $$(\mathbf{x}, \mathbf{y})$$ được gọi là $$(1 - 2\epsilon)$$-correlated. Độ ổn định nhiễu của $$f$$ tại $$(1 - 2\epsilon)$$ được định nghĩa là

  $$\mathrm{Stab}_{1-2\epsilon}(f) = \underset{\substack{\mathbf{x}, \mathbf{y} \\ (1-2\epsilon)\text{-cor}}}{\mathbb{E}}[f(\mathbf{x})f(\mathbf{y})] = \underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x}) = f(\mathbf{y})] - \underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x}) \neq f(\mathbf{y})].$$

  Ngược lại:

  $$\underset{\mathbf{x}}{\mathbb{E}}[f(\mathbf{x}) = f(\mathbf{y})] = \frac{1}{2} + \frac{1}{2}\mathrm{Stab}_{1-2\epsilon}(f).$$

  **Bài tập 2.** *Chứng minh rằng:*

  $$\mathrm{Stab}_{1-2\epsilon}(f) = \sum_{S \subseteq [n]} (1 - 2\epsilon)^{\lvert S \rvert} \hat{f}_S^2.$$

  Độ ổn định nhiễu của các hàm đảng cử là $$1$$, của hàm độc tài thứ $$i$$ là $$1 - 2\epsilon$$. Độ ổn định nhiễu của hàm đa số là thú vị nhất. Có thể chứng minh được điều sau đây:

  $$\lim_{n \to \infty} \mathrm{Stab}_{1-2\epsilon}(\mathrm{Maj}_n) = 1 - \frac{2}{\pi} \arccos(1 - 2\epsilon).$$

  Nếu ta dùng xấp xỉ $$\arccos(1 - 2\epsilon) \approx 2\sqrt{\epsilon}$$ (khá tốt khi $$\epsilon$$ nhỏ) thì ta thấy rằng cái nhiễu $$\epsilon$$ dẫn đến xác suất khoảng $$\frac{2}{\pi}\sqrt{\epsilon}$$ là kết quả bầu cử bị thay đổi.

### 4.2. Chứng minh định lý Arrow

Giả sử tồn tại hàm $$f$$ sao cho, với bất kỳ bộ phiếu hợp lệ nào $$(\mathbf{x}, \mathbf{y}, \mathbf{z})$$ nào, cái chọn lựa xã hội $$(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))$$ cũng duy lý. Ta sẽ chứng minh rằng $$f$$ phải là hàm độc tài.

Với mỗi cá nhân $$i$$, chọn bộ ba $$(x_i, y_i, z_i)$$ ngẫu nhiên từ một trong 6 bộ ba hợp lệ $$(1, 1, -1)$$, $$(1, -1, 1)$$, $$(1, -1, -1)$$, $$(-1, 1, 1)$$, $$(-1, -1, 1)$$, và $$(-1, 1, -1)$$. Ta sẽ có một bộ ba vectors $$(\mathbf{x}, \mathbf{y}, \mathbf{z})$$ hợp lệ. Xác suất mà $$(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))$$ là duy lý phải bằng 1.

Khai triển Fourier của hàm $$\mathrm{NAE}$$ là

$$\mathrm{NAE}(a, b, c) = \frac{3}{4} - \frac{1}{4}ab - \frac{1}{4}bc - \frac{1}{4}ca.$$

Như vậy, xác suất mà $$(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))$$ là duy lý sẽ bằng

$$\underset{\mathbf{x},\mathbf{y},\mathbf{z}}{\mathbb{E}}[\mathrm{NAE}(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))] = \frac{3}{4} - \frac{1}{4}\mathbb{E}[f(\mathbf{x})f(\mathbf{y})] - \frac{1}{4}\mathbb{E}[f(\mathbf{y})f(\mathbf{z})] - \frac{1}{4}\mathbb{E}[f(\mathbf{z})f(\mathbf{x})].$$

Do $$\mathbf{x}, \mathbf{y}, \mathbf{z}$$ có vai trò như nhau, ta kết luận

$$\underset{\mathbf{x},\mathbf{y},\mathbf{z}}{\mathbb{E}}[\mathrm{NAE}(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))] = \frac{3}{4} - \frac{3}{4}\mathbb{E}[f(\mathbf{x})f(\mathbf{y})].$$

Nhớ rằng trị kỳ vọng được tính từ cách lấy các bộ ba duy lý $$\mathbf{x}, \mathbf{y}, \mathbf{z}$$ như mô tả ở trên. Từ đó dễ thấy rằng $$\mathbf{x}, \mathbf{y}$$ là một cặp $$(-1/3)$$-correlated. Do đó

$$\mathbb{E}[f(\mathbf{x})f(\mathbf{y})] = \mathrm{Stab}_{-1/3}(f) = \sum_{S \subseteq [n]} (-1/3)^{\lvert S \rvert} \hat{f}_S^2.$$

Để cho gọn, ta định nghĩa $$W_k(f) = \sum_{\lvert S \rvert = k} \hat{f}_S^2$$. Nhớ rằng $$\sum_S \hat{f}_S^2 = 1$$, do đó $$\sum_k W_k(f) = 1$$. Do đó, xác suất mà $$(f(\mathbf{x}), f(\mathbf{y}), f(\mathbf{z}))$$ là duy lý bằng

$$\frac{3}{4} - \frac{3}{4}\sum_{k=0}^n (-1/3)^k W_k(f) = \frac{3}{4} - \frac{3}{4}W_0(f) + \frac{1}{4}W_1(f) - \frac{1}{36}W_2(f) + \cdots$$

Xác suất này chỉ có thể bằng 1 nếu $$W_1(f) = 1$$ và $$W_k(f) = 0$$ với mọi $$k \neq 1$$. Nhưng $$W_1(f) = 1$$ nếu và chỉ nếu $$f = \mathrm{Dict}_i$$ hoặc $$f = -\mathrm{Dict}_i$$ với $$i$$ nào đó. Nhưng $$f$$ phải thỏa tính nhất trí, do đó $$f = \mathrm{Dict}_i$$. Và đó là tính duy lý của sự độc tài.

Chứng minh định lý Arrow bằng phương pháp này không chỉ để cho vui. Chứng minh cũ của Arrow không cho chúng ta biết xác suất sự phi lý của chọn lựa xã hội là bao nhiêu. Phân tích Fourier cho chúng ta biết, nếu ta dùng hàm đa số, khi $$n$$ tiến đến vô cùng thì xác suất có chọn lựa xã hội duy lý là

$$\frac{3}{4} - \frac{3}{4}\left(1 - \frac{2}{\pi}\arccos(-1/3)\right) \approx .912.$$

Con số này gọi là *số Guilbaud*. Chúng ta không những biết nghịch lý Condorcet có thể xảy ra mà còn biết cả xác suất của nó (giả sử ai cũng chọn phiếu bầu hợp lệ ngẫu nhiên, không suy nghĩ).

## Tài liệu tham khảo

1. ARROW, K. J. A Difficulty in the Concept of Social Welfare. *Journal of Political Economy* 58 (1950), 328.
2. KALAI, G. A Fourier-theoretic perspective on the Condorcet paradox and Arrow's theorem. *Adv. in Appl. Math.* 29, 3 (2002), 412–426.
3. SAGAN, B. E. *The symmetric group*, second ed., vol. 203 of Graduate Texts in Mathematics. Springer-Verlag, New York, 2001. Representations, combinatorial algorithms, and symmetric functions.
4. TAO, T., AND VU, V. H. *Additive combinatorics*, vol. 105 of Cambridge Studies in Advanced Mathematics. Cambridge University Press, Cambridge, 2010. Paperback edition [of MR2289012].

[^1]: Arrow's impossibility theorem
[^2]: Independence of irrelevant alternatives
[^3]: NAE là viết tắt của "not all equal".
[^4]: Dictator
[^5]: Boolean functions
[^6]: Matrix representation
[^7]: Homomorphism
[^8]: General linear group
[^9]: Direct sum
[^10]: Hermitian form
[^11]: $$W^\perp := \{\mathbf{v} \mid \langle \mathbf{v}, \mathbf{w} \rangle = 0, \forall \mathbf{w} \in W\}$$
[^12]: Isomorphic
[^13]: Character
[^14]: Trace
[^15]: Conjugacy class
[^16]: Truth assignment
[^17]: Monomial
