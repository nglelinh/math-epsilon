---
layout: epsilon_article
issue_slug: "so-07"
slug: "12-cong-cu-truy-hoi-va-quy-nap-trong-cac-bai-toan-tro-choi"
section: "Tổ hợp"
title: "Công cụ truy hồi và quy nạp trong các bài toán trò chơi"
author: "Lê Thị Minh Thảo"
pages: "111–124"
year: 2016
lang: vi
permalink: /epsilon/so-07/cong-cu-truy-hoi-va-quy-nap-trong-cac-bai-toan-tro-choi/
---

*Lê Thị Minh Thảo (ĐHSP TP Hồ Chí Minh)*

Đối với những học sinh yêu toán sơ cấp, đặc biệt là tổ hợp thì ắt hẳn, phương pháp truy hồi và nguyên lí quy nạp đã không còn gì xa lạ. Tuy nhiên, để áp dụng được các công cụ đắc lực trên vào giải bài toán thành công thì đôi khi cần trải qua những quá trình và suy luận ban đầu không phải dễ dàng. Trong bài viết này, tác giả xin đóng góp một số ý tưởng trong quá trình tìm tòi, phân tích đó thông qua hai bài toán trò chơi nổi tiếng.

## 1. Bài toán tháp Hà Nội và một số dạng mở rộng liên quan

Tháp Hà Nội là một trò chơi toán học. Nó có thể đã xuất hiện ở Đông Á từ thế kỷ XIX hoặc trước đó. Trò chơi này sau được đưa sang phương Tây lần đầu bởi nhà toán học người Pháp Edouard Lucas vào năm 1883. Đầu tiên ta hãy xem thử phát biểu của bài toán gốc.

**Bài 1.** Tương truyền rằng ở một ngôi tháp tại Hà Nội có một tấm đế bằng đồng, trên đó có đặt ba chiếc cọc bằng kim cương. Lúc khai thiên lập địa, trên cọc số 1, Phật tổ Như Lai đã xếp 64 chiếc đĩa bằng vàng có đường kính khác nhau sao cho các đĩa có đường kính lớn hơn xếp ở dưới, các đĩa ở phía trên càng trên cao càng nhỏ dần. Các nhà sư được yêu cầu chuyển tất cả các chiếc đĩa ở cọc số 1 sang cọc số 3 với quy tắc sau:

- Mỗi lần chỉ chuyển đi một chiếc đĩa.
- Trong quá trình di chuyển không được đặt đĩa lớn lên trên đĩa nhỏ (do đó cần thiết có thêm chiếc cọc trung gian số 2).

Giả sử mỗi lần chuyển một chiếc đĩa mất 1 giây. Hỏi các nhà sư cần thời gian ít nhất là bao lâu để chuyển tất cả các đĩa ở cọc số 1 sang cọc số 3?

**Phân tích.**

Đầu tiên ta hãy thử với các số đĩa nhỏ. Gọi số đĩa là $$n$$ và $$u_n$$ là số lần ít nhất để chuyển tất cả các chiếc đĩa ở cọc số 1 sang cọc số 3.

Ta thử tính một vài giá trị của $$u_n$$.

Với $$n = 2$$, ta cần thực hiện 3 phép chuyển sau:

- Chuyển đĩa bé sang cọc số 2.
- Chuyển đĩa lớn sang cọc số 3.
- Chuyển đĩa bé về cọc số 3.

Suy ra $$u_2 = 3$$. Với $$n = 3$$, ta cần thực hiện theo 3 giai đoạn sau:

- Chuyển hai đĩa ở phía trên sang cọc số 2: Như đã thấy ở trường hợp $$n = 2$$, ta cần 3 phép chuyển.
- Chuyển đĩa lớn nhất sang cọc số 3.
- Chuyển hai đĩa ở cọc số 2 về cọc số 3: Như đã thấy ở trường hợp $$n = 2$$, ta cần 3 phép chuyển.

Do đó, ta cần $$3 + 1 + 3 = 7$$ phép chuyển và $$u_3 = 7$$.

Trường hợp $$n = 3$$ gợi ý cho ta thiết lập quan hệ truy hồi mà dãy $$(u_n)$$ phải thỏa mãn. Để chuyển được $$n$$ chiếc đĩa theo quy tắc trên, ta phải thực hiện theo 3 công đoạn sau:

1. **Công đoạn 1:** Chuyển $$n - 1$$ đĩa ở phía trên chiếc đĩa lớn nhất sang cọc số 2 theo quy tắc trên. Ta chỉ cần $$u_{n-1}$$ phép chuyển. Chiếc đĩa lớn nhất vẫn giữ nguyên ở cọc số 1 khi di chuyển tất cả các chiếc đĩa trên nó.
2. **Công đoạn 2:** Chuyển đĩa lớn nhất sang cọc số 3.
3. **Công đoạn 3:** Chuyển $$(n - 1)$$ đĩa ở cọc số 2 về cọc số 3 và đặt lên trên chiếc đĩa lớn nhất. Ta cần $$u_{n-1}$$ phép chuyển.

![Các công đoạn chuyển đĩa trong bài toán Tháp Hà Nội](/public/epsilon/so-07/figures/fig12-1.svg)

Đến đây thì công việc còn lại hoàn toàn rõ ràng, xin nhường lại cho bạn đọc. Bằng quy nạp, ta cũng dễ dàng chứng minh được tính ít nhất của phép chuyển đã nêu ở trên.

**Nhận xét.** Trong bài toán trên việc quan trọng là ta xác định các công đoạn bắt buộc, nhất thiết phải thực hiện dựa vào giả thiết, và sau đó sử dụng truy hồi để tính số bước ngắn nhất.

Tiếp theo, chúng ta hãy cùng đến với một số dạng mở rộng sau đây:

---

**Bài 2 (Codeforces contest 2012).** Có ba hộp bóng đặt cạnh nhau trên đường thẳng, đánh số thứ tự là 1, 2, 3 từ trái sang phải. Hộp đầu tiên chứa $$n$$ quả bóng, kích thước đôi một khác nhau. Hai hộp còn lại rỗng. Người ta cho phép chuyển bóng theo quy tắc sau:

1. Mỗi lần chuyển chỉ chuyển được một quả bóng sang hộp đặt cạnh nó.
2. Quả bóng được chuyển phải là quả bóng lớn nhất trong hai hộp.

Hãy tính số bước chuyển nhỏ nhất để có thể chuyển tất cả các quả bóng từ hộp thứ 1 sang hộp thứ 3.

**Phân tích.**

Vẫn như các lần trước, chúng ta sẽ lại thử và dự đoán, với hy vọng rằng trong các tình huống đơn giản, có thể tìm ra được quy luật nào đó cho bài toán này.

Với $$n = 1$$, số bước chuyển hiển nhiên là 2.

Với $$n = 2$$, nhiều hơn 1 quả so với trường hợp trên, nhưng ta vẫn dễ dàng làm được. Cụ thể các bước chuyển trong bảng bên dưới:

| Lần | Hộp 1 | Hộp 2 | Hộp 3 |
| :---: | :---: | :---: | :---: |
| 0 | 12 | 0 | 0 |
| 1 | 1 | 2 | 0 |
| 2 | 1 | 0 | 2 |
| 3 | 0 | 1 | 2 |
| 4 | 0 | 12 | 0 |
| 5 | 2 | 1 | 0 |
| 6 | 2 | 0 | 1 |
| 7 | 0 | 2 | 1 |
| 8 | 0 | 0 | 12 |

Quy ước số 0 trong hộp nghĩa là hộp không có gì. Để thuận tiện ta đánh số các quả bóng là 1, 2, 3 theo thứ tự kích thước $$1 < 2 < 3$$.

Ở trường hợp này số bước chuyển là 8. Với $$n = 3$$, trường hợp này có lẽ cần khá nhiều bước?

| Lần | Hộp 1 | Hộp 2 | Hộp 3 | Lần | Hộp 1 | Hộp 2 | Hộp 3 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 123 | 0 | 0 | 14 | 0 | 12 | 3 |
| 1 | 12 | 3 | 0 | 15 | 2 | 1 | 3 |
| 2 | 12 | 0 | 3 | 16 | 2 | 13 | 0 |
| 3 | 1 | 2 | 3 | 17 | 23 | 1 | 0 |
| 4 | 1 | 23 | 0 | 18 | 23 | 0 | 1 |
| 5 | 13 | 2 | 0 | 19 | 2 | 3 | 1 |
| 6 | 13 | 0 | 2 | 20 | 2 | 0 | 13 |
| 7 | 1 | 3 | 2 | 21 | 0 | 2 | 13 |
| 8 | 1 | 0 | 23 | 22 | 0 | 23 | 1 |
| 9 | 0 | 1 | 23 | 23 | 3 | 2 | 1 |
| 10 | 0 | 13 | 2 | 24 | 3 | 0 | 12 |
| 11 | 3 | 1 | 2 | 25 | 0 | 3 | 12 |
| 12 | 3 | 12 | 0 | 26 | 0 | 0 | 123 |
| 13 | 0 | 123 | 0 | | | | |

Ở trường hợp này ta cần 26 bước.

Nhìn lại các giá trị ta đã tính được:

- $$n = 1$$ thì ta có $$2$$;
- $$n = 2$$ thì ta có $$8$$;
- $$n = 3$$ thì ta có $$26$$.

Nhận thấy các số này tăng rất nhanh, và nếu ta làm tiếp $$n = 4$$ thì có lẽ số bước thu được là rất lớn. Suy luận một chút ta tìm một mối quan hệ giữa các số trên, ta hoàn toàn có thể liên tưởng tới con số $$3^n - 1$$. Nếu "ăn gian" một chút nhằm củng cố thêm độ tin cậy của công thức trên, trong trường hợp $$n = 0$$, rõ ràng không cần chuyển gì cả và 0 lần cũng tương ứng với $$3^0 - 1$$.

Việc dự đoán tới đây là xong, bây giờ việc cần làm là phải liệt kê các trạng thái bắt buộc phải có trong quá trình chuyển để thiết lập quan hệ. Gọi $$u_n$$ là số bước chuyển cần tìm ứng với $$n$$.

Nhận thấy với giả thiết hai điều kiện bắt buộc trên thì để chuyển được bóng số 1 sang hộp 3 thì ta phải đạt được trạng thái:

| Hộp 1 | Hộp 2 | Hộp 3 |
| :---: | :---: | :---: |
| $$2, 3, \ldots, n$$ | $$1$$ | $$0$$ |

Và tiếp tục mạch suy luận như trên, để đạt được trạng thái trên thì ta phải có trạng thái:

| Hộp 1 | Hộp 2 | Hộp 3 |
| :---: | :---: | :---: |
| $$1$$ | $$0$$ | $$2, 3, \ldots, n$$ |

Do bóng được chuyển phải là bóng lớn nhất và mỗi lần chỉ chuyển được sang hộp bên cạnh thì muốn chuyển số 1 qua hộp thứ hai thì $$(n - 1)$$ quả bóng còn lại phải nằm ở hộp thứ 3.

Suy luận đến đây có vẻ rõ ràng, nếu chuyển được bóng số 1 từ hộp 2 sang hộp 3 thì khi đó $$(n - 1)$$ quả bóng còn lại phải nằm ở hộp 1, và lúc này do điều kiện 2 nên bóng số 1 không làm ảnh hưởng đến việc chuyển $$(n - 1)$$ quả bóng kia từ hộp 1 sang hộp 3 và số bước chuyển trong lúc này là $$u_{n-1}$$.

Vì thế nên ta chỉ cần tính số bước chuyển bóng 1 từ hộp 1 sang hộp 2. Theo suy luận trên thì lúc này các quả bóng còn lại phải nằm ở hộp 3, và để chuyển các quả bóng đó từ hộp 1 sang hộp 3 thì cần $$u_{n-1}$$ bước chuyển. Tới đây thì ý tưởng đã rõ ràng, các bước cần làm để có số bước chuyển nhỏ nhất cho $$n$$ quả bóng là:

- **Công đoạn 1:** Chuyển $$(n - 1)$$ quả lớn nhất từ hộp 1 sang hộp 3, có $$u_{n-1}$$ bước chuyển. Sau đó chuyển quả bóng 1 sang hộp 2.
- **Công đoạn 2:** Chuyển $$(n - 1)$$ quả bóng đó từ hộp 3 sang hộp 1, có $$u_{n-1}$$ bước chuyển. Sau đó chuyển quả bóng 1 sang hộp 3.
- **Công đoạn 3:** Chuyển $$(n - 1)$$ quả bóng từ hộp 1 về hộp 3, có $$u_{n-1}$$ bước chuyển.

Một lần nữa, công việc còn lại xin nhường cho bạn đọc. Đáp số bài toán chính là con số đã dự đoán ban đầu.

Bài toán trên nhìn ban đầu có vẻ rắc rối vì có những hai điều kiện ràng buộc, nhưng bằng suy luận khéo léo, chúng ta đã biến những ràng buộc đó trở thành những điều kiện thuận lợi cho công cụ truy hồi đắc lực của ta.

Từ đây ta có cảm tưởng như chưa hẳn nhiều điều kiện đã khó mà đôi khi có thể những điều kiện ban đầu bị nới lỏng mới làm khó bài toán của ta. Sau đây, hãy cùng tìm hiểu thêm một số dạng cải biên của bài toán Tháp Hà Nội.

---

**Bài 3 (cyclic moving).** Giả thiết như bài toán 1, và thêm điều kiện: đóng ba cọc trên ba đỉnh tam giác, chỉ được chuyển đĩa từ cọc này sang cọc bên cạnh theo chiều kim đồng hồ (hoặc ngược lại).

**Bài 4 (parallel moving).** Giả thiết như bài toán 1, thêm vào điều kiện: có thể chuyển các đĩa từ cọc này sang cọc khác trong cùng một thời gian.

Tương tự như hai bài toán 1 và bài toán 2, ta hãy cùng giải quyết các bài toán vừa mới đưa ra ở trên. Trước hết là bài toán 3:

**Phân tích:**

Không mất tính tổng quát, ta giả sử chiều chuyển đĩa là $$1 - 2, 2 - 3, 3 - 1$$.

![Chiều chuyển đĩa theo chiều kim đồng hồ 1 - 2 - 3 - 1](/public/epsilon/so-07/figures/fig12-2.svg)

Với $$n = 1$$, hiển nhiên $$u_1 = 1$$.

Với $$n = 2$$ ta có các bước chuyển sau:

| Lần | Cọc 1 | Cọc 2 | Cọc 3 |
| :---: | :---: | :---: | :---: |
| 0 | 12 | 0 | 0 |
| 1 | 2 | 1 | 0 |
| 2 | 2 | 0 | 1 |
| 3 | 0 | 2 | 1 |
| 4 | 1 | 2 | 0 |
| 5 | 0 | 12 | 0 |

Do đó $$u_2 = 5$$.

Với $$n = 3$$ ta có bảng sau:

| Lần | Cọc 1 | Cọc 2 | Cọc 3 | Lần | Cọc 1 | Cọc 2 | Cọc 3 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 123 | 0 | 0 | 8 | 0 | 3 | 12 |
| 1 | 23 | 1 | 0 | 9 | 1 | 3 | 2 |
| 2 | 23 | 0 | 1 | 10 | 0 | 13 | 2 |
| 3 | 3 | 2 | 1 | 11 | 2 | 13 | 0 |
| 4 | 13 | 2 | 0 | 12 | 2 | 3 | 1 |
| 5 | 13 | 0 | 2 | 13 | 0 | 23 | 1 |
| 6 | 3 | 1 | 2 | 14 | 1 | 23 | 0 |
| 7 | 3 | 0 | 12 | 15 | 0 | 123 | 0 |

Do đó $$u_3 = 15$$.

Ta có thể tính được $$u_4 = 43$$, tuy nhiên số bước chuyển tương đối nhiều không trình bày ở đây.

Có lẽ ta vẫn chưa đoán được điều gì về con số tổng quát, đồng thời ta vẫn chưa thấy được truy hồi? Ta cần một ý tưởng mới hơn. Tại sao không đặt thêm một ẩn phụ để giải quyết bài toán, gỡ các nút thắt lung tung khi va phải những kiểu "truy hồi" dài bất tận.

Ta nhận thấy muốn chuyển đĩa $$n$$ từ cọc 1 sang cọc 2 (để số bước chuyển nhỏ nhất), thì ta phải chuyển được $$(n - 1)$$ đĩa nhỏ ở trên sang cọc 3. Và sau đó ta lại phải chuyển $$(n - 1)$$ đĩa nhỏ đó từ cọc 3 về lại cọc 2. Như thế còn chờ gì nữa ta không đặt một ẩn phụ $$S_n$$ cho số bước chuyển nhỏ nhất mà ta phải chuyển $$n$$ đĩa từ cọc hiện có sang một cọc cách nó một cọc khác (theo cách chuyển theo chiều kim đồng hồ).

Muốn chuyển được $$n$$ đĩa từ cọc 1 sang cọc 3, dễ dàng suy luận, ta có các công đoạn sau (để số bước chuyển nhỏ nhất):

- **Công đoạn 1:** Chuyển $$(n - 1)$$ đĩa từ cọc 1 sang cọc 3.
- **Công đoạn 2:** Chuyển đĩa thứ $$n$$ từ cọc 1 sang cọc 2.
- **Công đoạn 3:** Chuyển $$(n - 1)$$ đĩa từ cọc 3 sang cọc 2.
- **Công đoạn 4:** Chuyển đĩa thứ $$n$$ từ cọc 2 sang cọc 3.
- **Công đoạn 5:** Chuyển $$(n - 1)$$ đĩa từ cọc 1 sang cọc 3.

Theo đó ta có được hệ thức truy hồi $$S_n = 2S_{n-1} + u_{n-1} + 2$$. Do đó ta có hệ phương trình truy hồi sau:

$$\begin{cases}
u_n = 2S_{n-1} + 1 \\
S_n = 2S_{n-1} + u_{n-1} + 2
\end{cases}$$

Mọi chuyện đến đây coi như đã xong.

Tiếp theo là bài toán 4 (parallel moving). Ở đây ta quy ước các bước chuyển đúng luật là:

1. Chuyển hai đĩa trên cùng của một cọc sang hai cọc khác nhau.
2. Hoán đổi vị trí hai đĩa trên cùng của hai cọc.
3. Chuyển hai đĩa trên cùng của hai cọc về cọc thứ ba.
4. Chuyển một đĩa của một cọc (cọc thứ nhất) sang cọc khác (cọc thứ 2), và chuyển đĩa khác từ cọc thứ ba về cọc thứ nhất.

Các bước chuyển trên chỉ được phép thực hiện khi sao cho yêu cầu "đĩa nhỏ nằm trên đĩa lớn" vẫn được đảm bảo.

**Phân tích:** Ở đây ta không phân tích kĩ bài toán này, vì thực chất nó là một cách thu gọn các bước của bài toán 1, bài toán này hoàn toàn có thể được giải bằng phương pháp truy hồi mà ta đang tìm hiểu.

**Nhận xét:** Bằng phương pháp truy hồi, các bài toán trên đã được giải quyết trọn vẹn bằng tư tưởng tự nhiên và rõ ràng. Thêm vào đó, bằng cách đổi điều kiện, thêm bớt giả thiết bài toán gốc ban đầu, ta có thể sáng tạo một loạt các bài toán khác, lạ mắt hơn nhưng vẫn nằm trong tầm giải quyết của phương pháp này.

---

**Bài 5.** Giả thiết tương tự bài toán 1, thay điều kiện chuyển đĩa thành:

1. Đĩa nhỏ luôn nằm trên đĩa lớn.
2. Chỉ được chuyển đĩa sang cọc bên cạnh.
3. Mỗi lần chỉ được chuyển một đĩa.

**Bài 6.** Giả thiết tương tự bài toán 2 nhưng bỏ bớt điều kiện phải chuyển bóng sang hộp bên cạnh (nghĩa là có thể thực hiện chuyển bóng ở hộp bất kì).

Hai bài toán 5 và 6 xin dành cho các bạn tự luyện. Ta hãy cùng nhau phân tích bài toán 7.

---

**Bài 7.** Đầu bếp của chúng tôi là người tùy tiện và khi ông ta làm một chồng bánh rán thì bánh có đủ kích cỡ. Vì thế, khi tôi dọn bánh cho một khách hàng, trên đường ra bàn ăn tôi sắp xếp lại (để cho cái nhỏ nhất nằm lật mặt trên cùng và cứ thế, cho đến cái lớn nhất nằm dưới cùng) bằng cách cầm nhiều bánh trên cùng lật lại, lặp đi lặp lại như vậy (thay đổi số lượng bánh được lật) thật nhiều lần cho đến khi hoàn tất. Nếu tôi có $$n$$ bánh rán, tôi có thể sẽ phải lật tối thiểu bao nhiêu lần trong mọi trường hợp để sắp xếp lại chúng?

*(Đây là bài toán được đăng trên tạp chí Chuyên Toán năm 1979 với tên gọi là "Pancake sorting" và chủ nhân lời giải tạp chí chính là Bill Gates)*

![Minh họa phép lật bánh rán trong bài toán Pancake sorting](/public/epsilon/so-07/figures/fig12-3.svg)

**Phân tích.**

Gọi số lần lật tối thiểu trong mọi trường hợp với $$n$$ bánh rán là $$u_n$$.

Với $$n = 1$$ thì $$u_1 = 0$$.

Với $$n = 2$$ thì $$u_2 = 1$$.

Với $$n = 3$$, ta xét trường hợp các bánh sắp theo thứ tự từ trên xuống dưới là $$1 - 3 - 2$$. Dễ thấy, ta có thể làm theo một trong hai cách sau đây:

- **Cách 1.** Bước đầu tiên lật 2 bánh. Ta có các bước sau $$1\ 3\ 2; 3\ 1\ 2; 2\ 1\ 3; 1\ 2\ 3$$. Ta có 3 bước.
- **Cách 2.** Bước đầu tiên lật 3 bánh. Ta có các bước sau $$1\ 3\ 2; 2\ 3\ 1; 3\ 2\ 1; 1\ 2\ 3$$. Ta có 3 bước.

Trong cả hai trường hợp, ta có 3 bước là số bước ít nhất. Do đó, $$u_3 = 3$$.

Với $$n = 4$$. Ta cần tìm số lần lật tối thiểu cho tất cả các trường hợp. Để làm ngắn gọn lời giải hơn, ta có một số nhận xét sau (dễ chứng minh):

- Nếu các bánh có thứ tự $$ABxy$$ được lật trong $$k$$ lần thì các bánh có thứ tự $$BAxy$$ có thể được lật trong $$k + 1$$ lần (lưu ý đây không phải số lần lật tối thiểu).
- Nếu bánh số 4 được đặt trên cùng thì số $$u_4$$ tối đa là 4, còn nếu bánh số 4 đặt dưới cùng thì $$u_4 = 3$$.

Từ các nhận xét trên ta chỉ cần xét các trường hợp bánh số 4 ở vị trí thứ 2 và 3. Ta có bảng sau:

| Trạng thái | Các bước lật bánh | Số lần |
| :---: | :--- | :---: |
| 1423 | 4123, 3214, 1234 | 3 |
| 2431 | 3421, 4321, 1234 | 3 |
| 3421 | 4321, 1234 | 2 |
| 2341 | 4321, 1234 | 2 |
| 1342 | 4312, 2134, 1234 | 3 |
| 2143 | 4123, 3214, 1234 | 3 |

Từ các nhận xét và bảng trên ta có $$u_4 = 4$$.

Từ các giá trị đã tính được $$u_1 = 0, u_2 = 1, u_3 = 3, u_4 = 4$$. Ta dự đoán các giá trị cần tính có thể chia làm hai nhóm $$u_{2k}$$ và $$u_{2k+1}$$ để dễ suy luận.

Ta xét $$n = 2k + 1$$ và chứng minh rằng khi $$k$$ tăng một đơn vị thì số bước chuyển tối thiểu phải tăng ít nhất 3 đơn vị.

Với $$k = 0, n = 1$$ thì số bước chuyển tối thiểu là 0.

Với $$k = 1, n = 3$$ thì ta có số bước chuyển tối thiểu là 3.

Sau đây ta có một số dự đoán:

1. $$u_{2k+1} = u_{2k} + 1$$ và $$u_{2k} = u_{2k-1} + 2$$.
2. $$u_n = \left\lfloor \frac{3n - 1}{2} \right\rfloor - 1$$.

Và dĩ nhiên là đó chỉ là dự đoán, nó chỉ giúp ta phần nào định hướng rõ ràng những việc ta cần làm. Công việc còn lại quả thật rất thú vị, bạn hãy thử xem nhé.

## 2. Về bài toán Shuffle pages

Đầu tiên, ta cùng phân tích bài toán sau đây, là một trò chơi nổi tiếng trên các trang web internet, thường được gọi là trò chơi "Chú ếch thông minh":

**Bài 8.** Có ba chú ếch vàng và ba chú ếch xanh ngồi trên lá sen theo mô hình sau: $$VVV\_XXX$$, trong đó dấu $$\_$$ chỉ lá sen còn trống, $$V$$ chỉ ếch vàng, $$X$$ chỉ ếch xanh.

Mỗi bước ta thực hiện điều khiển ếch di chuyển tuân theo các quy tắc sau:

1. Mỗi lần chỉ được di chuyển một con ếch.
2. Ếch chỉ có thể nhảy sang lá sen còn trống bên cạnh nó hoặc nhảy qua đầu đúng một con ếch khác để nhảy vào lá sen còn trống.
3. Ếch chỉ được nhảy tới, không được nhảy lùi.

Hỏi sau ít nhất bao nhiêu bước nhảy thì ta có thể đưa ếch về trạng thái $$XXX\_VVV$$? Từ đó tìm lời giải cho bài toán tổng quát.

**Phân tích.** Mục đích chính của ta không chỉ là tìm cách nhảy cho 3 con ếch vàng và 3 con ếch xanh, điều ta mong muốn ở đây là tìm một công thức tổng quát cho số bước nhảy tối thiểu của $$n$$ con ếch vàng và $$n$$ con ếch xanh.

Với $$n = 1$$ dễ dàng ta có 3 là số bước nhảy tối thiểu.

Với $$n = 2$$ ta có các bước nhảy sau:

| Lần | Trạng thái |
| :---: | :---: |
| 0 | `V V _ X X` |
| 1 | `V _ V X X` |
| 2 | `V X V _ X` |
| 3 | `V X V X _` |
| 4 | `V X _ X V` |
| 5 | `_ X V X V` |
| 6 | `X _ V X V` |
| 7 | `X X V _ V` |

Với $$n = 3$$ ta có các bước nhảy sau:

| Lần | Trạng thái | Lần | Trạng thái |
| :---: | :---: | :---: | :---: |
| 0 | `VVV_XXX` | 8 | `XVXV_VX` |
| 1 | `VV_VXXX` | 9 | `XVXVXV_` |
| 2 | `VVXV_XX` | 10 | `XVXVX_V` |
| 3 | `VVXVX_X` | 11 | `XVX_XVV` |
| 4 | `VVX_XVX` | 12 | `X_XVXVV` |
| 5 | `V_XVXVX` | 13 | `XX_VXVV` |
| 6 | `_VXVXVX` | 14 | `XXXV_VV` |
| 7 | `XV_VXVX` | 15 | `XXX_VVV` |

Nhìn vào các bảng trên, ta phần nào có thể dự đoán được kết quả tổng quát là $$n^2 + 2n$$.

Bây giờ ta sẽ kiểm chứng điều đó. Từ giả thiết bài toán ta có thể dễ dàng suy ra các nhận xét sau đây:

1. Không tồn tại trạng thái hai con ếch cùng màu nằm cạnh nhau mà trước đó có ít nhất một con ếch khác màu chưa nhảy về đích và trước đó không có lá sen còn trống.
2. Muốn đưa về trạng thái theo yêu cầu bài toán thì luôn tồn tại trạng thái xen kẽ: $$\_VXVXVX\ldots VX$$ (giả sử con ếch nhảy về đích đầu tiên là ếch xanh — nghĩa là con ếch đã nhảy được về vị trí mới nằm ở đầu đoạn thẳng).

Ta chứng minh nhận xét 2 (dễ dàng chứng minh được nhận xét 1).

Do ếch về đích đầu tiên là ếch xanh nên ta phải có trạng thái $$\_\ldots$$. Do điều giả sử trên nên tại đầu bên kia, tồn tại một con ếch xanh vẫn ở nguyên vị trí. Ta suy ra, các con ếch phải ở trạng thái xen kẽ. Thật vậy, giả sử tồn tại hai con ếch cùng màu ở cạnh nhau, từ nhận xét 1 và điều giả sử suy ra, hai con ếch đó phải là ếch xanh, và do đó cũng phải tồn tại hai con ếch vàng ở cạnh nhau, mâu thuẫn nhận xét 1 (do lá sen còn trống là lá đầu tiên). Vậy nhận xét 2 được chứng minh.

Dễ dàng tính được từ trạng thái xen kẽ $$\_VXVX\ldots VX$$ muốn đưa về trạng thái trong kết luận thì cần tối thiểu $$\frac{1}{2}(n^2 + 3n)$$. Do đó ta chỉ cần tính số bước nhảy tối thiểu để các con ếch đạt trạng thái xen kẽ.

Dựa vào các bảng trên (có thể làm thử thêm với trường hợp $$n = 4$$) ta có thể dự đoán số bước nhảy là $$\frac{1}{2}(n^2 + n)$$. Ta sẽ chứng minh điều đó bằng quy nạp và truy hồi.

Với $$n = 1, 2$$ khẳng định đúng. Giả sử khẳng định đúng với $$n = k$$, ta chứng minh nó cũng đúng với $$n = k + 1$$.

Để đạt được trạng thái xen kẽ $$\_VXVX\ldots VX$$ ta nhất thiết phải đạt được trạng thái trước đó là $$V\_XVX\ldots VX$$ và từ nhận xét 1, kết hợp suy luận trên ta suy ra trước đó nhất thiết phải có trạng thái $$V\_VXVX\ldots VXX$$.

Mặt khác theo giả thiết quy nạp để đạt được trạng thái trên ta cần tối thiểu $$\frac{1}{2}(k^2 + k)$$ và dễ dàng thấy từ trạng thái trên để chuyển về trạng thái xen kẽ mong muốn thì cần thêm tối thiểu $$k + 1$$ bước chuyển. Từ đây, theo nguyên lí quy nạp ta suy ra khẳng định trên là đúng.

Vậy từ các lập luận trên ta suy ra số bước chuyển tối thiểu cần thiết trong trường hợp $$n$$ con ếch vàng và $$n$$ con ếch xanh là $$n^2 + 2n$$.

**Nhận xét:** Trong bài toán trên, ta đã sử dụng tư tưởng chung đã nêu ở ban đầu, nghĩa là sử dụng phương pháp truy hồi như một công cụ đắc lực kết hợp với nguyên lí quy nạp. Tuy nhiên trong suốt quá trình giải quyết những bài toán đó thì việc tìm ra những công đoạn, hay ở đây chính là trạng thái bắt buộc phải đạt được đóng một vai trò quan trọng, như là mấu chốt giải quyết bài toán.

Để có thể hiểu rõ những tư tưởng trên hơn, xin mời mọi người đến với những bài toán có dạng gần giống sau đây.

---

**Bài 9.** Có một số viên ngọc khối lượng đôi một khác nhau, và không có cách nào chọn hai nhóm ngọc sao cho tổng các khối lượng các viên ngọc trong hai nhóm bằng nhau. Mục đích bài toán là thực hiện ít lần cân nhất để có thể sắp xếp các viên ngọc theo thứ tự khối lượng tăng dần.

1. Nếu có 4 viên ngọc, chứng minh rằng 4 lần cân là không đủ.
2. Nếu có 4 viên ngọc, tìm số lần cân nhỏ nhất có thể được.
3. Chứng minh rằng nếu có 8 viên ngọc thì 15 lần cân là không đủ. Tìm một cách thực hiện với 17 lần cân.
4. Chứng minh rằng nếu có $$2^n$$ ($$n > 0$$) viên ngọc thì $$(n - 1)2^n + 1$$ lần cân là đủ.

**Bài 10.** Có 6 học sinh có chiều cao khác nhau đang xếp hàng dọc. Một thầy bói mù phải xếp các bạn đứng lại theo thứ tự cao dần. Mỗi lần thầy bói chọn ra 2 bạn và đo xem ai cao hơn, sau đó thầy sẽ yêu cầu một số bạn trong hàng thay đổi vị trí.

1. Chứng minh rằng nếu thầy bói chỉ gọi 9 cặp bạn ra như vậy thì không thể sắp xếp các bạn theo thứ tự cao dần được.
2. Thầy bói có thể thực hiện việc sắp xếp này nếu gọi 11 cặp bạn ra đo hay không?

**Bài 11.** Cho hai dãy số $$a = (a_1, a_2, \ldots, a_n)$$ và $$b = (b_1, b_2, \ldots, b_n)$$ sắp xếp theo thứ tự tăng dần và tất cả $$2n$$ số này đều đôi một khác nhau. Mục đích của bài toán là tạo nên một dãy số theo thứ tự tăng dần từ $$2n$$ số này bằng cách thực hiện các phép so sánh các cặp số với nhau.

1. Chỉ ra một cách thực hiện bằng $$2n - 1$$ phép so sánh.
2. Chứng minh rằng trong trường hợp $$n = 1, 2, 3, 4$$ thì $$2n - 1$$ là số tối thiểu các phép so sánh cần làm.

Ta hãy cùng phân tích những bài toán trên, đầu tiên là bài toán 9.

Từ điều kiện "không có cách nào chọn hai nhóm ngọc sao cho tổng các khối lượng các viên ngọc trong hai nhóm bằng nhau" ta suy ra khi ta thực hiện cân bất kì thì cân chỉ cho hai giá trị là: "trái nặng hơn phải" — kí hiệu là 0 hoặc "trái nhẹ hơn phải" — kí hiệu là 1. Gọi kết quả của lần cân thứ $$i$$ là $$a_i$$, đặt $$A = (a_1, a_2, \ldots, a_k)$$ là dãy kết quả của $$k$$ lần cân.

1. Với $$k = 4$$ thì có thể có tối đa $$2^4 = 16$$ giá trị của $$A$$ (vì mỗi $$a_i \in \{0, 1\}$$), nhưng ta có đến $$4! = 24$$ bộ sắp xếp 4 quả cân. Theo nguyên lí Dirichlet, tồn tại ít nhất hai bộ sắp xếp 4 quả cân có cùng một bộ giá trị của $$A$$. Từ đây suy ra với 4 lần cân thì không đủ để thỏa mãn đề bài.
2. Kế tiếp ta chỉ ra một cách cân thỏa mãn đề bài với 5 lần cân. Gọi khối lượng bốn viên ngọc lần lượt là $$A, B, C, D$$.
   - **Lần 1.** Cân $$A$$ và $$B$$. Không mất tính tổng quát, giả sử $$A < B$$.
   - **Lần 2.** Cân $$C$$ và $$D$$. Không mất tính tổng quát, giả sử $$C < D$$.
   - **Lần 3.** Cân $$B$$ và $$D$$. Không mất tính tổng quát, giả sử $$B < D$$. Đến đây, ta suy ra $$D = \max\{A, B, C, D\}$$ nên ta sắp xếp cho ba viên ngọc $$A, B, D$$ theo thứ tự tăng dần như sau $$A < B < D$$. Do đó, ta chỉ còn xác định vị trí của $$C$$ trong dãy trên là xong.
   - **Lần 4.** Cân $$C$$ và $$A$$.
   - **Lần 5.** Cân $$C$$ và $$B$$.

   Rõ ràng theo lập luận trên, theo năm lần cân đã trình bày, thì ta chắc chắn sẽ sắp xếp được bốn viên ngọc theo thứ tự tăng dần với số lần cân ít nhất là 5.
3. Phần đầu trình bày tương tự câu 1. Ta cùng tìm một cách với 17 lần cân thỏa mãn đề bài cho 8 viên ngọc $$A_1, A_2, \ldots, A_8$$.
   - **Lần cân 1 đến 5:** Cân 4 viên ngọc $$A_1, A_2, A_3, A_4$$, theo câu 2, ta sắp xếp được dãy giả sử là $$A_1 < A_2 < A_3 < A_4$$.
   - **Lần cân 6 đến 10:** Cân bốn viên ngọc còn lại, tương tự ta có: $$A_5 < A_6 < A_7 < A_8$$.
   - **Lần 11.** Cân $$A_8$$ và $$A_4$$, không mất tính tổng quát, giả sử $$A_4 < A_8$$. Từ đây ta lập được dãy

   $$A_1 < A_2 < A_3 < A_4 < A_8.$$

   Các lần cân còn lại ta cân như sau: Lần lượt ta cân $$A_7$$ với các viên ngọc $$A_4, A_3, A_2, A_1$$ với số lần cân ít nhất đến khi ta sắp xếp được các viên ngọc $$A_1, A_2, A_3, A_4, A_7, A_8$$ theo thứ tự tăng dần (nghĩa là nếu $$A_7 > A_4$$ thì ta dừng lại vì đã sắp xếp được $$A_1 < A_2 < A_3 < A_4 < A_7 < A_8$$, còn nếu $$A_7 < A_4$$ thì ta cân tiếp $$A_7$$ và $$A_3$$, và tiếp tục cứ thế).

   Sau khi đã sắp xếp được $$A_7$$ vào dãy thì ta thực hiện quá trình tương tự với $$A_5$$ và $$A_6$$ (lưu ý là nếu ta đã sắp xếp được viên ngọc $$A_i$$ vào giữa hai viên ngọc $$A_n$$ và $$A_{n+1}$$ thì ta chỉ cần thực hiện những lần cân kế tiếp với viên ngọc $$A_n$$ trở về trước).

   *(Ta có thể ngầm hiểu như sau: Nếu cân $$A_7$$ một lần thì $$A_7 > A_4$$, nếu cân $$A_7$$ hai lần thì $$A_3 < A_7 < A_4, \ldots$$. Nhưng do lưu ý trên, cứ một lần cân của viên ngọc $$A_n$$ tăng lên thì lần cân của $$A_{n-1}$$ giảm xuống ít nhất 1 đơn vị.)*

   Với cách cân và suy luận như trên, ta dễ dàng suy ra số lần cân tối đa là 6 vì mỗi quả phải cân ít nhất một lần và có tối đa một quả cân 4 lần.

   Vậy cách cân như trên gồm tối đa 17 lần cân và theo đó ta có thể sắp xếp 8 quả cân theo thứ tự tăng dần như yêu cầu bài toán.
4. Đây là câu hỏi mang tư tưởng chính của bài viết này, ta sẽ chứng minh bằng nguyên lí quy nạp.

   Với $$n = 1, 2$$ khẳng định đúng.

   Giả sử khẳng định đúng với $$n = k$$, ta chứng minh nó cũng đúng với $$n = k + 1$$. Thật vậy:

   - **Lần 1 đến lần thứ $$(k - 1)2^k + 1$$**, ta cân và sắp xếp được các viên ngọc từ $$1$$ đến $$2^k$$ theo thứ tự tăng dần (theo giả thiết quy nạp):

   $$A_1 < A_2 < \cdots < A_{2^k}.$$

   - **Lần thứ $$(k - 1)2^k + 2$$ đến lần thứ $$2\left[(k - 1)2^k + 1\right]$$**, ta cân và sắp xếp được các viên ngọc từ $$2^k + 1$$ đến $$2^{k+1}$$ theo thứ tự tăng dần:

   $$B_1 < B_2 < \cdots < B_{2^k}.$$

   - **Lần thứ $$2\left[(k - 1)2^k + 1\right] + 1$$** ta cân $$A_{2^k}$$ và $$B_{2^k}$$, không mất tính tổng quát giả sử $$A_{2^k} < B_{2^k}$$.
   - Các lần cân sau ta cân như ý thứ 3, suy luận tương tự ta có số lần cân tối đa mà vẫn thỏa yêu cầu đề bài là $$2\left[(k - 1)2^k + 1\right] + 2^k + 2^k - 1 = k \cdot 2^{k+1} + 1$$ (tại sao?).

   Do đó khẳng định đúng với $$n = k + 1$$ nên theo nguyên lí quy nạp khẳng định đúng với mọi $$n \in \mathbb{N}$$. Từ đây ta có điều phải chứng minh.

Bài toán kết thúc.

Bài toán 10 và 11 xin dành cho các bạn tự luyện tập bởi vì các bài toán này chỉ là một dạng phát biểu khác của bài toán 9.

## 3. Lời kết

Với công cụ đắc lực là phương pháp truy hồi và nguyên lí quy nạp thì nhóm các bài toán ta đưa ra đều được giải quyết trọn vẹn. Đa số chúng ta đều tự đặt câu hỏi khi nào thì ta sử dụng được hai công cụ trên? Rất nhiều bài toán tổ hợp có thể dùng phương pháp truy hồi để giải, truy hồi gợi cho ta những ý tưởng liên kết các suy nghĩ ban đầu đến kết luận xa xôi của bài toán, là mấu nối giữa những trường hợp nhỏ đến những công thức tổng quát cần tìm và cho ta lời giải sáng sủa về ý tưởng rất tự nhiên.

Nhưng không phải lúc nào ta cũng truy hồi vô tội vạ. Với những bài toán đã nêu ở trên thì ta đã thấy rất rõ ràng, truy hồi và quy nạp chỉ là những công cụ đắc lực khi ta có những ý tưởng, những hiểu biết sâu sắc về bản chất bài toán (ở các ví dụ trong chuyên đề, bản chất bài toán là những trạng thái phải đạt được từ đó mới sử dụng được các suy luận cũng như công cụ đã nêu). Nếu như ta lầm tưởng "cứ truy hồi là xong" mà không tư duy, sáng tạo, thì đôi khi gặp những bài toán mới lạ thì ta đành phải chịu thua.

## Tài liệu tham khảo

[1] Bài giảng luyện thi VMO 2013.
[2] Wikipedia – bài toán Tháp Hà Nội.
[3] Thuật toán Frame - Stewart giải bài toán Tháp Hà Nội tổng quát.
[4] Phan Thị Hà Dương, *Bài toán trò chơi và tính số các trường hợp*, Mathclub 4/2012.
[5] Trò chơi "Chú ếch thông minh" trên mạng Internet.
