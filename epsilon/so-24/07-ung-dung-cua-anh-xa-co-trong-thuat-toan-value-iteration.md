---
layout: epsilon_article
issue_slug: "so-24"
slug: "07-ung-dung-cua-anh-xa-co-trong-thuat-toan-value-iteration"
section: "Chuyên đề Toán học"
title: "Một ứng dụng của ánh xạ co trong chứng minh tính hội tụ của thuật toán Value-Iteration"
author: "Trần Quốc Đệ, Nguyễn Chí Long"
pages: "90–96"
year: 2023
lang: vi
permalink: /epsilon/so-24/ung-dung-cua-anh-xa-co-trong-thuat-toan-value-iteration/
---

*Trần Quốc Đệ, Nguyễn Chí Long*  
*SV Đại học Bách khoa Hà Nội*

**Giới thiệu.** Học tăng cường (Reinforcement Learning) là một lĩnh vực nghiên cứu cách thức một tác nhân (Agent) trong một môi trường (Environment) đang ở một trạng thái (State) thực hiện một hành động (Action) để tối ưu hóa tổng các phần thưởng (Reward).

Sự phát triển của học tăng cường đã mang lại những bước tiến đáng kể trong lĩnh vực trí tuệ nhân tạo (AI). Một ví dụ điển hình là AlphaGo, phần mềm máy tính đầu tiên có thể đánh bại được một người chơi cờ vây chuyên nghiệp. Ngoài ra học tăng cường còn được sử dụng rộng rãi trong các ứng dụng thực tế.

Bài viết này nhằm giới thiệu ứng dụng của toán học trong thuật toán Value-Iteration (một trong những thuật toán cơ bản nhất trong học tăng cường).

---

### 1. Các khái niệm cơ bản

Ta xét bài toán tổng quát: tại thời điểm $$t$$, tác nhân có trạng thái là $$s_t \in S$$ ($$S$$ là tập các trạng thái có thể có trong môi trường) thực hiện hành động $$a_t \in A$$ ($$A$$ là tập các hành động mà tác nhân có thể thực hiện tại trạng thái $$s_t$$) với xác suất $$P_{s_t, a_t}(s_{t+1})$$. Sau đó, dưới sự tác động của môi trường, tác nhân có trạng thái mới $$s_{t+1}$$ và nhận phần thưởng $$r_{t+1}$$, được xác định bởi $$s_t$$ và $$a_t$$ từ môi trường. Xác suất $$P_{s_t, a_t}(s_{t+1})$$ và phần thưởng $$r_{t+1}$$ được xác định dựa trên phân phối xác suất $$P$$ và tập phần thưởng $$R$$.

#### 1.1. Quá trình quyết định Markov

Quá trình quyết định Markov (Markov Decision Process – MDP) được xác định dựa trên bộ $$(S, A, P, R, \gamma)$$, trong đó:

- $$S$$: tập các trạng thái.
- $$A$$: tập các hành động.
- $$P$$: tập các phân phối xác suất $$P_{s,a}$$. Mỗi phân phối này là phân phối xác suất của trạng thái tiếp theo sau khi tác nhân có trạng thái $$s$$ thực hiện hành động $$a$$.
- $$R$$: hàm xác định giá trị phần thưởng của hành động $$a$$ khi tác nhân thực hiện nó tại trạng thái $$s$$.
- $$\gamma$$: hệ số chiết khấu, đại diện cho sự khác biệt quan trọng giữa các phần thưởng tương lai và các phần thưởng hiện tại.

Để phục vụ cho việc thể hiện các thuật toán ở phía sau, chúng ta giả sử $$S, A$$ là các tập hữu hạn.

Một ví dụ phổ biến cho mô hình này là mô hình tên cướp đa vũ trang (Multi-armed Bandit). Giả sử bạn là một tên cướp trong sòng bạc, và bạn chiếm được một khu có $$K$$ máy đánh bạc. Do bạn đã chiếm cả khu này nên bạn có thể chơi ở bất kỳ máy nào, tuy nhiên, để đảm bảo lợi nhuận cho sòng bạc, bạn không thể biết được giá trị kì vọng cụ thể của từng máy và các máy có thể có giá trị kì vọng khác nhau. Chúng ta sẽ xác định các đặc trưng của một quá trình quyết định Markov như sau:

- $$S$$: Chỉ có 1 trạng thái (hay có thể nói chỉ có 1 người chơi), đó là tên cướp.
- $$A$$: Tập hợp các hành động của tên cướp. Ở đây, tên cướp có thể chơi bất kỳ máy nào trong $$K$$ máy này (do anh ta đã chiếm cả khu này), do đó hành động $$i$$ được hiểu là tên cướp chơi 1 lượt ở máy $$i$$, và từ đó suy ra $$\lvert A\rvert = K$$.
- $$P$$: Xác suất để lựa chọn hành động tiếp theo dựa trên hành động của lượt này. Cách duy nhất để tính giá trị này là đọc suy nghĩ của tên cướp, nội dung này vượt quá khuôn khổ của bài viết nên chúng ta sẽ bỏ qua câu chuyện này.
- $$R$$: Phần thưởng của tên cướp nhận được từ máy đánh bạc. Vì tên cướp có thể chơi bất kỳ máy nào trong $$K$$ máy này, nên phần thưởng $$i$$ ở đây được hiểu là phần thưởng tên cướp nhận được sau 1 lượt chơi ở máy $$i$$, và từ đó suy ra $$\lvert R\rvert = K$$.
- $$\gamma$$: hệ số chiết khấu, là một hệ số có thể thay đổi để quá trình thực hiện các thuật toán phía sau trở nên hiệu quả hơn.
- *Chiến lược*: Là một ánh xạ $$\pi : S \to A$$ từ tập các trạng thái sang tập các hành động, cho biết tại trạng thái này thì tác nhân sẽ lựa chọn hành động nào. Chiến lược có thể là một hành động hoặc phân phối xác suất của các hành động. Để phục vụ cho việc thể hiện các thuật toán ở phía sau, chúng ta giả sử chiến lược tại mỗi trạng thái là 1 hành động.
- *Hàm giá trị*: Hàm giá trị $$V^\pi(s)$$ tại trạng thái $$s$$ là giá trị trả về kì vọng nếu xuất phát từ trạng thái $$s$$. Trong việc tính toán hàm giá trị, $$\gamma$$ sẽ được sử dụng để thể hiện rằng các phần thưởng trong tương lai sẽ bớt quan trọng hơn, đảm bảo rằng giá trị trả về tại mỗi trạng thái là một giá trị hữu hạn. Để phục vụ cho việc thể hiện các thuật toán ở phía sau, chúng ta giả sử $$V \in \mathbb{R}^{\lvert S \rvert}$$.

#### 1.2. Thuật toán Value-Iteration

Phương trình Bellman:

$$V^\mu(s) = \max_{a \in A} \left( R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) V^\mu(s') \right)$$

trong đó $$V^\mu$$ là hàm giá trị tối ưu ứng với chiến lược tối ưu $$\mu$$.

Khi một quá trình quyết định Markov được thực hiện, chúng ta còn phải quan tâm tới yếu tố thời gian. Ở đây, chúng ta giả sử thời gian được chia thành các khoảng thời gian $$k$$.

**Thuật toán 1: Thuật toán Value-Iteration**

1. $$V_0(s) \leftarrow 0 \quad \forall s \in S$$
2. **for** $$k = 0$$ cho đến khi hội tụ **do**
3. &nbsp;&nbsp;&nbsp;&nbsp;**for** mỗi trạng thái $$s$$ **do**
4. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$$V_{k+1}(s) = \max_{a} \left( R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) V_k(s') \right)$$
5. &nbsp;&nbsp;&nbsp;&nbsp;**end for**
6. &nbsp;&nbsp;&nbsp;&nbsp;$$\pi_{k+1}(s) = \arg\max_{a} \left( R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) V_k(s') \right)$$ *(cập nhật chiến lược)*
7. **end for**

---

### 2. Toán tử Bellman

Toán tử Bellman của hàm giá trị $$V$$, kí hiệu $$BV$$, là một toán tử chiếu từ một hàm giá trị này sang một hàm giá trị khác, và ánh xạ này thể hiện về giá trị kì vọng của việc thực hiện một hành động tại một trạng thái cụ thể trong quá trình quyết định Markov. Sau đây, chúng ta sẽ nói về 2 loại toán tử Bellman như sau:

- **Toán tử backup Bellman:** với hàm giá trị $$V$$, toán tử backup Bellman $$B^\pi$$ cho một chiến lược $$\pi$$ tại trạng thái $$s$$ được định nghĩa như sau:

$$B^\pi V(s) = R^\pi(s) + \gamma \sum_{s' \in S} P^\pi(s' \mid s) V(s'), \quad \forall s \in S.$$

- **Toán tử backup Bellman dành cho chiến lược tối ưu:** với hàm giá trị $$V$$, toán tử backup tối ưu Bellman $$B^*$$ tại trạng thái $$s$$ được định nghĩa như sau:

$$B^* V(s) = \max_{a \in A} \left( R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) V(s') \right), \quad \forall s \in S.$$

Nếu để ý phía trên, chúng ta có thể thấy rằng công thức của toán tử backup tối ưu Bellman giống với công thức tính hàm giá trị của thuật toán Value-Iteration. Do đó, chúng ta có thể thay toán tử này vào công thức trên và ta có:

$$V_{k+1} = B^* V_k.$$

- **Ánh xạ không giãn (ánh xạ co yếu):** Một toán tử $$B$$ được gọi là ánh xạ co (yếu) nếu $$B : \mathbb{R}^d \to \mathbb{R}^d$$ thỏa mãn

$$\lVert BU - BV\rVert \le \lVert U - V\rVert \quad \forall U, V : S \to \mathbb{R}.$$

Ở đây, $$\lVert U - V\rVert$$ được gọi là chuẩn (norm) của $$U - V$$.

- **Ánh xạ co ngặt:** Một toán tử $$B$$ được gọi là ánh xạ co ngặt nếu $$B : \mathbb{R}^d \to \mathbb{R}^d$$ và tồn tại số thực $$0 \le \gamma < 1$$ sao cho

$$\lVert BU - BV\rVert \le \gamma \lVert U - V\rVert \quad \forall U, V : S \to \mathbb{R}.$$

Ta nói $$\gamma$$ là hệ số co của ánh xạ co $$B$$.

- Xét ánh xạ $$T : V \to V$$. Ta nói $$v \in V$$ là một *điểm bất động* của $$T$$ nếu $$Tv = v$$.

Một số tính chất của ánh xạ co:

**Định lý 1.** *Giả sử $$T$$ là một ánh xạ co ngặt trong không gian $$V$$ có hệ số co $$\gamma$$. Khi đó với mọi $$v \in V$$, $$\{v, Tv, T^2 v, \dots\}$$ là dãy Cauchy.*

*Chứng minh.* Đặt $$\alpha = \lVert Tv - v\rVert$$. Do định nghĩa của ánh xạ co ta có:

$$\lVert T^{n+1}v - T^n v\rVert \le \gamma \lVert T^n v - T^{n-1}v\rVert \le \dots \le \gamma^n \lVert Tv - v\rVert = \gamma^n \alpha.$$

Sử dụng bất đẳng thức tam giác ta có:

$$\lVert T^m v - T^n v\rVert = \left\lVert \sum_{k=n}^{m-1} (T^{k+1}v - T^k v)\right\rVert \le \sum_{k=n}^{m-1} \gamma^k \alpha = \alpha \left(\frac{\gamma^n - \gamma^m}{1 - \gamma}\right) < \frac{\alpha \gamma^n}{1 - \gamma}.$$

Với $$\epsilon > 0$$ tuỳ ý, chọn $$N = \max\left(1, \left\lceil \frac{\log\left(\frac{\epsilon(1 - \gamma)}{\alpha}\right)}{\log \gamma} \right\rceil\right)$$. Khi đó với mọi $$m \ge n > N$$ ta có:

$$\lVert T^m v - T^n v\rVert \le \frac{\alpha \gamma^n}{1 - \gamma} < \frac{\alpha \gamma^N}{1 - \gamma} \le \epsilon.$$

Suy ra điều phải chứng minh.

**Định lý 2.** *Giả sử $$T$$ là một ánh xạ co ngặt trong không gian đầy đủ $$V$$. Khi đó $$T$$ có một và chỉ một điểm bất động trong $$V$$. Hơn nữa, với mọi $$v \in V$$, dãy $$\{v, Tv, T^2 v, \dots\}$$ là dãy Cauchy và hội tụ tới điểm bất động của $$T$$.*

*Chứng minh.* Giả sử $$0 < \gamma < 1$$ là hệ số co của $$T$$. Trước hết, ta chứng minh tính duy nhất bằng phương pháp phản chứng. Giả sử $$v, w \in V$$ là 2 điểm bất động của $$T$$ ($$v \neq w$$). Do đó $$\lVert v - w\rVert > 0$$. Vì $$v, w$$ là điểm bất động nên $$\lVert Tv - Tw\rVert = \lVert v - w\rVert$$, mà theo tính chất của ánh xạ co ngặt thì

$$\lVert Tv - Tw\rVert \le \gamma \lVert v - w\rVert < \lVert v - w\rVert.$$

Từ đó suy ra giả sử là sai. Vậy ta đã chứng minh được tính duy nhất của điểm bất động cho $$T$$.

Bây giờ ta chứng minh tính tồn tại của điểm bất động. Xét phần tử bất kì $$v \in V$$ và xét dãy số $$\{v_k\}_{k \ge 1}$$ như sau:

$$v_k = \begin{cases} v & \text{nếu } k = 1, \\ T v_{k-1} & \text{nếu } k > 1. \end{cases}$$

Theo Định lý 1, dãy $$\{v_k\}_{k \ge 1}$$ là dãy Cauchy và hội tụ đến $$v^* \in V$$. Ta chứng minh $$v^*$$ là điểm bất động. Chọn $$\epsilon > 0$$ tuỳ ý, đặt $$\delta = \frac{\epsilon}{1 + \gamma}$$. Khi $$v_k \to v^*$$, tồn tại $$N \ge 1$$ sao cho $$\lVert v_k - v^*\rVert < \delta$$, $$\forall k \ge N$$. Theo bất đẳng thức tam giác ta có:

$$\begin{aligned}
\lVert T v^* - v^*\rVert &\le \lVert T v^* - v_{N+1}\rVert + \lVert v_{N+1} - v^*\rVert \\
&= \lVert T v^* - T v_N\rVert + \lVert v_{N+1} - v^*\rVert \\
&\le \gamma \lVert v^* - v_N\rVert + \lVert v_{N+1} - v^*\rVert \\
&< \gamma \delta + \delta = \epsilon.
\end{aligned}$$

Từ đó suy ra $$\lVert T v^* - v^*\rVert < \epsilon$$ với mọi $$\epsilon > 0$$, suy ra $$\lVert T v^* - v^*\rVert = 0$$ hay $$T v^* = v^*$$, tức $$v^*$$ là điểm bất động của $$T$$. Chứng minh hoàn tất.

---

### 3. Bài toán

Ở đây, chúng ta đặt ra một bài toán: Chứng minh rằng hàm giá trị tối ưu $$V^\mu$$ (ứng với chiến lược tối ưu $$\mu$$) là điểm bất động của $$B^*$$.

Đầu tiên, ta sẽ chứng minh $$B^*$$ là một ánh xạ co ngặt. Sau đó, chúng ta sẽ chứng minh một số tính chất liên quan tới ánh xạ co để từ đó suy ra được kết quả.

Lưu ý, trong chứng minh bên dưới, chúng ta sẽ sử dụng norm vô cực:

$$\lVert U - V\rVert_\infty = \max_{s \in S} \lvert U(s) - V(s)\rvert.$$

**Chứng minh $$B^*$$ là một ánh xạ co:** Ta cần chứng minh, với 2 hàm giá trị bất kỳ $$U, V$$, ta có bất đẳng thức: $$\lVert B^* U - B^* V\rVert \le \gamma \lVert U - V\rVert$$. Ta thấy:

$$\lvert (B^* U)(s) - (B^* V)(s)\rvert = \left\lvert \max_{a \in A} \left(R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) U(s')\right) - \max_{a' \in A} \left(R(s, a') + \gamma \sum_{s' \in S} P(s' \mid s, a') V(s')\right) \right\rvert. \tag{1}$$

Không mất tính tổng quát, giả sử $$(B^* U)(s) \ge (B^* V)(s)$$ và đặt $$a_m = \arg\max_{a \in A} \left(R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) U(s')\right)$$, ta thấy:

$$\begin{cases}
\max_{a \in A} \left(R(s, a) + \gamma \sum_{s' \in S} P(s' \mid s, a) U(s')\right) = R(s, a_m) + \gamma \sum_{s' \in S} P(s' \mid s, a_m) U(s'), \\
\max_{a' \in A} \left(R(s, a') + \gamma \sum_{s' \in S} P(s' \mid s, a') V(s')\right) \ge R(s, a_m) + \gamma \sum_{s' \in S} P(s' \mid s, a_m) V(s').
\end{cases}$$

Thay vào (1), ta có:

$$\begin{aligned}
\lvert (B^* U)(s) - (B^* V)(s)\rvert &\le R(s, a_m) + \gamma \sum_{s' \in S} P(s' \mid s, a_m) U(s') - R(s, a_m) - \gamma \sum_{s' \in S} P(s' \mid s, a_m) V(s') \\
&= \gamma \sum_{s' \in S} P(s' \mid s, a_m)(U(s') - V(s')) \\
&\le \gamma \sum_{s' \in S} P(s' \mid s, a_m) \lVert U - V\rVert \\
&= \gamma \lVert U - V\rVert \quad \left(\text{do } \sum_{s' \in S} P(s' \mid s, a_m) = 1\right).
\end{aligned}$$

Lấy $$\max_{s \in S}$$ hai vế ta được $$\lVert B^* U - B^* V\rVert \le \gamma \lVert U - V\rVert$$. Do đó, $$B^*$$ là một ánh xạ co ngặt.

Tiếp theo, ta chỉ ra nếu $$\mu$$ là một chiến lược tối ưu thì $$(B^* V^\mu)(s) = V^\mu(s)$$, $$\forall s \in S$$. Từ đó suy ra $$V^\mu$$ là điểm bất động của $$B^*$$.

Sử dụng Định lý 2 của ánh xạ co suy ra thuật toán Value-Iteration hội tụ tại điểm bất động $$V^\mu$$ của $$B^*$$, và chiến thuật $$\pi_i$$ hội tụ tới chiến thuật tối ưu $$\mu$$. Kết quả được chứng minh.

---

### Tài liệu

[1] Emma Brunskill, Rahul Sarkar. *Lecture 2: Making good decisions given a model of the world*. CS234, Stanford, 2019.
