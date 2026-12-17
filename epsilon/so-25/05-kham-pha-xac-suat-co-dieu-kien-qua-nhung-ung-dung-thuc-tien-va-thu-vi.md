---
layout: epsilon_article
issue_slug: "so-25"
slug: "05-kham-pha-xac-suat-co-dieu-kien-qua-nhung-ung-dung-thuc-tien-va-thu-vi"
section: "Toán học ứng dụng"
title: "Khám phá xác suất có điều kiện qua những ứng dụng thực tiễn và thú vị"
author: "Nguyễn Song Thiên Long, Nguyễn Thái An, Trần Đình Vĩnh Thụy"
pages: "64–74"
year: 2025
lang: vi
permalink: /epsilon/so-25/kham-pha-xac-suat-co-dieu-kien-qua-nhung-ung-dung-thuc-tien-va-thu-vi/
---

*Nguyễn Song Thiên Long, Nguyễn Thái An, Trần Đình Vĩnh Thụy*

## 1. Kiến thức cần nắm

### 1.1. Xác suất có điều kiện

Cho $$A$$ và $$B$$ là hai biến cố bất kỳ. Khi đó, xác suất của biến cố $$B$$ xảy ra với điều kiện biến cố $$A$$ đã xảy ra được gọi là xác suất có điều kiện của $$B$$ theo $$A$$, ký hiệu là $$P(B \mid A)$$. Công thức xác suất có điều kiện được xác định như sau:

$$P(B \mid A) = \frac{P(AB)}{P(A)}, \quad \text{với } P(A) > 0.$$

Trong suy diễn *Bayes*, $$P(B \mid A)$$ còn được gọi là *xác suất hậu nghiệm* (*posterior probability*), tức là cho ta biết xác suất xảy ra biến cố $$B$$ sau khi đã biết điều kiện $$A$$. Rõ ràng, nó trái ngược với *xác suất tiên nghiệm* (*prior probability*), ký hiệu $$P(B)$$, thể hiện ước lượng ban đầu (niềm tin) về xác suất xảy ra của $$B$$ mà không cần quan sát thêm dữ liệu $$A$$, chỉ dựa trên kinh nghiệm có từ trước. Như vậy, nói cách khác, công thức trên giúp cập nhật xác suất tiên nghiệm thành xác suất hậu nghiệm của một biến cố sau khi xem xét thêm thông tin mới.

Xác suất có điều kiện rất quan trọng và phổ biến trong nhiều lĩnh vực, có thể kể đến là học máy (*machine learning*), đặc biệt là các mô hình phân loại (*classification*), khi mục tiêu chính là điều chỉnh mô hình (*model*) để có thể dự đoán nhãn $$Y$$ chính xác dựa trên dữ liệu đầu vào $$X$$. Điều này tương ứng với việc tính xác suất hậu nghiệm $$P(Y \mid X)$$, cho biết khả năng một mẫu thuộc về lớp $$Y$$ sau khi quan sát đặc trưng đầu vào (*feature*) $$X$$.

### 1.2. Định lý Bayes

Đẳng thức sau còn được gọi là định lý *Bayes*, với dạng đầy đủ được phát biểu như sau:

$$P(B \mid A) = \frac{P(B)P(A \mid B)}{P(B)P(A \mid B) + P(\overline{B})P(A \mid \overline{B})},$$

với $$A, B$$ là hai biến cố bất kỳ thỏa mãn $$P(A) > 0$$ và $$0 < P(B) < 1$$.

**Chứng minh.** Theo định nghĩa của xác suất có điều kiện, với $$P(B) > 0$$, ta luôn có $$P(AB) = P(BA) = P(B)P(A \mid B)$$. Ta chỉ cần chứng minh

$$P(A) = P(B)P(A \mid B) + P(\overline{B})P(A \mid \overline{B}).$$

Rõ ràng, $$AB$$ và $$A\overline{B}$$ là hai biến cố xung khắc, nên theo quy tắc cộng:

$$P(A) = P(AB) + P(A\overline{B}) = P(B)P(A \mid B) + P(\overline{B})P(A \mid \overline{B}),$$

với $$P(B) > 0$$ và $$P(\overline{B}) > 0$$, tức là $$0 < P(B) < 1$$. Phép chứng minh được hoàn tất. $$\square$$

**Chú ý.** Dễ thấy $$P(A)P(B \mid A) = P(AB) = P(B)P(A \mid B)$$.

**Bình luận.** Chúng ta có một số quan sát về xác suất có điều kiện và định lý *Bayes* như sau:

- Với mọi biến cố $$A$$ và $$B$$, trong đó $$P(A) > 0$$, ta có:
  $$P(\overline{B} \mid A) = 1 - P(B \mid A).$$
- Với $$A$$ và $$B$$ là hai biến cố độc lập, trong đó $$0 < P(A) < 1$$ thì ta có:
  $$P(B \mid A) = P(B \mid \overline{A}) = P(B).$$
  Từ đẳng thức này, ta thấy khi $$A$$ và $$B$$ độc lập thì việc biến cố $$A$$ xảy ra hay không xảy ra không làm ảnh hưởng đến xác suất của biến cố $$B$$.
- *(Mở rộng định lý Bayes)* Giả sử tập hợp các *giả thuyết khả dĩ* $$\{H_1, H_2, \dots, H_n\}$$ tạo thành một phân hoạch của không gian mẫu, tức là $$\sum_j P(H_j) = 1$$. Khi đó, xác suất hậu nghiệm của giả thuyết $$H_i$$ khi quan sát biến cố $$A$$ được tính theo công thức:
  $$P(H_i \mid A) = \frac{P(A \mid H_i)P(H_i)}{\sum_j P(A \mid H_j)P(H_j)}, \quad \text{với } P(A) > 0.$$
  Các xác suất hậu nghiệm $$P(H_i \mid A)$$ tạo thành một *phân phối xác suất* trên các giả thuyết $$H_i$$, trong đó tổng xác suất của toàn bộ phân phối này bằng $$1$$, hay $$\sum_i P(H_i \mid A) = 1$$. Trong đẳng thức này, $$\sum_j P(A \mid H_j)P(H_j)$$ còn được gọi là *xác suất toàn phần* của $$A$$.

## 2. Một số ứng dụng thú vị

**Vấn đề 1 (Urn Problem).** Có hai hộp đựng các viên bi cùng kích thước và khối lượng. Hộp thứ nhất chứa $$5$$ viên bi đỏ và $$5$$ viên bi xanh, hộp thứ hai chứa $$6$$ viên bi đỏ và $$4$$ viên bi xanh. Lấy ngẫu nhiên một viên bi từ hộp thứ nhất chuyển sang hộp thứ hai, sau đó lấy ngẫu nhiên một viên bi từ hộp thứ hai. Giả sử viên bi được lấy ra từ hộp thứ hai là bi đỏ, tính xác suất viên bi lấy ở hộp thứ hai đó cũng chính là viên bi lấy ở hộp thứ nhất ở lần lấy đầu.

**Lời giải.** Gọi $$A$$ là biến cố "Viên bi lấy được ở hộp thứ nhất là bi đỏ", khi đó $$\overline{A}$$ là biến cố "Viên bi lấy được ở hộp thứ nhất là bi xanh". Gọi $$B$$ là biến cố "Viên bi lấy được ở hộp thứ hai là bi đỏ", khi đó $$\overline{B}$$ là biến cố "Viên bi lấy được ở hộp thứ hai là bi xanh".

Trước tiên, ta có $$P(A) = 5/10 = 1/2$$, suy ra $$P(\overline{A}) = 1 - 1/2 = 1/2$$.

- Nếu ở lần thứ nhất ta bốc được bi đỏ rồi chuyển sang hộp thứ hai, khi đó hộp thứ hai sẽ có $$7$$ viên bi đỏ và $$4$$ viên bi xanh. Do đó $$P(B \mid A) = \frac{7}{7+4} = \frac{7}{11}$$.
- Nếu ở lần thứ nhất ta bốc được bi xanh rồi chuyển sang hộp thứ hai, khi đó hộp thứ hai sẽ có $$6$$ viên bi đỏ và $$5$$ viên bi xanh. Do đó $$P(B \mid \overline{A}) = \frac{6}{6+5} = \frac{6}{11}$$.

Theo *Bayes*, xác suất của biến cố "Bốc được bi đỏ ở lần thứ nhất nếu lần thứ hai bốc được bi đỏ" là:

$$P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B \mid A)P(A) + P(B \mid \overline{A})P(\overline{A})} = \frac{\frac{7}{11} \cdot \frac{1}{2}}{\frac{7}{11} \cdot \frac{1}{2} + \frac{6}{11} \cdot \frac{1}{2}} = \frac{7}{13}.$$

Khi đó xác suất để bốc được chính viên bi đỏ lấy ở hộp thứ nhất trong hộp thứ hai sẽ bằng:

$$\frac{P(A \mid B)}{\text{số bi đỏ có ở hộp thứ hai} + 1} = \frac{7/13}{7} = \frac{1}{13}.$$

Vậy xác suất cần tìm là $$1/13$$.

---

**Vấn đề 2 (Kahneman & Tversky).** Một loại dịch bệnh (hiếm) có $$1\%$$ số người mắc phải, các nhà khoa học tìm ra một phương pháp xét nghiệm để chẩn đoán căn bệnh này. Tuy vậy loại xét nghiệm này có sai số: đối với những người mắc bệnh, xét nghiệm có độ chính xác là $$95\%$$; đối với những người không mắc bệnh, độ chính xác là $$90\%$$. Nếu một người đi xét nghiệm có kết quả là dương tính, thì khả năng thực sự mắc bệnh của người đó là bao nhiêu?

**Lời giải.** Gọi $$A$$ là biến cố "Người xét nghiệm là bị bệnh". Vậy $$P(A) = 1\%$$, $$P(\overline{A}) = 99\%$$. Gọi $$B$$ là biến cố "Kết quả xét nghiệm là dương tính", $$\overline{B}$$ là biến cố "Kết quả xét nghiệm là âm tính". Ta cần tìm $$P(A \mid B)$$.

Từ giả thiết đề bài ta có $$P(B \mid A) = 95\%$$ hay $$P(AB) = 1\% \cdot 95\%$$. Lại có $$P(\overline{B} \mid \overline{A}) = 90\% \Rightarrow P(B \mid \overline{A}) = 10\%$$, hay $$P(\overline{A}B) = 99\% \cdot 10\%$$. Do đó:

$$P(A \mid B) = \frac{P(AB)}{P(B)} = \frac{P(AB)}{P(BA) + P(B\overline{A})} = \frac{0{,}95\%}{0{,}95\% + 9{,}9\%} \approx 8{,}76\%.$$

**Bình luận.** Với những căn bệnh hiếm gặp, xét nghiệm cần có độ chính xác cực kỳ lớn để có thể chắc chắn người xét nghiệm cho kết quả dương tính thực sự bị bệnh; có thể xét nghiệm nhiều lần hoặc dùng nhiều loại xét nghiệm khác nhau.

---

**Vấn đề 3 (Monty Hall).** Giả sử bạn là thí sinh tham dự một chương trình với phần thưởng thắng cuộc là một chiếc xe hơi. Trước mặt bạn là $$3$$ ô cửa: sau $$3$$ ô cửa này có $$2$$ cửa là con dê, cửa còn lại là chiếc xe hơi giá trị. Ban đầu bạn chọn $$1$$ ô cửa bất kỳ trong $$3$$ ô cửa và *Monty* sẽ mở cho bạn $$1$$ ô cửa, trong $$2$$ ô cửa không được chọn, chứa con dê. *Monty* cho bạn cơ hội để đổi sự lựa chọn sang ô cửa còn lại. Liệu việc đổi sang ô cửa còn lại có tăng xác suất bạn nhận được chiếc xe hơi?

**Cách 1.** Đánh số $$3$$ ô cửa theo thứ tự $$1, 2, 3$$. Không mất tính tổng quát, giả sử bạn chọn ô cửa số $$1$$. Ký hiệu ô cửa chứa chiếc xe là $$X$$, ô cửa chứa con dê là $$D$$.

- $$X, D, D$$: *Monty* sẽ mở ô cửa số $$2$$ hoặc số $$3$$. Nếu bạn đổi, bạn được con dê; nếu bạn không đổi, bạn được chiếc xe.
- $$D, X, D$$: *Monty* sẽ mở ô cửa số $$3$$. Nếu bạn đổi, bạn được chiếc xe; nếu bạn không đổi, bạn được con dê.
- $$D, D, X$$: *Monty* sẽ mở ô cửa số $$2$$. Nếu bạn đổi, bạn được chiếc xe; nếu bạn không đổi, bạn được con dê.

Ta thấy rằng xác suất bạn nhận được chiếc xe nếu giữ nguyên sự lựa chọn ban đầu là $$1/3$$, còn nếu đổi thì xác suất tăng lên $$2/3$$.

**Cách 2.** Giả sử bạn chọn ô cửa số $$1$$, và *Monty* mở ô cửa số $$2$$. Gọi $$X$$ là biến cố "Chiếc xe ở ô cửa số 1", $$Y$$ là biến cố "*Monty* mở ô cửa số 2". Ta có $$P(X) = 1/3$$, $$P(Y) = 1/2$$, và $$P(Y \mid X) = 1/2 \Rightarrow P(XY) = 1/6$$. Do đó:

$$P(X \mid Y) = \frac{P(XY)}{P(Y)} = \frac{1/6}{1/2} = \frac{1}{3}, \qquad P(\overline{X} \mid Y) = 1 - P(X \mid Y) = \frac{2}{3}.$$

Ta có thể kiểm chứng bằng chương trình *Python* mô phỏng như sau:

```python
import random

def MontyHall(N):
    OriginalChance = 0
    ChangeMindChance = 0
    for _ in range(N):
        PrizeDoor = random.randint(1, 3)
        ChooseDoor = random.randint(1, 3)
        while True:
            OpenDoor = random.randint(1, 3)
            if (OpenDoor != PrizeDoor) and (OpenDoor != ChooseDoor):
                break
        while True:
            ChangeMind = random.randint(1, 3)
            if (ChangeMind != OpenDoor) and (ChangeMind != ChooseDoor):
                break
        if ChooseDoor == PrizeDoor:
            OriginalChance += 1
        if ChangeMind == PrizeDoor:
            ChangeMindChance += 1
    print(f"Xác suất thắng nếu đổi cửa: {round(ChangeMindChance / N, 2)}")
    print(f"Xác suất thắng nếu giữ nguyên cửa: {round(OriginalChance / N, 2)}")

MontyHall(10000)
```

Trong $$3$$ lần chạy với $$N = 10000$$, kết quả thu được lần lượt là `[0.67, 0.33]`, `[0.66, 0.34]`, `[0.67, 0.33]`, xấp xỉ $$2/3$$ và $$1/3$$.

**Mở rộng.** Có $$n$$ ô cửa ($$n \ge 3$$), nếu bạn chọn trước $$1$$ ô bất kỳ, *Monty* loại cho bạn $$n - 2$$ ô cửa chứa con dê trong $$n - 1$$ ô cửa còn lại, thì việc đổi ô cửa đã chọn ban đầu sẽ giúp bạn tăng xác suất trúng xe lên $$n - 1$$ lần.

---

**Vấn đề 4 (Murder trial of O. J. Simpson).** Theo thống kê, có $$5000$$ vụ giết phụ nữ ở Mỹ năm 1994, trong đó $$1500$$ vụ là do chồng. *O. J. Simpson* bị cáo buộc giết vợ (*Nicole Simpson*) và bạn của cô (*Ron Goldman*). Luật sư bào chữa *Alan Dershowitz* lập luận: *"Chỉ 1 trên 1000 người chồng bạo hành sẽ giết vợ mình"*, nên xác suất *Simpson* phạm tội chỉ là $$1/1000$$. Qua điều tra, cảnh sát thu thập được các chứng cứ:
1. *Simpson* có lịch sử bạo hành đối với *Nicole*.
2. Găng tay dính máu được tìm thấy tại nhà *Simpson* khớp với hiện trường vụ án.
3. Máu trong xe và nhà *Simpson* khớp với máu tại hiện trường.

Câu hỏi đặt ra là: *"Lập luận của Dershowitz có hợp lý không?"*

**Lời giải.** Gọi các biến cố $$G, B, M$$ lần lượt là "Người chồng đã giết vợ", "Người chồng có lịch sử bạo hành", và "Vợ đã bị giết". *Dershowitz* chỉ tập trung vào $$P(G \mid B) = 1/1000$$, nhưng rõ ràng cần nhấn mạnh đến điều kiện $$M$$, tức xác suất $$P(G \mid BM)$$.

Ta có $$P(G \mid B) = 1/1000$$, suy ra $$P(\overline{G} \mid B) = 999/1000$$. Nếu chồng thực sự giết vợ thì $$P(M \mid GB) = 1$$. Với tổng dân số phụ nữ Mỹ khoảng $$100$$ triệu người và $$3500$$ vụ phụ nữ bị giết không phải do chồng:

$$P(M \mid \overline{G}B) = \frac{3500}{100000000} = \frac{7}{200000}.$$

Khi đó, ta có:

$$P(G \mid BM) = \frac{P(MGB)}{P(MB)} = \frac{P(M \mid GB)P(G \mid B)}{P(M \mid BG)P(G \mid B) + P(M \mid B\overline{G})P(\overline{G} \mid B)} = \frac{1 \cdot \frac{1}{1000}}{1 \cdot \frac{1}{1000} + \frac{7}{200000} \cdot \frac{999}{1000}} \approx 96{,}62\%.$$

Từ đây ta kết luận được rằng, xác suất người chồng phạm tội với điều kiện đã biết (vợ bị giết và người chồng có lịch sử bạo hành) là khoảng $$96{,}62\%$$. Lập luận của luật sư bào chữa là không hợp lý vì đã bỏ qua thông tin quan trọng rằng vụ giết người đã xảy ra.

---

**Vấn đề 5 (Spam Filtering).** Giả sử ta có một mô hình phân loại email thành thư rác (*spam*) và thư hợp lệ (*ham*) dựa trên hai yếu tố:
- Email có chứa từ "khuyến mãi" hay không?
- Người gửi có phải người lạ hay không?

Tập dữ liệu huấn luyện:

| ID | Nội dung | Người gửi lạ? | Nhãn |
| :---: | :--- | :---: | :---: |
| 1 | "Giảm giá khuyến mãi" | Có | Spam |
| 2 | "Ưu đãi đặc biệt hôm nay" | Không | Spam |
| 3 | "Hội thảo khoa học miễn phí" | Có | Ham |
| 4 | "Mua ngay kẻo lỡ" | Có | Spam |
| 5 | "Bài báo khoa học mới nhất" | Không | Ham |
| 6 | "Cập nhật nghiên cứu" | Không | Ham |

Giả sử người dùng nhận được một email mới có chứa từ "khuyến mãi" và được gửi từ người quen. Mô hình sẽ dự đoán email thuộc loại nào?

**Lời giải.** Ta có hai lớp $$C_1 = \text{Spam}$$ và $$C_2 = \text{Ham}$$. Gọi $$X$$ là đặc trưng của email mới, với $$x_1 = \text{Có}$$ (chứa từ "khuyến mãi") và $$x_2 = \text{Không}$$ (người gửi không lạ).

Theo *Bayes*, $$P(C_i \mid X) = \frac{P(X \mid C_i)P(C_i)}{P(X)}$$ với $$i = 1, 2$$. Vì $$P(X) = \text{const}$$, ta chỉ cần tính $$P(X \mid C_i)P(C_i)$$. Ta có xác suất tiên nghiệm $$P(C_1) = P(\text{Spam}) = \frac{3}{6}$$, $$P(C_2) = P(\text{Ham}) = \frac{3}{6}$$.

Giả sử $$x_1$$ và $$x_2$$ độc lập có điều kiện với nhau:

$$P(x_1 = \text{Có} \mid \text{Spam}) = \frac{1}{3}, \quad P(x_2 = \text{Không} \mid \text{Spam}) = \frac{1}{3},$$

$$P(x_1 = \text{Có} \mid \text{Ham}) = 0, \quad P(x_2 = \text{Không} \mid \text{Ham}) = \frac{2}{3}.$$

Khi đó:

$$P(X \mid C_1)P(C_1) = \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{2} = \frac{1}{18}, \qquad P(X \mid C_2)P(C_2) = 0 \cdot \frac{2}{3} \cdot \frac{1}{2} = 0.$$

Vậy hệ thống dự đoán email mới nhận được là thư rác.

**Mô hình Naïve Bayes.** Giả sử ta có tập hợp các lớp $$C_1, C_2, \dots, C_n$$ và dữ liệu đầu vào $$X = (x_1, x_2, \dots, x_n)$$. Giả định các đặc trưng độc lập với nhau khi đã biết lớp $$C_i$$ dẫn đến:

$$P(C_i \mid x_1, x_2, \dots, x_n) \propto P(C_i)\prod_j P(x_j \mid C_i).$$

Công thức này giúp giảm đáng kể độ phức tạp tính toán (độ phức tạp suy luận chỉ ở mức $$O(1)$$) và cho phép cập nhật mô hình nhanh chóng khi có dữ liệu mới.

## Tài liệu tham khảo

1. Đoàn Quỳnh (chủ biên), *Tài liệu chuyên Toán Đại số và Giải tích 11*, NXB Giáo dục Việt Nam, 2019.
2. K. H. Rosen, *Discrete Mathematics and Its Applications* (7th edition), McGraw-Hill, 2012.
3. Quản Thành Thơ, *Mạng nơ-ron nhân tạo: từ hồi quy đến học sâu*, NXB Đại học Quốc gia TP Hồ Chí Minh, 2023.
