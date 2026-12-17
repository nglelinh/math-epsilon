---
layout: epsilon_article
issue_slug: "so-05"
slug: "04-can-bang-nash"
section: "Toán học & Ứng dụng"
title: "Cân bằng Nash"
author: "Vladimir Gurvich"
pages: "25–32"
year: 2015
lang: vi
permalink: /epsilon/so-05/can-bang-nash/
---

*Vladimir Gurvich*

*Đề đề xuất cho Hội nghị mùa hè, Cuộc thi giữa các thành phố từ ngày 3 đến 11/8/2012.*

## 1. Mở đầu

Điều gì là chung giữa cờ vây, cờ vua, cờ nhảy và cờ ca rô? Tất cả chúng đều là những trò chơi hữu hạn vị trí với thông tin hoàn hảo và không có vị trí của cơ hội. Ý cuối có nghĩa là "tất cả các người chơi đều biết tất cả mọi thứ" và do đó họ biết những điều giống nhau. Điều này không giống như chơi bài hay chơi domino, nơi mà một người chơi không biết quân bài của đối thủ. Trong cờ cá ngựa, có vị trí của cơ hội, khi ta tung con xúc sắc.

Từ "vị trí" có nghĩa có những bước đi từ vị trí này đến vị trí khác.

Từ "hữu hạn" có nghĩa là có hữu hạn các vị trí. Bất kỳ cấu hình nào của những viên sỏi là một vị trí trong cờ vây. Có rất nhiều (nhưng hữu hạn) các vị trí như vậy. Một ván cờ bắt đầu từ một vị trí ban đầu nào đó và kết thúc ở vị trí chung cuộc (mà ta gọi là vị trí kết thúc). Ví dụ, một nước chiếu bí là một vị trí kết thúc trong cờ vua. Điều quan trọng là phải nhận thấy rằng vị trí có thể được lặp đi lặp lại và một ván đấu có thể có vòng lặp. Tất cả các trò chơi nói trên đều là những trò chơi hai người có tổng bằng không (*zero-sum*).

Từ "*zero-sum*" có nghĩa là chiến thắng của một người là thất bại của người còn lại. Và nếu một người được một số điểm số thì người kia mất cùng một điểm số đó. Một cặp chiến lược là tối ưu nếu chúng tạo thành một trạng thái cân bằng, nghĩa là các kết quả tương ứng không thể được cải thiện bởi bất cứ một trong hai đối thủ. Tuy nhiên, mọi thứ trở nên phức tạp hơn nhiều khi có nhiều hơn hai người chơi (hoặc hai người chơi nhưng trò chơi không phải là *zero-sum*). Có thể xảy ra rằng mỗi người chơi chỉ có thể đảm bảo một kết quả rất kém, vì anh ta sẽ rất khó khăn để chiến đấu chống lại liên minh của tất cả các đấu thủ khác.

**Bài tập 1.1.** Có 10 que diêm và 3 người chơi lần lượt xoay vòng bốc các que diêm, mỗi lần có thể bốc 1, 2, 3, 4, hoặc 5 que. Người nào bốc que diêm cuối cùng sẽ phải đi rửa bát. Chứng minh rằng hai người bất kỳ, nếu thỏa thuận với nhau, có thể buộc đấu thủ thứ ba đi rửa bát. Giả sử rửa bát được tính là $$-2$$, trong khi những người còn lại $$+1$$. Tổng trong mỗi ván đều bằng 0.

Ta cũng muốn xác định một trạng thái cân bằng trong trường hợp này, nghĩa là, đề xuất 3 chiến lược sao cho nếu một người chơi thay đổi chiến lược của mình, người đó sẽ không được lợi gì nếu hai đối thủ giữ chiến lược cũ của họ. Khái niệm này đã được giới thiệu bởi John Nash vào năm 1950 và nó được gọi là *cân bằng Nash*.

**Bài tập 1.2.** Đề xuất ba chiến thuật cho trò chơi nói trên. Họ các chiến thuật mà người duy nhất không chơi theo chiến thuật được gọi là cân bằng Nash (định nghĩa này cũng vẫn dùng được cho cả các trò chơi không đối kháng). Vấn đề chính của chúng ta là làm sao hiểu trò chơi nào là Nash - giải được (có nghĩa là, luôn luôn có điểm cân bằng Nash) và trò chơi nào không có. Cân bằng Nash có thể mô tả là những quy luật mà việc tuân thủ nó có thể được thỏa thuận mà không cần cơ chế áp buộc từ bên ngoài.

**Bài tập 1.3.** "Gặp gỡ trong siêu thị:" Hai (hoặc ba) người bị lạc nhau trong một siêu thị mà không có sóng điện thoại di động. Họ có thể gặp nhau ở một trong 3 cửa ra vào, mỗi một người sẽ lựa chọn đi ra cửa nào để đi một cách độc lập và không biết lựa chọn của những người còn lại. Nếu tất cả gặp nhau, mỗi người nhận được $$+1$$, nếu không mỗi người $$-1$$. Cân bằng Nash trong trò chơi này là gì?

*Lưu ý 1.* Trò chơi này được cho trong hình thức bình thường (tất cả người chơi đưa ra lựa chọn cùng một lúc mà không biết lựa chọn của nhau. Sau khi những người chơi lựa chọn xong thì xác định thắng hay thua).

*Lưu ý 2.* Một số siêu thị treo các tấm bảng "Nếu lạc nhau hãy gặp nhau ở quầy tính tiền số 1".

**Bài tập 1.4.** Có hay không cân bằng Nash trong trò chơi ca-rô trên một bàn cờ kích thước $$3 \times 3$$? Hãy mô tả chúng.

Đầu tiên, chúng ta hãy chứng tỏ rằng bất kỳ trường hợp không lặp (trong đó không có vị trí nào được lặp lại) là Nash - giải được. Chúng ta hãy gán cho một trò chơi một đồ thị có hướng, mà đỉnh là các vị trí và các cạnh có hướng (cung) là các nước đi. Các vị trí mà từ đó không di chuyển được nữa gọi là vị trí kết thúc. Ta gán cho mỗi một vị trí kết thúc số điểm mà người chơi nhận được khi đi vào vị trí này. Các vị trí còn lại được chia giữa những người chơi, mỗi vị trí ta đều biết người chơi nào sẽ đi ra từ vị trí đó. Giả sử từ vị trí $$P$$ mọi nước đi đều dẫn đến vị trí kết thúc, và người chơi chọn nước đi thuận lợi nhất cho anh ta về vị trí $$T$$. Điểm của $$T$$ có thể chuyển về $$P$$. Và bây giờ $$P$$ cũng trở nên xác định như là vị trí kết thúc. Cách phân tích từ cuối như vậy sẽ làm cho mọi vị trí đều xác định, trong đó có cả vị trí đầu tiên. Chiến lược tối ưu sẽ là nước đi của người chơi đến vị trí mà điểm số của anh ta lớn nhất.

**Bài tập 1.5.** Chứng minh rằng với bất kỳ trò chơi không lặp những chiến lược tối ưu nói trên tạo thành một trạng thái cân bằng Nash.

Bây giờ chúng ta xây dựng một đồ thị của trò chơi cờ vua. Chúng ta đã hiểu rằng vị trí không chỉ là một cách sắp các quân cờ, mà còn là thứ tự nước đi (đến lượt bên nào đi). Ngoài ra ta cũng cần biết có quyền nhập thành, ăn tốt qua đường hay không, hay vị trí này đã được lặp lại trước đó chưa. Một trong những giải pháp để cung cấp cho vị trí các thông tin cần thiết là ta nhớ nó cùng với lịch sử trước đó. Khi đó các vị trí lặp lại sẽ không có, đồ thị không lặp và trong đó cả hai người chơi đều có chiến thuật tối ưu.

Nhưng cách hiểu như vậy là không thú vị đối với chúng ta. Luật lặp lại ba lần của một vị trí hiểu vị trí một cách khác. Cụ thể, sự sắp xếp của các quân cờ, thứ tự nước đi, có hay không quyền nhập thành, bắt tốt qua đường. Khi đó trong đồ thị có những chu trình có hướng, và phân tích từ cuối không thể thực hiện. Ta làm rõ khái niệm chiến thuật.

Ta gọi quy tắc chọn một nước đi xác định trong mỗi vị trí đến lượt đi của người chơi là *chiến thuật ổn định*. Ví dụ trong trò chơi với những que diêm chiến thuật tham lam chỉ đạo mỗi lần bốc nhiều số que diêm nhất có thể.

Ta chú ý rằng chiến thuật ổn định không phụ thuộc vào lịch sử trước đó, vì thế, nếu mỗi người chơi chơi theo chiến thuật ổn định, thì khi một vị trí lặp lại ván đấu sẽ lặp lại. Ta biết rằng trong cờ vua thì sự lặp lại nghĩa là hòa. Tuy nhiên ta có thể thỏa thuận là vòng lặp cũng có giá của nó (ví dụ khi xảy ra lặp thì tất cả cùng thua). Trong các trò chơi có vòng lặp ta biết rất ít về cân bằng Nash.

**Bài tập 1.6.** Có hay không cân bằng Nash trong cờ vua? Và nếu như bỏ đi luật hòa nếu một vị trí lặp lại 3 lần hay 50 nước không ăn quân hoặc tấn tốt?

Từ đầu đến nay ta mới chỉ xét các trò chơi có kết thúc, khi mà kết quả của trò chơi (chi trả) được xác định chỉ bởi vị trí kết thúc hoặc vòng lặp. Trong một số trò chơi, ngoài điều này, người chơi còn được nhận hoặc phải trả qua từng nước đi, và kết quả cuối cùng được xác định cho người chơi là tổng tất cả các thu chi.

**Bài tập 1.7.** Trên bàn có 5 que diêm. Ba người lần lượt bốc 1 hoặc 2 que diêm. Người bốc que diêm cuối cùng sẽ được thưởng 3 que diêm. Số điểm sẽ bằng số que diêm bốc được. Hãy xây dựng đồ thị trò chơi và tìm chiến thuật tối ưu cho tất cả các người chơi.

Nếu trò chơi kết thúc bởi vòng lặp thì ta sẽ giả sử rằng vòng lặp sẽ diễn ra vô hạn lần. Khi đó kết quả của người chơi sẽ hữu hạn khi và chỉ khi tổng thu chi của anh ta bằng 0. Trái lại tổng sẽ bằng $$+\infty$$ hoặc $$-\infty$$.

**Bài tập 1.8.** Có 100 tên cướp khát máu cướp nhà băng được 1 triệu đô-la và ngồi chia tiền. Đầu tiên, người thứ nhất đề xuất phương án: Tôi được chừng này, người thứ hai được chừng này, người thứ ba được chừng này ... sau đó cả 100 người biểu quyết. Nếu có ít nhất 1 nửa đồng ý thì đề xuất được chấp thuận và họ sẽ chia tiền theo phương án đó và giải tán. Nếu có trên một nửa chống, bọn cướp sẽ thủ tiêu người thứ nhất và người thứ hai lại đề xuất phương án chia mới, cứ như thế ... Mỗi một tên cướp được chỉ đạo bởi mong muốn trước tiên là được sống, sau đó (nếu mạng sống không bị đe dọa) là được nhiều tiền và cuối cùng (nếu như mạng sống và số tiền không bị ảnh hưởng) – thủ tiêu được càng nhiều càng tốt (dân xã hội đen mà). Hỏi tiền sẽ được chia thế nào nếu tất cả các tên cướp đều hành động và suy luận hoàn toàn logic (tức là hãy tìm cân bằng Nash).

## 2. Dẫn nhập "không có những định nghĩa chặt chẽ"

Ta xét câu hỏi sau: Những trò chơi vị trí với đầy đủ thông tin nào có cân bằng Nash trong các chiến thuật thuần túy ổn định? Trong một số trường hợp câu trả lời đã được biết. Ta điểm qua các trường hợp như vậy, bỏ qua các định nghĩa chính xác.

Cân bằng Nash tồn tại cho các lớp sau:

- (1) *Các trò chơi không lặp*: Trong các trò chơi này, các vị trí không thể lặp lại. Trong trường hợp này luôn tồn tại cân bằng. Thế nhưng trong Cờ vua và ngay cả Cờ vây thì có sự lặp lại của các vị trí.
- (2) *Các trò chơi đối kháng hai người chơi*: Lớp này có cả Cờ vua và Cờ vây. Nhưng nếu lợi ích của hai bên không đối kháng thì sao? Hay số người chơi lớn hơn 2 thì sao?
- (3) *Nếu như nước đi của người chơi phụ thuộc vào lịch sử trước đó*: Tuy nhiên chúng ta giới hạn người chơi chỉ dùng các chiến thuật ổn định. Nói cách khác, một nước đi chỉ phụ thuộc vào vị trí hiện tại và được chọn hoàn toàn xác định, không có một sự ngẫu nhiên nào. Ví dụ các trò chơi có dùng quân xúc sắc bị loại bỏ.

Chú ý rằng trong các trường hợp (1), (2) và (3) cân bằng tồn tại ngay cả khi có những nước đi ngẫu nhiên. Tuy nhiên ta biết rằng cân bằng có thể không tồn tại trong các trò chơi không có thông tin đầy đủ (ví dụ các trò chơi bài hoặc domino). Nhưng ta sẽ không xét những trò chơi như vậy, thậm chí còn không định nghĩa chúng.

Tóm tắt lại: Ta giới hạn việc xem xét các trò chơi với thông tin đầy đủ, không có các nước đi ngẫu nhiên và với chiến thuật thuần túy ổn định. Trong đó số người chơi có thể lớn hơn 2 và trong trường hợp 2 người thì lợi ích của họ không nhất thiết phải đối kháng.

Rất đáng ngạc nhiên là ngay cả trong trường hợp này ta cũng chưa có nhiều tiến triển. Có một số cách tiếp cận, trong đó đơn giản nhất chính là cân bằng Nash (ta sẽ định nghĩa dưới đây). Mặc dù các công trình về cân bằng Nash đã được đến 5 giải thưởng Nobel về kinh tế nhưng có cảm nhận rằng những câu hỏi toán học "đơn giản" và tự nhiên nhất cho đến nay vẫn là những câu hỏi mở.

Ở đây tôi sẽ đề xuất hai câu hỏi - giả thuyết như vậy. Các giả thuyết này đã được kiểm chứng, với sự trợ giúp của máy tính với những ví dụ đủ lớn (nhưng không quá lớn). Tôi hy vọng sẽ có những câu trả lời khẳng định, nhưng cũng không ngạc nhiên nếu có những phản ví dụ. Trong những giả thuyết này có những trường hợp riêng tương đối đơn giản mà ta có thể luyện tập. Tuy nhiên, các trường hợp riêng khác khá phức tạp và có một số trường hợp ta chưa biết kết quả giống như ở trường hợp tổng quát.

## 3. Các định nghĩa cơ bản

Tôi có cảm nhận rằng các định nghĩa dưới đây đều hiển nhiên một cách trực giác. Tuy nhiên, cách phát biểu hình thức có thể làm ai đó "sợ". Nếu quả là như vậy, hãy bỏ qua việc đọc phần này trong lần đọc đầu tiên và hãy sử dụng nó như từ điển hoặc sổ tay tra cứu.

### 3.1. Đồ thị trò chơi, vị trí và nước đi

Cho một đồ thị có hướng hữu hạn $$G = (V; E)$$. Mỗi một đỉnh $$v \in V$$ là một *vị trí* của trò chơi và cạnh có hướng $$e = (v, v')$$ là một *nước đi* có thể ở vị trí $$v$$. Các vị trí $$V_T \subseteq V$$, mà ở đó không có nước đi, được gọi là các *vị trí kết thúc*. Ta cũng chọn vị trí khởi đầu $$v_0 \in V \setminus V_T$$.

Mỗi một vị trí không kết thúc $$v \in V \setminus V_T$$ ta cho tương ứng với người chơi $$i \in I = \{1, 2, \dots, n\}$$, người sẽ chọn nước đi ở vị trí $$v$$. Ta sẽ nói $$i$$ kiểm soát $$v$$ và viết $$i = \phi(v)$$. Nói cách khác, ánh xạ $$\phi : V \setminus V_T \to I$$ phân phối các vị trí không kết thúc cho các người chơi. Bộ ba $$\{G, \phi, v_0\}$$ được gọi là *cấu trúc vị trí*.

### 3.2. Chiến thuật và tình huống

*Chiến thuật* $$x_i$$ của người chơi $$i \in I$$ là kế hoạch cho phép chọn nước đi $$e = (v, v')$$ trong mọi vị trí $$v \in \phi^{-1}(i)$$, điểm kiểm soát bởi $$i$$; nói cách khác ánh xạ $$x_i$$ cho tương ứng mỗi vị trí $$v \in \phi^{-1}(i)$$ một nước đi $$e = (v, v')$$ từ $$v$$. Đây chính là chiến thuật thuần túy ổn định. Như đã nói trước đây, các chiến thuật khác ta sẽ không xét đến và cũng không định nghĩa.

*Các ván đấu*: Ta giả sử người chơi thứ $$i$$ sẽ chọn chiến thuật $$x_i$$, và bộ các chiến thuật $$x = (x_1, x_2, \dots, x_n)$$ được gọi là gói chiến thuật hay *tình huống*. Mỗi một tình huống xác định một cách duy nhất ván đấu $$p(x)$$, vì mọi người chơi $$i \in I$$ trong mọi vị trí $$v \in \phi^{-1}(i)$$ biết anh ta phải đi nước nào (tương ứng với chiến thuật $$x_i$$). Ván đấu $$p(x)$$ bắt đầu ở $$v_0$$ và hoặc sẽ kết thúc ở một vị trí kết thúc $$v \in V_T$$ hoặc bị lặp, tức là xuất hiện chu trình có hướng $$C$$ mà sau đó sẽ lặp lại vô hạn (ván đấu $$p(x)$$ không thể thoát khỏi $$C$$, vì tất cả các chiến thuật là ổn định).

Như vậy chúng ta thu được ánh xạ $$g : X \to P$$ mà mỗi một tình huống $$x \in X$$ được cho tương ứng với một ván đấu $$p \in P$$. Các ánh xạ như vậy được gọi là *thể thức chơi*.

### 3.3. Hàm lượng giá

Mỗi một người chơi $$i \in I$$ sau mỗi nước đi $$e \in E$$ trả một khoản phí $$c(i, e) \in \mathbb{R}$$. Số thực này gọi là *giá địa phương* (nếu như $$c(i, e) < 0$$, thì $$i$$ không trả mà ngược lại được nhận $$\lvert c(i, e) \rvert$$).

Cấu trúc vị trí và thanh toán địa phương xác định trò chơi trong hình thức vị trí. Giá hiệu quả của ván đấu $$p = p(x)$$ được định nghĩa cho từng người chơi $$i \in I$$ như sau. Nếu $$p$$ kết thúc ở vị trí $$v \in V_T$$ thì giá của nó $$c(i, p) = \sum_{e \in p} c(i, e)$$ là cộng tính, tức là bằng tổng giá của tất cả các nước đi của $$p$$. Nếu $$p$$ bị lặp, thì ta cần tính giá $$c(i, C) = \sum_{e \in C} c(i, e)$$ của xích $$C$$ tương ứng đối với $$i$$. Nếu như $$c(i, C) \ge 0$$, thì $$c(i, p) = \infty$$ và $$c(i, p) = -\infty$$, nếu như $$c(i, C) < 0$$.

Định nghĩa này là tự nhiên, vì chu trình sẽ lặp lại vô hạn lần, còn các giá địa phương sẽ được cộng lại. Tuy nhiên, nếu như ván đấu bị lặp ở "chu trình 0", $$c(i, C) = 0$$, ta vẫn đặt $$c(i, p) = \infty$$. Đây chỉ là một quy ước cho tiện lợi.

Thể thức chơi $$g$$ và giá hiệu quả $$c$$ xác định trò chơi $$(g, c)$$ ở dạng chuẩn. Tất nhiên, mọi một người chơi $$i$$ đều cố gắng tối thiểu hóa giá hiệu quả $$c(i, p)$$ của mình.

*Trò chơi kết thúc*: Nước đi $$e = (v, v')$$ được gọi là nước kết thúc nếu $$v' \in V_T$$. Chú ý rằng nước kết thúc không thể thuộc vào một chu trình nào. Hàm lượng giá (và cả trò chơi) được gọi là *kết thúc* nếu $$c(i, e) \equiv 0$$ với mọi người chơi $$i$$ và với mọi nước đi không kết thúc $$e$$. Trong trường hợp này, giá của trò chơi sẽ chỉ phụ thuộc vào vị trí kết thúc. Nếu ván đấu $$p$$ bị lặp thì giá sẽ bằng $$\infty$$ hoặc $$-\infty$$.

*Trò chơi với tổng 0*: Hàm lượng giá (và chính trò chơi) có tổng 0 nếu $$\sum_{i \in I} c(i, e) = 0$$ với mọi nước $$e \in E$$. Trò chơi cho 2 người, $$n = 2$$ với tổng 0 đóng một vai trò rất quan trọng cả về mặt lịch sử lẫn theo bản chất. Mọi trò chơi với $$n$$ người có thể chuyển dễ dàng thành trò chơi $$n + 1$$ người với tổng 0: Chỉ cần đưa vào người chơi thứ $$n + 1$$ – "ông tám" (người không kiểm soát một vị trí nào) và xác định giá địa phương của anh ta theo công thức $$c(n + 1, e) = -\sum_{i=1}^n c(i, e)$$.

*Trò chơi ở dạng chuẩn*: Định nghĩa chung.

Ta giả sử $$I = \{1, 2, \dots, n\}$$ là tập hợp các người chơi, $$X_i$$ – tập hữu hạn các chiến thuật của người chơi thứ $$i \in I$$ và $$X = X_1 \times X_2 \times \dots \times X_n$$ là tích Đề-các của chúng, tức là tập hợp các tình huống.

Tiếp theo, giả sử $$P$$ là một tập hợp bất kỳ các kết quả của trò chơi (trong trường hợp của chúng ta là ván đấu). Mọi ánh xạ $$g : X \to P$$ được gọi là thể thức chơi.

Cuối cùng, giả sử có hàm lượng giá $$c : I \times P \to \mathbb{R}$$. Các giá trị thực $$c(i, p)$$ của nó sẽ cho ta biết người chơi $$i \in I$$ sẽ phải trả bao nhiêu tiền cho ván đấu $$p \in P$$. Cặp $$(g, c)$$ xác định trò chơi ở dạng chuẩn.

*Cân bằng Nash và điểm yên ngựa*: Tình huống $$x = (x_1, x_2, \dots, x_n) \in X_1 \times \dots \times X_n = X$$ được gọi là *cân bằng Nash* nếu như sự thay đổi chiến thuật bởi mọi người chơi $$i \in I$$ (nhưng chỉ một người) đều không đem lại lợi ích cho anh ta, tức là không làm giảm giá đối với anh ta. Một cách hình thức có thể viết thế này: $$c(i, g(x)) \le c(i, g(x'))$$ với mọi người chơi $$i \in I$$ và mọi tình huống $$x' \in X$$ mà mọi tọa độ (chiến thuật) của nó vẫn giống như của $$x$$ ngoại trừ có thể là tại tọa độ $$i$$, nói cách khác, chỉ có $$x'_i$$ có thể khác $$x_i$$.

Khái niệm này được đưa ra bởi John Nash năm 1950. Trong trường hợp các trò chơi 2 người với tổng 0 cân bằng Nash có tên là *điểm yên ngựa*. Khái niệm này đã ra đời từ 200 năm trước đó.

Khác với điểm yên ngựa, khái niệm cân bằng Nash khá nhạy cảm đối với các chỉ trích. Thông thường thì hai người chơi có thể thay đổi chiến thuật cùng một lúc và cả hai đều được lợi. Hơn thế, thỉnh thoảng điều này có thể xảy ra với cả $$n$$ người chơi. Tình huống cân bằng (trong các chiến thuật thuần túy) có thể không tồn tại nói chung. Và nếu tồn tại thì chúng có thể có nhiều. Hơn nữa, không chỉ là các cân bằng mà các thanh toán cân bằng cũng có thể có nhiều. Điểm yên ngựa không có đa số những điểm yếu này. Tuy nhiên, đả phá Nash không phải là mục tiêu của chúng ta (chúng ta cũng nhớ về 5 giải Nobel).

*Cân bằng Nash thuần nhất*: Tình huống $$x \in X$$ được gọi là cân bằng Nash thuần nhất nếu như nó cân bằng không những chỉ với vị trí khởi đầu đã cho $$v_0 \in V$$, mà với mọi vị trí không kết thúc $$v'_0 \in V$$ khác.

## 4. Các bài toán và giả thiết

Chúng ta sẽ quan tâm đến các định lý tồn tại cân bằng Nash (tức là giải được theo Nash) của các trò chơi vị trí đã được định nghĩa ở trên (độ phức tạp của bài toán tôi đánh giá bằng số điểm tôi viết ở trong ngoặc).

**Giả thuyết 1 (500):** Có phải chăng mọi trò chơi vị trí cho 2 người đều giải được theo Nash?

**Bài toán 1 (10):** Hãy chứng tỏ rằng, không mất tính tổng quát ta có thể giả sử rằng không có các "chu trình 0", nói chặt chẽ hơn là các chu trình có hướng với tổng giá địa phương bằng 0. Nói cách khác, có thể không mất tổng quát giả sử rằng $$\sum_{e \in C} c(i, e) \neq 0$$ với mọi chu trình có hướng $$C$$ và với mọi người chơi $$i \in I = \{1, 2\}$$.

Nhắc lại là giá hiệu quả của mọi ván đấu có lặp bằng $$+\infty$$ hoặc $$-\infty$$.

Đây là một giả thuyết hoàn toàn mới. Vladimir Udalov đã viết chương trình khẳng định giả thuyết đúng cho nhiều đồ thị có hướng với $$10 - 18$$ đỉnh.

**Bài toán 2 (25):** Giả thuyết 1 không tổng quát được lên cho trường hợp 3 người chơi. Hãy xây dựng ví dụ.

Đối với các trò chơi cho 2 người với tổng bằng 0 giả thuyết là đúng nhưng chứng minh rất phức tạp. Hơn thế, trong trường hợp này có thể đưa vào giá hiệu quả hữu hạn của mỗi ván đấu $$p$$, kết thúc bằng "chu trình 0" $$C$$, sao cho điểm yên ngựa luôn tồn tại (nhắc lại rằng theo định nghĩa $$c(i, p) = +\infty$$ trong trường hợp này). Tuy nhiên một tái định nghĩa như vậy không đơn giản.

**Bài toán 3 (70):** Hãy thử tìm định nghĩa đó và chứng minh tính giải được. Chứng tỏ rằng các "cố gắng đơn giản" không qua được cửa này. Ví dụ nếu đặt $$c(i, p) = 0$$ hay $$c(i, p) = \sum_{e \in p} c(i, e)$$ thì có thể không có điểm yên ngựa. Hãy xây dựng ví dụ.

**Giả thuyết 2 (500):** Có phải chăng mọi trò chơi vị trí với $$n$$ người chơi, trong đó mọi giá địa phương đều không âm đều giải được theo Nash?

**Bài toán 3a (5):** Chứng minh rằng ta chỉ cần xét trường hợp giá địa phương lớn hơn 0. Giả thuyết này chưa được chứng minh ngay cả trong các trường hợp "rất riêng".

**Giả thuyết 2a (300):** Thanh toán kết thúc. Trong đó giá hiệu quả của mọi ván đấu lặp đối với mỗi người chơi bằng $$+\infty$$.

**Giả thuyết 2b (400):** Thanh toán kết thúc. Trong đó vẫn như cũ mọi chu trình đều tạo ra cùng một kết quả, *NHƯNG* không nhất thiết là kết quả tệ nhất cho mọi người chơi. Thay vì điều này, bây giờ ta sẽ giả sử rằng mỗi một người chơi đều sắp xếp tất cả các vị trí kết thúc và kết quả chu trình một cách tùy ý.

**Giả thuyết 2c (300):** Trường hợp hai người chơi $$n = 2$$. Trong trường hợp này ta gom hai Mệnh đề của giả thuyết 1 và 2 lại.

**Bài toán 4 (100):** Chứng minh rằng trong trường hợp hai người chơi và hàm giá kết thúc Giả thuyết 2 vẫn đúng.

Kết quả này có thể được suy ra từ một định lý cũ của tôi, năm 1975:

Theo định nghĩa, thể thức trò chơi cho $$n$$ người $$g : X_1 \times X_2 \times \dots \times X_n \to P$$ giải được theo Nash nếu trò chơi tương ứng $$(g, c)$$ có ít nhất một cân bằng Nash với mọi hàm lượng giá $$c : I \times P \to \mathbb{R}$$. Ở đây $$c(i, p)$$ – giá của kết quả $$p \in P$$ cho người chơi $$i \in I$$.

Trong trường hợp 2 người chơi $$I = \{1, 2\}$$ bên cạnh định nghĩa tổng quát về tính giải được ta cũng xét các tính chất yếu hơn: Thể thức chơi hai người $$g$$ được gọi là *giải được đối kháng* nếu nó giải được trong lớp các trò chơi với tổng 0. Cuối cùng $$g$$ được gọi là *$$\pm 1$$ giải được* nếu nó giải được trong lớp các trò chơi 2 người với tổng 0, trong đó hàm lượng giá chỉ nhận 2 giá trị: $$+1$$ hay $$-1$$.

**Bài toán 5 (100):** Chứng minh rằng tất cả ba tính chất (giải được, giải được đối kháng và giải được $$\pm 1$$) là tương đương.

Sự tương đương của hai tính chất cuối cùng tôi đã chứng minh nhiều năm trước đây, vào năm 1973, nhưng còn trước đó hơn nữa, Edmonds, J.; Fulkerson đã chứng minh được: Edmonds, J.; Fulkerson, D. R. (1970), "Bottleneck extrema", *Journal of Combinatorial Theory* 8:3 (1970) 299–306. Rất đáng tiếc, kết luận của bài toán 5 không tổng quát hóa được lên cho trường hợp trò chơi 3 người. Ta phát biểu điều này chặt chẽ hơn. Mọi thể thức chơi $$n$$ người, $$I = \{1, 2, \dots, n\}$$ có thể cho tương ứng với $$n$$ thể thức chơi cho 2 người, trong đó người chơi $$i$$ chơi với $$I \setminus \{i\}$$ với $$i \in I$$.

**Bài toán 5a (50):** Hãy nêu ví dụ một thể thức chơi với 3 người chơi, không giải được theo Nash, sao cho 3 thể thức chơi 2 người tương ứng với nó giải được.

**Bài toán 5b (20):** Hãy nêu một ví dụ ngược lại, một trò chơi 3 người giải được theo Nash nhưng các thể thức chơi 2 người tương ứng với nó không giải được.

**Bài toán 6 (20):** Hãy chứng tỏ rằng bài toán 4 có thể đưa về bài toán 5.

**Bài toán 7 (15):** Chứng minh rằng cân bằng Nash tồn tại nếu như đồ thị $$G$$ không lặp (không có chu trình có hướng).

*Hướng dẫn:* Hãy sử dụng quy hoạch động. Trong lý thuyết trò chơi vị trí cái này gọi là "quy nạp ngược".

Kết quả này thu được bởi Harold Kuhn (1952) và David Gale (1953) ngay sau khi Nash đưa ra khái niệm cân bằng.

**Bài tập 7a (20):** Chứng minh rằng với các trò chơi không lặp cân bằng Nash tồn tại ngay cả trong trường hợp cho phép có những vị trí may mắn (trong đó được cho phân phối xác suất). Tất nhiên, để giải được cả hai bài này ta chỉ được 20 điểm tối đa, chứ không phải 35.

**Bài toán 8 (40):** Chứng minh rằng cân bằng Nash (điểm yên ngựa) tồn tại cho các trò chơi vị trí hai người với tổng 0.

Nói riêng kết quả này áp dụng cho cờ vua và cờ vây. Kết quả này Ernst Zermelo đã báo cáo trên Đại hội toán học thế giới lần thứ 5 vào năm 1912. Báo cáo của ông có tên "Về ứng dụng của lý thuyết tập hợp vào cờ vua".

Tôi lưu ý rằng ngay trong trường hợp này, kết quả có thể mở rộng, cho phép các vị trí may mắn. Tuy nhiên điều này sẽ đưa chúng ta đi xa về phía các trò chơi ngẫu nhiên. Vì vậy sau này ta để hướng này qua một bên, dành cho lần khác.

**Bài toán 9 (10):** Ta quy ước kết thúc trò chơi ngay từ lần đầu tiên vị trí được lặp lại. Và kết quả của trò chơi chính là chu trình thu được. Hãy chứng minh rằng trong trường hợp này đồ thị hữu hạn có thể được thay thế bởi cây hữu hạn (trong đó sẽ không chỉ không có các chu trình có hướng, mà nói chung là không có chu trình). Tại sao Giả thuyết 1 và 2 không thể suy ra từ bài toán 7?

**Bài toán 10 (15):** Hãy nêu ví dụ trò chơi kết thúc của hai người chơi trong đó chỉ có 1 chu trình và không có cân bằng thuần nhất (chu trình không nhất thiết phải là kết quả tệ nhất cho cả hai đối thủ. Mỗi một người trong họ sắp xếp các vị trí kết thúc và chu trình một cách tùy ý).

**Bài toán 11 (100):** Hãy nêu ví dụ một trò chơi kết thúc hai người chơi trong đó không có cân bằng thuần nhất và chỉ có đúng một chu trình, là kết quả tệ nhất cho cả hai đối thủ.

**Bài toán 12 (25):** Hãy nêu ví dụ tương tự một trò chơi kết thúc 3 người chơi: Trong đó không có cân bằng thuần nhất và chỉ có một chu trình là kết quả tệ nhất cho cả 3 người chơi.

Các ví dụ như vậy được xây dựng cách đây không lâu: Bài toán 11 vào năm 2003, còn bài toán 12 năm 2008. Tất nhiên, trong tất cả 3 trường hợp (Bài toán 10, 11, 12) đối với mọi vị trí khởi đầu cố định, cân bằng tồn tại. Nếu không thì Giả thuyết 2 đã bị bác bỏ rồi.
