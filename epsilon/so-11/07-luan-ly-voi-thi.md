---
layout: epsilon_article
issue_slug: "so-11"
slug: "07-luan-ly-voi-thi"
section: "Logic & Tin học"
title: "Luận lý với thì"
author: "Trần Thanh Hải"
pages: "51–54"
year: 2016
lang: vi
permalink: /epsilon/so-11/luan-ly-voi-thi/
---

*Trần Thanh Hải (Vienna)*

**Tóm tắt.** Luận lý với thì (*temporal logics* hoặc đôi khi còn được gọi là *tense logics*) được phát triển bởi các nhà triết học để nghiên cứu yếu tố thời gian trong những lập luận. Hiện tại, nhiều loại luận lý với thì đã được phát triển và chúng thường được phân biệt dựa trên việc mô tả cấu trúc của yếu tố thời gian: nhánh hoặc tuyến tính. Trong phần này, chúng tôi sẽ giới thiệu LTL — một loại luận lý với thì thuộc nhóm tuyến tính. LTL thường được dùng để mô tả và kiểm chứng chương trình máy tính. Giá trị của các công thức trong LTL được xác định dựa trên cấu trúc Kripke.

## 1. Cấu trúc Kripke

Ở đây, chúng tôi giả sử rằng người đọc đã quen thuộc với luận lý bậc nhất (gồm các phép toán $$\wedge$$, $$\vee$$,..., hai vị từ với mọi $$\forall$$ và tồn tại $$\exists$$). Gọi $$AP$$ là tập hợp các mệnh đề cơ bản trong luận lý bậc nhất. Cấu trúc Kripke cũng được xem là một đồ thị chuyển trạng thái có gán nhãn và được mô tả như một bộ $$K = (S, S_0, R, L)$$ [2], với

- $$S$$ là một tập hợp các nốt hay trạng thái,
- $$S_0 \subseteq S$$ là một tập hợp các trạng thái bắt đầu,
- $$R$$ là một quan hệ toàn phần bên trái trên $$S \times S$$ (nói cách khác, với mọi trạng thái $$s \in S$$, tồn tại một trạng thái $$s' \in S$$ sao cho $$R(s, s')$$),
- $$L$$ là một hàm gán nhãn $$L \colon S \to 2^{AP}$$ gắn mỗi trạng thái $$s \in S$$ một tập $$L(s)$$ các mệnh đề cơ bản trong $$AP$$ và các mệnh đề này được xem là luôn luôn đúng trong $$s$$.[^1]

Vì $$R$$ là một quan hệ toàn phần bên trái, chúng ta luôn luôn có thể xây dựng một đường đi vô hạn $$\pi$$ dựa trên một cấu trúc Kripke được cho sẵn. Một đường đi trong $$K$$ là một chuỗi có thứ tự các trạng thái $$\pi = s_0, s_1, \dots$$ sao cho với mọi $$i \ge 0$$, $$R(s_i, s_{i+1})$$ luôn tồn tại. Chúng ta dùng ký hiệu $$\pi(i)$$ để mô tả trạng thái thứ $$i$$ trên đường đi $$\pi$$ và $$\pi^i$$ để chỉ một đường đi mới bắt đầu từ trạng thái thứ $$i$$, nói cách khác $$\pi^i = (s_i, s_{i+1}, \dots)$$.

## 2. Biểu diễn chương trình với luận lý

Gọi $$V = \{v_1, \dots, v_n\}$$ là tập hợp các biến của hệ thống. Chúng ta giả sử rằng mọi biến trong $$V$$ có thể được gán một giá trị từ tập hữu hạn $$D$$.[^2] Một phép lượng giá trên $$V$$ là một hàm gán các giá trị trong $$D$$ cho những biến trong $$V$$.

Một trạng thái của hệ thống có thể được mô tả bằng các giá trị được gán cho những biến trong $$V$$, nói cách khác, một trạng thái có thể hiểu là một hàm $$s \colon V \to D$$. Giả sử hệ thống của chúng ta có hai chiếc đồng hồ $$hr_1$$ và $$hr_2$$, hay $$V = \{hr_1, hr_2\}$$, và một phép lượng giá như sau $$\langle hr_1 = 5, hr_2 = 10 \rangle$$, chúng ta có thể biểu diễn trạng thái tương ứng bằng công thức $$(hr_1 = 5) \wedge (hr_2 = 10)$$. Ngoài ra, nếu chúng ta hình dung một công thức luận lý bậc nhất $$f$$ như tập hợp các phép lượng giá cho $$f$$ có giá trị đúng, chúng ta có thể biểu diễn một tập các trạng thái bằng một công thức của luận lý bậc nhất.

**Algorithm 1: Hai đồng hồ**

```text
1: procedure HOẠT ĐỘNG
2:     hr1 ∈ Int
3:     hr2 ∈ Int
4: khởi tạo:
5:     hr1 ← 1
6:     hr2 ← 6
7: lặp:
8:     while true do
9:         hr1 = (hr1 + 1) mod 12
10:        hr2 = (hr2 + 1) mod 12
```

Trong ví dụ “Hai đồng hồ”, chúng ta thấy rằng ban đầu hai đồng hồ $$hr_1, hr_2$$ lần lượt có giá trị $$1$$ và $$6$$. Sau đó, chúng lần lượt có các giá trị $$\langle 2, 7 \rangle, \langle 3, 8 \rangle, \dots$$ Với cách biểu diễn mô tả ở trên, trạng thái khởi tạo của hệ thống sẽ được biểu diễn bằng công thức $$(hr_1 = 1) \wedge (hr_2 = 6)$$. Và để biểu diễn các bước chuyển trạng thái, ví dụ như từ $$\langle 1, 6 \rangle$$ sang $$\langle 2, 7 \rangle$$, chúng ta cần thêm một số khái niệm khác. Chúng ta tạo ra một tập mới các biến, ký hiệu là $$V'$$. Chúng ta có thể hiểu $$V$$ là tập các biến của trạng thái hiện tại và $$V'$$ là tập hợp các biến của trạng thái kế tiếp. Mỗi biến $$v$$ trong $$V$$ sẽ có một biến tương ứng $$v'$$ ở trong $$V'$$. Một phép lượng giá (có thứ tự) trên $$V$$ và $$V'$$ được xem như một cặp (có thứ tự) hai trạng thái hay còn gọi là một bước chuyển trạng thái. Trong ví dụ “Hai đồng hồ”, chúng ta biểu diễn bước chuyển trạng thái đầu tiên bằng công thức $$(hr_1 = 1) \wedge (hr_2 = 6) \wedge (hr_1' = 2) \wedge (hr_2' = 7)$$. Tập hợp các cặp trạng thái được gọi là một quan hệ trạng thái. Nếu $$R$$ là một quan hệ trạng thái, chúng ta dùng ký hiệu $$\mathcal{R}(V, V')$$ để chỉ công thức luận lý bậc nhất tương ứng. Trong ví dụ trên, ta có $$\mathcal{R}(V, V') = (hr_1' = (hr_1 + 1) \bmod 12) \wedge (hr_2' = (hr_2 + 1) \bmod 12)$$.

Để mô tả tính chất của hệ thống, chúng ta cần định nghĩa tập hợp các mệnh đề cơ bản $$AP$$. Ở đây, một mệnh đề cơ bản sẽ có dạng $$v = d$$ với $$v$$ là một biến trong $$V$$ và $$d$$ là một giá trị trong $$D$$.

## 3. Định nghĩa LTL

Chúng ta thấy rằng cách biểu diễn chương trình máy tính như trên chỉ dùng luận lý bậc nhất. Tuy nhiên sẽ rất bất tiện nếu chúng ta dùng luận lý bậc nhất để mô tả một số tính chất gắn với yếu tố thời gian của hệ thống [2, 4]. Ví dụ $$hr_1$$ không bao giờ nhận giá trị $$13$$ hoặc đèn giao thông không thể từ màu xanh chuyển sang màu đỏ ngay lập tức. Để việc mô tả một số tính chất của hệ thống thuận tiện, LTL đã được phát triển. Sau đây, chúng ta sẽ tìm hiểu định nghĩa của LTL [4].

### 3.1. Ngữ pháp

Các biểu thức trong LTL được xây dựng dựa trên các luật sau:

$$\varphi ::= \top \mid p \mid \varphi \vee \varphi \mid \neg \varphi \mid \mathbf{X}\varphi \mid \varphi \mathbf{U} \varphi$$

với

- $$p$$ là một mệnh đề cơ bản trong $$AP$$ và
- $$\mathbf{X}$$ và $$\mathbf{U}$$ là những *liên kết với thì* và lần lượt được gọi *tiếp theo* và *tới khi*.

Các liên kết khác được định nghĩa tương tự như trong luận lý cổ điển. Ngoài ra, chúng ta có thể định nghĩa thêm hai liên kết *sau một lúc* $$\mathbf{F}$$ và *luôn luôn* $$\mathbf{G}$$ như sau:

$$
\begin{aligned}
\mathbf{F}\varphi &= \top \mathbf{U} \varphi \\
\mathbf{G}\varphi &= \neg \mathbf{F} \neg \varphi
\end{aligned}
$$

### 3.2. Ngữ nghĩa

Theo ngữ nghĩa tự nhiên, các liên kết $$\mathbf{X}, \mathbf{U}, \mathbf{F}$$ và $$\mathbf{G}$$ có thể hiểu như sau:

- $$\mathbf{X}\varphi$$: $$\varphi$$ sẽ đúng tại trạng thái kế tiếp,
- $$\varphi_1 \mathbf{U} \varphi_2$$: nếu $$\varphi_2$$ đúng tại một thời điểm nào đó thì $$\varphi_1$$ sẽ đúng từ trạng thái hiện tại cho tới trạng thái ở thời điểm đó,
- $$\mathbf{F}\varphi$$: $$\varphi$$ sẽ đúng trong một thời điểm nào đó ở tương lai, và
- $$\mathbf{G}\varphi$$: $$\varphi$$ luôn luôn đúng.

Chính xác hơn, giá trị của mệnh đề $$\varphi$$ trong LTL sẽ được xác định dựa trên một cấu trúc Kripke và một đường đi $$K, \pi$$ ($$\pi$$ là một đường đi trên $$K$$) như sau:

- $$K, \pi \models \top$$ luôn luôn đúng,
- $$K, \pi \models \bot$$ luôn luôn sai,
- $$K, \pi \models p$$ khi và chỉ khi $$p \in L(\pi_0)$$, nói cách khác, một mệnh đề cơ bản $$p$$ chỉ đúng trên $$K, \pi$$ khi và chỉ khi hàm gán nhãn $$L$$ gắn $$p$$ với phần tử đầu tiên $$\pi(0)$$ của đường đi $$\pi$$,
- $$K, \pi \models \neg\varphi$$ khi và chỉ khi $$M, \pi \not\models \varphi$$,
- $$K, \pi \models \varphi \vee \psi$$ khi và chỉ khi $$K, \pi \models \varphi \vee K, \pi \models \psi$$,
- $$K, \pi \models \mathbf{X}\varphi$$ khi và chỉ khi $$K, \pi(1) \models \mathbf{X}\varphi$$,
- $$K, \pi \models \varphi \mathbf{U} \psi$$ khi và chỉ khi $$\exists i.\ (K, \pi(i) \models \psi) \wedge (\forall j < i.\ (K, \pi(j) \models \varphi))$$,
- $$K, \pi \models \mathbf{F}\varphi$$ khi và chỉ khi $$\exists i.\ K, \pi(i) \models \varphi$$,
- $$K, \pi \models \mathbf{G}\varphi$$ khi và chỉ khi $$\forall i.\ K, \pi(i) \models \varphi$$.

## 4. Ứng dụng của LTL

### 4.1. Mô tả tính chất của chương trình máy tính

Dễ thấy rằng LTL không thể mô tả mọi tính chất của hệ thống. Tuy nhiên, rất may mắn rằng LTL đủ hữu dụng để mô tả hai lớp tính chất quan trọng của chương trình máy tính [2, 4]:

- *Tính an toàn*: những điều xấu không bao giờ xảy ra trong suốt quá trình chạy của chương trình,
- *Tính sống sót*: những điều tốt sau một lúc sẽ xảy ra.

Những trạng thái vi phạm một tính chất mong đợi nào đó được gọi là những *trạng thái xấu*.

Ví dụ 4.1, 4.2 và 4.3 mô tả cách dùng LTL để biểu diễn một số tính chất của chương trình. Hai ví dụ đầu tiên là tính an toàn và ví dụ thứ ba là tính sống sót.

**Ví dụ 4.1.** Hai chương trình $$A$$ và $$B$$ không thể cùng ở trong trạng thái quan trọng (critical) cùng lúc.

$$\mathbf{G}\left(\neg inCS_A \vee \neg inCS_B\right)$$

**Ví dụ 4.2.** Đèn giao thông không thể từ màu xanh chuyển sang màu đỏ ngay lập tức.

$$\mathbf{G}\left(green \Rightarrow \neg \mathbf{X} red\right)$$

**Ví dụ 4.3.** Đèn giao thông sẽ chuyển sang màu xanh vô hạn lần.

$$\mathbf{G}\mathbf{F} xanh$$

### 4.2. Kiểm lỗi hệ thống

Dựa trên phương pháp biểu diễn hệ thống bằng các công thức luận lý với thì, các nhà khoa học máy tính đã phát triển phương pháp tự động kiểm lỗi của hệ thống dựa trên mô hình (model checking). Hiện tại, những nền tảng hỗ trợ viết đặc tả và kiểm lỗi tự động như TLA$$^+$$, Spin, nuSMV... đều cho phép người dùng sử dụng LTL [3, 4, 1]. Chúng ta sẽ bàn tới phương pháp và nền tảng này ở phần sau.

## Tài liệu tham khảo

[1] Alessandro Cimatti, Edmund Clarke, Enrico Giunchiglia, Fausto Giunchiglia, Marco Pistore, Marco Roveri, Roberto Sebastiani, and Armando Tacchella. Nusmv 2: An opensource tool for symbolic model checking. In *International Conference on Computer Aided Verification*, pages 359–364. Springer, 2002.

[2] Edmund M Clarke, Orna Grumberg, and Doron Peled. *Model checking*. MIT press, 1999.

[3] Gerard J Holzmann. The model checker spin. *IEEE Transactions on software engineering*, 23(5):279, 1997.

[4] Leslie Lamport. *Specifying systems: the TLA+ language and tools for hardware and software engineers*. Addison-Wesley Longman Publishing Co., Inc., 2002.

---

[^1]: Trong một số trường hợp $$AP$$ có thể là tập hợp các mệnh đề cơ bản của các loại luận lý khác.
[^2]: Yêu cầu tập $$D$$ có hữu hạn phần tử chủ yếu xuất phát từ mục đích kiểm thử lỗi phần mềm tự động. Chúng ta sẽ bàn về một số phương pháp kiểm lỗi này ở dịp khác. Với cách biểu diễn phần mềm ở đây, $$D$$ có thể vô hạn.
