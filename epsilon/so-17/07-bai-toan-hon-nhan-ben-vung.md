---
layout: epsilon_article
issue_slug: "so-17"
slug: "07-bai-toan-hon-nhan-ben-vung"
section: "Toán học ứng dụng"
title: "Bài toán hôn nhân bền vững"
author: "Lương Văn Khải, Võ Thành Đạt"
pages: "62–75"
year: 2020
lang: vi
permalink: /epsilon/so-17/bai-toan-hon-nhan-ben-vung/
---

*Lương Văn Khải – Võ Thành Đạt*
*(SV trường ĐH Khoa học Tự nhiên TP.HCM)*

### 1. Giới thiệu bài toán

#### 1.1. Bài toán hôn nhân bền vững là gì?

Trong toán học và khoa học máy tính, bài toán hôn nhân bền vững (SMP) yêu cầu tìm một cặp ghép bền vững giữa các phần tử của hai tập hợp theo thứ tự ưu tiên của mỗi phần tử. Một cặp ghép là một ánh xạ từ các phần tử của tập hợp này tới các phần tử của tập hợp kia. Một cặp ghép là bền vững nếu hai điều kiện sau không đồng thời xảy ra:

Một phần tử $$A$$ của tập hợp thứ nhất thích phần tử $$B$$ của tập hợp thứ hai hơn phần tử được ghép với $$A$$, và $$B$$ cũng thích $$A$$ hơn phần tử được ghép với $$B$$. Nói cách khác, một tổ hợp ghép là bền vững nếu không tồn tại cặp $$(A, B)$$ trong đó cả $$A$$ và $$B$$ đều thích phần tử kia hơn phần tử được ghép với chúng.

Bài toán "hôn nhân bền vững" có thể được phát biểu đơn giản như sau:

> Hãy tìm cách ghép cặp vợ–chồng cho $$n$$ chàng trai và $$m$$ cô gái sao cho các cuộc hôn nhân này là "bền vững". Tức là không được tồn tại hai cặp mà người chồng bên cặp này lại thích người vợ bên cặp kia hơn vợ mình, đồng thời người vợ bên cặp kia cũng thích người chồng bên cặp này hơn chồng mình, khi đó hai người này sẽ ngoại tình.

#### 1.2. Lịch sử hình thành và phát triển

Năm 1960, hai nhà toán học người Mỹ là Lloyd Stowell Shapley[^1] và David Gale[^2] quan sát thực tiễn và nhận thấy rất nhiều hoạt động liên quan đến việc ghép đôi, tạo mối quan hệ, ví dụ như gặp gỡ kí kết hợp đồng giữa người mua và người bán hay tuyển sinh, v.v...

[^1]: Lloyd Stowell Shapley (2/6/1923 – 12/3/2016) là một nhà toán học và kinh tế học người Mỹ. Ông là Giáo sư danh dự tại đại học California, Los Angeles. Ông đã đóng góp vào các lĩnh vực kinh tế toán học và đặc biệt là lý thuyết trò chơi. Năm 2012, ông được giải Nobel kinh tế cùng Alvin Elliot Roth.
[^2]: David Gale (13/12/1921 – 7/3/2008) là một nhà toán học và kinh tế học người Mỹ. Ông là giáo sư danh dự tại Đại học California, Berkeley. Ông đã đóng góp cho các lĩnh vực kinh tế toán học, lý thuyết trò chơi và phân tích lồi.

Để giải quyết các vấn đề này, họ tìm ra thuật toán DAA (Deferred Acceptance Algorithm) hay còn gọi là thuật toán chấp nhận trì hoãn và công bố vào năm 1962 trong bài báo mang tên *"Tuyển sinh đại học và sự ổn định của hôn nhân (College Admissions and the Stability of Marriage)"*.

Đến những năm 1980, khi nghiên cứu về sự tắc nghẽn của việc phân bổ lao động của một số thị trường tại Mỹ, Alvin Eliot Roth[^3] đã nhận thấy sự tương đồng của những thị trường này với mô hình toán học đã được D. Gale và L. Shapley nghiên cứu trước đó, ông nghiên cứu và thiết kế lại những thị trường này dựa trên thuật toán DAA.

[^3]: Alvin Eliot Roth là một nhà kinh tế Mỹ, hiện là giáo sư thỉnh giảng tại đại học Stanford cũng như giáo sư George Gund về kinh tế và quản trị kinh doanh tại trường kinh doanh Harvard. Ông đã có các đóng góp đáng kể trong lĩnh vực lý thuyết trò chơi, thiết kế thị trường và kinh tế học thực nghiệm. Năm 2012, ông được giải Nobel kinh tế cùng Lloyd Stowell Shapley.

Năm 2012, Alvin E. Roth và Lloyd S. Shapley được trao giải Nobel Kinh tế cho những cống hiến về *"Lý thuyết phân phối ổn định và thực tiễn về tạo lập thị trường"* (The theory of stable allocations and the practice of market design).

Ngày nay, bài toán hôn nhân bền vững có rất nhiều ứng dụng trong cuộc sống (y tế, giáo dục,...). Trong phần cuối, chúng ta sẽ nói về ứng dụng của bài toán hôn nhân bền vững trong cách xét tuyển vào đại học ở Việt Nam nói riêng và trên thế giới nói chung.

### 2. Tìm hiểu bài toán

#### 2.1. Cơ sở lý thuyết

##### 2.1.1. Một số khái niệm

**Định nghĩa 1.** Một cách ghép cặp giữa các chàng trai và các cô gái được gọi là *không bền vững* nếu có hai cặp vợ chồng $$(B_1, G_1)$$ và $$(B_2, G_2)$$ sao cho chàng trai $$B_1$$ thích cô gái $$G_2$$ hơn cô vợ $$G_1$$ của mình, đồng thời cô gái $$G_2$$ cũng thích chàng trai $$B_1$$ hơn anh chồng $$B_2$$ của mình.

**Định nghĩa 2.** Một cách ghép cặp bền vững được gọi *tối ưu* nếu mỗi chàng trai đều lấy được người vợ ưng ý hơn so với bất kì một cách phân bố bền vững nào khác.

##### 2.1.2. Các vấn đề đặt ra

**Vấn đề 1 (Marriage problem).** Có tồn tại hay không cách ghép cặp cho $$n$$ chàng trai với $$n$$ cô gái sao cho ai cũng lấy được người mình có cảm tình (một người có thể có cảm tình với nhiều người khác giới)? Nếu tồn tại thì chỉ ra cách ghép.

*Lời giải.* Câu trả lời là có. Vấn đề này đã được giải bởi nhà Toán học Philip Hall vào năm 1935. Ông đã tìm ra điều kiện cần và đủ để tồn tại một cách ghép thỏa mãn yêu cầu, đó cũng chính là nội dung của "định lý hôn nhân" (Hall's marriage theorem). Xem [8].

**Vấn đề 2 (Stable Marriage Theorem).** Có thể ghép cặp để cho các cuộc hôn nhân này bền vững hay không?

*Lời giải.* Vấn đề này được giải quyết bằng thuật toán DAA, được trình bày ở phần tiếp theo.

![Hai cặp hôn nhân không bền vững](/public/epsilon/so-17/figures/fig07-1.svg)

#### 2.2. Thuật toán

**Định lý 1.** *Nếu số chàng trai bằng số cô gái thì luôn tồn tại một cách ghép cặp vợ–chồng cho họ sao cho các cuộc hôn nhân này là bền vững.*

*Chứng minh.* D. Gale và L. Shapley đã chứng minh định lý này bằng cách đưa thuật toán DAA. Thuật toán này có thể được mô tả bởi vòng lặp sau:

- **Bước 1:** Các chàng trai và cả các cô gái cùng lên một danh sách sắp thứ tự các cô gái và các chàng trai mà mình muốn lấy (theo thứ tự thích nhất, thích nhì, thích ba,...).
- **Bước 2:** Lần lượt các chàng trai sẽ cầu hôn các cô gái đứng đầu trong danh sách của mình. Cô gái nào nhận được nhiều lời cầu hôn thì sẽ chọn người mà mình thích nhất (dựa theo danh sách của mình).
  - Nếu người được chọn là người đứng đầu trong danh sách thì cô gái sẽ kết hôn với người này và từ chối mọi lời cầu hôn khác ở những lượt tiếp theo.
  - Còn nếu như không phải thì cô gái sẽ tìm cách "trì hoãn" bằng việc tạm nhận lời, coi như mình đang có một "hôn phu tạm thời" và chờ đợi lời cầu hôn từ một người có thứ hạng cao hơn. Nếu người này xuất hiện và cầu hôn cô gái (ở những lượt sau) thì dĩ nhiên cô ấy sẽ chia tay người "hôn phu tạm thời" của mình mà chọn người này.
- **Bước 3:** Các chàng trai sẽ xóa tên cô gái đã từ chối mình hoặc đã chia tay với mình khỏi danh sách.
- **Bước 4:** Lặp lại bước 2.

Vòng lặp sẽ kết thúc khi không còn chàng trai nào phải đi cầu hôn nữa. Khi đó cô gái nào chưa kết hôn thì sẽ kết hôn với người "hôn phu tạm thời" hiện tại của mình. $$\square$$

![Một cách ghép cặp hôn nhân bền vững](/public/epsilon/so-17/figures/fig07-2.svg)

**Nhận xét.**

1. *Thuật toán DAA thực hiện hữu hạn vòng lặp.*
   *Chứng minh.* Ở mỗi lượt, một chàng trai chỉ được cầu hôn với một cô gái, nếu cô gái đó từ chối hoặc chia tay với anh ta thì anh ta không được cầu hôn lại mà phải cầu hôn cô gái khác ở lượt sau, do đó số vòng lặp sẽ không thể vượt quá $$n^2$$. $$\square$$

2. *Sau khi thuật toán kết thúc, mọi người đều được kết hôn (không còn ai độc thân).*
   *Chứng minh.* Điều này dễ dàng thấy được do:
   - Sau khi thuật toán kết thúc, các chàng trai không còn phải đi cầu hôn nữa, tức là anh nào cũng đã được làm chồng hoặc "hôn phu tạm thời".
   - Mỗi cô gái đều đã nhận được ít nhất một lời cầu hôn vì không có cô gái nào có 2 chồng hoặc 2 "hôn phu tạm thời" cả.
   Tóm lại là các cô gái đều đã được ngỏ lời và các chàng trai đều đã được nhận lời nên mọi người đều được kết hôn. $$\square$$

3. *Bằng việc thực hiện thuật toán như trên, các cuộc hôn nhân được thiết lập là bền vững.*
   *Chứng minh.* Giả sử tồn tại hai cặp vợ chồng $$(B_1, G_1)$$ và $$(B_2, G_2)$$ mà $$B_1$$ thích $$G_2$$ hơn cô vợ $$G_1$$ của mình, đồng thời $$G_2$$ cũng thích $$B_1$$ hơn anh chồng $$B_2$$ của mình. Khi đó rõ ràng $$B_1$$ phải cầu hôn $$G_2$$ trước $$G_1$$. Xét tại thời điểm $$B_1$$ cầu hôn $$G_2$$:
   - Nếu trước đó $$B_2$$ đã cầu hôn và hiện đang là "hôn phu tạm thời" của $$G_2$$ thì lúc này $$G_2$$ sẽ chia tay $$B_2$$ và chấp nhận $$B_1$$ vì $$G_2$$ thích $$B_1$$ hơn.
   - Nếu $$B_2$$ cầu hôn $$G_2$$ sau $$B_1$$ thì chắc chắn $$B_2$$ sẽ bị từ chối ngay vì $$G_2$$ thích $$B_1$$ hơn $$B_2$$.
   Khi đó, $$B_2$$ luôn luôn bị từ chối và chắc chắn không thể nào là chồng của $$G_2$$ được, mâu thuẫn. $$\square$$

4. Thuật toán DAA vẫn có thể áp dụng trong trường hợp số chàng trai không bằng số cô gái. Cụ thể:
   - Nếu $$n < m$$ thì thuật toán sẽ dừng khi $$n$$ cô gái được cầu hôn.
   - Nếu $$m < n$$ thì thuật toán sẽ dừng khi mỗi chàng trai rơi vào một trong hai trạng thái sau: là hôn phu tạm thời của một cô gái nào đó, hoặc bị tất cả các cô gái từ chối.

5. Nếu các cô gái đi cầu hôn các chàng trai thì cũng có thể áp dụng thuật toán DAA để cho ra một cách ghép cặp bền vững. Hai cách ghép cặp đối với hai trường hợp có thể sẽ khác nhau. Ngoài ra, bên nào là bên cầu hôn thì kết quả của thuật toán sẽ tối ưu đối với bên đó.

#### 2.3. Tính tối ưu

**Định lý 2.** *Trong các cách ghép cặp bền vững, kết quả của thuật toán DAA là tối ưu nhất, tức là các chàng trai sẽ lấy được người vợ mà mình ưng ý nhất, so với các cách ghép bền vững khác.*

*Chứng minh.* Xét tất cả các cách ghép cặp bền vững. Đối với mỗi chàng trai, gọi *vùng khả thi* là tập hợp tất cả các cô gái mà anh ta có thể cưới trong các cách ghép đôi bền vững. Định nghĩa tương tự với các cô gái. Ta sẽ chứng minh bằng phản chứng.

Gọi $$B$$ là chàng trai đầu tiên bị cô gái $$G$$ mà anh ta thích nhất trong vùng khả thi của mình từ chối. Điều này chứng tỏ $$G$$ đã có hôn phu tạm thời là $$B'$$ và $$G$$ thích $$B'$$ hơn $$B$$. Gọi $$G'$$ là cô gái mà $$B'$$ thích nhất trong vùng khả thi của mình.

- **TH1:** $$G$$ khác $$G'$$.
  Xét trong danh sách (lập ở bước 1 của thuật toán) của $$B'$$, ta thấy $$G$$ phải có thứ hạng cao hơn $$G'$$, nếu không thì $$B'$$ phải cầu hôn $$G'$$ trước $$G$$ và bị từ chối, tức là $$B'$$ sẽ bị người thích nhất trong vùng khả thi của mình từ chối. Điều này vô lý do sự kiện $$B'$$ bị $$G'$$ từ chối xảy ra trước sự kiện $$B$$ bị $$G$$ từ chối, hay $$B$$ không phải là chàng trai đầu tiên bị từ chối bởi người mình thích nhất trong vùng khả thi của mình (trình tự cụ thể: $$B'$$ cầu hôn $$G'$$ và bị từ chối, tiếp theo $$B'$$ cầu hôn $$G$$, được $$G$$ cho làm hôn phu tạm thời, sau đó $$B$$ mới cầu hôn $$G$$ và bị $$G$$ từ chối). Tóm lại, trong danh sách của $$B'$$ thì $$G$$ có thứ hạng cao hơn $$G'$$.
  Mặt khác, ta xét một cách ghép cặp bền vững mà ở đó $$B$$ và $$G$$ kết hôn với nhau, còn $$B'$$ sẽ kết hôn với cô gái $$G''$$ nào đó. Tuy nhiên $$B'$$ lại thích $$G$$ hơn $$G''$$ và $$G$$ cũng thích $$B'$$ hơn $$B$$ nên mâu thuẫn với tính bền vững.
- **TH2:** $$G$$ chính là $$G'$$. Tương tự TH1. $$\square$$

**Nhận xét.**

1. *Các cô gái sẽ lấy chàng trai có thứ hạng thấp nhất trong vùng khả thi của mình. Như vậy, bên cầu hôn sẽ được lợi hơn bên được cầu hôn.*
   *Chứng minh.* Giả sử tồn tại cô gái $$G$$ nào đó kết hôn với chàng trai $$B$$ không phải là chàng trai xếp cuối vùng khả thi của cô ta. Theo định lý 2, ta có $$G$$ chính là cô gái đứng đầu vùng khả thi của $$B$$. Xét cách ghép cặp bền vững mà $$G$$ kết hôn với $$B'$$ là chàng trai xếp cuối vùng khả thi của cô ta. Khi đó ta thấy $$G$$ thích $$B$$ hơn $$B'$$, trong khi $$B$$ phải kết hôn với cô gái có xếp hạng thấp hơn $$G$$, mâu thuẫn với tính bền vững. $$\square$$

2. *Nếu chỉ có một cách ghép cặp bền vững duy nhất thì tính tối ưu của các chàng trai và các cô gái là như nhau.*
   *Chứng minh.* Vì vùng khả thi của mỗi người lúc này chỉ có một người. $$\square$$

#### 2.4. Mô hình và Code

##### 2.4.1. Mô hình

- **INPUT:**
  - Tập các chàng trai $$B = \{b_1, b_2, \dots, b_n\}$$
  - Tập các cô gái $$G = \{g_1, g_2, \dots, g_n\}$$
  - Danh sách xếp hạng yêu thích của mỗi người, trong đó gọi $$P_{b_i}(g_j)$$ ($$P_{g_i}(b_j)$$) là thứ hạng mà bạn nam (nữ) thứ $$i$$ đánh giá bạn nữ (nam) thứ $$j$$ trong danh sách xếp hạng yêu thích của mình.
- **OUTPUT:** Tập hôn nhân bền vững $$S \subset B \times G$$
  - $$\lvert S \rvert = n$$
  - $$\forall b \in B, \exists! g \in G, (b, g) \in S$$
  - $$\forall g \in G, \exists! b \in B, (b, g) \in S$$
  - $$\neg\exists (b, g) \notin S : ((b, g') \in S) \land ((b', g) \in S) \land (P_b(g) < P_b(g')) \land (P_g(b) < P_g(b'))$$

##### 2.4.2. Code (Python)

```python
def deferred_acceptance_algorithm(man_pref, woman_pref, n):
    """
    Thuật toán chấp nhận trì hoãn (Gale-Shapley Algorithm)
    # LƯU Ý: thuật toán cài đặt ở mã nguồn này đánh index từ 0
    """
    fall_in_love = [-1] * n
    free_man = list(range(n))

    ranking = [[0] * n for i in range(n)]
    for i in range(n):
        for j in range(n):
            ranking[i][woman_pref[i][j]] = j

    while free_man:
        m = free_man[0]
        w = man_pref[m].pop(0)

        if fall_in_love[w] == -1:
            fall_in_love[w] = m
            free_man.pop(0)
        else:
            if ranking[w][m] < ranking[w][fall_in_love[w]]:
                free_man.pop(0)
                free_man.append(fall_in_love[w])
                fall_in_love[w] = m

    stable_marriage = [(fall_in_love[i], i) for i in range(n)]
    return stable_marriage

# Chạy thử code
n = 4
man_pref = [[1,0,2,3],
            [3,0,1,2],
            [0,2,1,3],
            [1,2,0,3]]
woman_pref = [[0,2,1,3],
              [2,3,0,1],
              [3,1,2,0],
              [2,1,0,3]]
result = deferred_acceptance_algorithm(man_pref, woman_pref, n)
print(result)
# Kết quả: [(0, 0), (3, 1), (2, 2), (1, 3)]
```

### 3. Ứng dụng

Thuật toán DAA có nhiều ứng dụng trong thực tế:

- **Y tế:** phân phối nội tạng được hiến tặng đến các bệnh nhân để đảm bảo tương đối tính công bằng và mang lại lợi ích nhiều nhất có thể (trao đổi thận của thân nhân ở Hoa Kì).
- **Công việc:** Phân công các tân bác sĩ đến các bệnh viện (Chương trình quốc gia về phân bổ bác sĩ nội trú Hoa Kì NRMP đang áp dụng).
- **Giáo dục:** Phân bổ học sinh trung học tại New York và nhiều thành phố khác.

Chúng ta sẽ lần lượt tìm hiểu về các ứng dụng của bài toán này.

#### 3.1. Bài toán cho và nhận trong ghép tạng

Thuật toán DAA giúp làm tăng số lượng ca ghép thận thành công. Tình huống đặt ra là, có một số lượng người hiến thận và một số lượng bệnh nhân cần ghép thận. Tuy nhiên, ca ghép thận chỉ được coi là thành công nếu thận của người hiến tương thích với cơ thể người nhận. Nếu quả thận không tương thích, bệnh nhân sẽ được đưa vào "danh sách chờ"[^4].

[^4]: Theo luật pháp Hoa Kỳ, việc mua bán thận bị coi là một dạng tội hình sự. Vì thế, những người cần ghép thận chỉ có thể chờ mong từ thận lấy từ cơ thể người chết hiến nội tạng, hoặc từ thân nhân còn sống hiến tặng. Tuy nhiên, việc thân nhân (như vợ/chồng) tặng thận lại gặp khó khăn, thí dụ vợ đã sinh nở và bị bệnh thận, chồng khó có thể tặng thận cho vợ vì cơ thể người vợ đã phát triển kháng thể chống lại protein của người chồng khiến việc ghép thận của chồng cho vợ trở nên khó thực hiện thành công.

Theo Alvin, có nhiều thân nhân muốn hiến thận nhưng không thể ghép cho người nhà mình vì không tương thích. Điều này tạo ra một thực tế là phải thiết kế được một cơ chế cho phép những người có thân nhân cần thận và muốn được hiến thận để cứu người nhà có thể nối kết với nhau nhằm hiến thận và tạo điều kiện cho người thân của mình được ghép thận.

Với nền tảng là bài toán hôn nhân bền vững, Alvin Roth và các cộng sự đã thiết kế ra một cơ chế giúp các bệnh nhân có thể hoán đổi người hiến thận cho nhau, qua đó làm tăng số lượng các ca ghép thận thành công, cứu sống được thêm nhiều bệnh nhân. Xét hai cặp vợ chồng $$(H, W)$$ và $$(H', W')$$ với hai người vợ $$W, W'$$ cần được ghép thận. Lý tưởng nhất là ông chồng sẽ hiến thận cho vợ mình: $$H$$ hiến thận cho $$W$$, $$H'$$ hiến thận cho $$W'$$. Tuy nhiên, có thể thận mà $$H$$ lại không tương thích với vợ mình $$W$$, tương tự với $$H'$$ và $$W'$$. Nếu may mắn, $$H$$ có thể hiến thận cho $$W'$$ còn $$H'$$ sẽ hiến thận cho $$W$$. Nếu không may mắn, bác sĩ sẽ phải tìm ra một cặp vợ chồng khác $$(H'', W'')$$ để tạo thành một chu trình $$H$$ hiến thận cho $$W'$$, $$H'$$ hiến thận cho $$W''$$ và $$H''$$ hiến thận cho $$W$$. Chu trình này tiếp tục giúp chúng ta hình thành một chuỗi, trong đó ví dụ $$W'$$ nhận từ $$H$$ còn $$W$$ nhận từ một người khác trong danh sách.

#### 3.2. Bài toán ghép đôi bác sĩ thực tập và bệnh viện

Hãy tưởng tượng chúng ta có một tình cảnh như sau:

- Bác sĩ $$A$$ vừa chấp nhận hợp đồng thực tập của phòng khám $$X$$.
- Sau đó một tháng, bệnh viện $$Y$$ gọi điện mời bác sĩ $$A$$ tới kí hợp đồng không qua thực tập, với lí do *"đã biết về thành tích của bác sĩ $$A$$ ở trường"*. Hợp đồng của bệnh viện $$Y$$ cung cấp mức lương gấp đôi hợp đồng chính thức của bệnh viện $$X$$, kèm theo các phụ cấp hậu hĩnh khác. Bác sĩ $$A$$ bỏ qua hợp đồng của phòng khám $$X$$ và đầu quân cho bệnh viện $$Y$$.
- Bị "nẫng tay trên", phòng khám $$X$$ xem lại danh sách ứng viên và chọn ra một ứng viên khác, ứng viên này thấy phòng khám $$X$$ chọn mình bèn bỏ việc ở bệnh viện $$Z$$ sang làm cho phòng khám $$X$$.
- Bạn bác sĩ $$A$$ là bác sĩ $$B$$, đang làm ở bệnh viện $$Z$$, nghe chuyện bác sĩ $$A$$ kể lại, bèn nộp đơn vào bệnh viện $$Y$$. Hồ sơ bác sĩ $$B$$ hoá ra lại đúng là những gì bệnh viện $$Y$$ cần, thế là để nhận bác sĩ $$B$$, họ sa thải một bác sĩ trẻ khác của họ.

Rất hỗn loạn. Đó chính là những gì mà các bệnh viện nói riêng và các công ty nói chung phải đối mặt trong quá khứ. Trước đây, "cuộc chiến" giữa các bệnh viện để chọn ra các sinh viên phù hợp về bệnh viện của mình luôn rất "khốc liệt". Sinh viên Y Dược mới ra trường rất khó để xác định trình độ của mình đang ở đâu so với các đối thủ cạnh tranh, cũng khó xác định đâu là các bệnh viện phù hợp với năng lực của mình. Điều này thường dẫn tới quyết định sai lầm ở cả hai phía: bệnh viện có thể chọn những sinh viên có năng lực không đáp ứng được nhu cầu của mình, cũng như sinh viên có thể vào những bệnh viện quá sức với mình. Chưa kể còn vài vấn đề phát sinh: các cặp bác sĩ mới cưới muốn vào chung bệnh viện, hoặc các bác sĩ mới muốn về bệnh viện gần nhà,...

![Ghép đôi bác sĩ với bệnh viện](/public/epsilon/so-17/figures/fig07-3.svg)

Chính Alvin Roth, cùng với Elliott Peranson, đã thiết kế chương trình National Resident Matching Program (NRMP) dựa trên cơ sở bài toán hôn nhân bền vững, giúp "gán ghép" được hơn 20.000 bác sĩ tập sự với các cơ sở y tế. Xét mô hình NRMP với ba bác sĩ $$1, 2, 3$$ và ba bệnh viện $$a, b, c$$ (hình trên) xếp theo thứ tự chất lượng từ trên xuống dưới.

- Khi các bác sĩ chọn bệnh viện, trước hết họ đều chọn bệnh viện $$a$$ với mức đãi ngộ cao nhất, môi trường làm việc tốt nhất,...
- Trong số 3 ứng viên nộp vào, bệnh viện $$a$$ chọn bác sĩ $$1$$, cũng là ưu tiên số một của bệnh viện $$a$$.
- Với hai ứng viên $$2, 3$$ và hai bệnh viện $$b, c$$ còn lại, trước hết bác sĩ $$2$$ nộp hồ sơ vào bệnh viện $$b$$ (ưu tiên số hai) và bác sĩ $$3$$ nộp vào bệnh viện $$c$$ (ưu tiên số hai). Tới đây, NRMP xuất hiện và tìm ra giải pháp tối ưu: bác sĩ $$2$$ được chuyển sang bệnh viện $$c$$ và bác sĩ $$3$$ được chuyển sang bệnh viện $$b$$.

Thuật toán trên cũng được áp dụng với số bệnh viện và số bác sĩ bất kì.

#### 3.3. Bài toán tuyển sinh đại học

##### 3.3.1. Mô hình

Có $$m$$ trường đại học, cao đẳng. Trường thứ $$i$$ tuyển $$a_i$$ học sinh. Tổng cộng có $$S \ge a_1 + \cdots + a_i + \cdots + a_m$$ học sinh tham gia đợt tuyển sinh này. Giả sử mỗi trường sử dụng một tiêu chuẩn nào đó sao cho khi lập danh sách thứ tự học sinh theo tiêu chuẩn đó thì không có học sinh nào cùng một mức độ. Khi đó mỗi trường được một bảng xếp hạng các học sinh. Trong trường hợp này, ta áp dụng thuật toán Gale – Shapley như sau:

1. Nếu có học sinh chưa được xếp vào trường nào và danh sách của người đó khác rỗng thì:
   - Xét trường đứng đầu danh sách của học sinh đó, nếu trường đó chưa có đủ học sinh theo chỉ tiêu, ta xếp học sinh đang xét vào trường này.
   - Ngược lại, nếu trường này đã đủ học sinh, ta so sánh hạng của học sinh đang xét trong bảng xếp hạng của trường với các học sinh trong danh sách học sinh hiện tại của trường, nếu học sinh đang xét có thứ hạng cao hơn người xếp hạng cuối trong danh sách học sinh của trường thì ta loại học sinh đó ra, đưa học sinh đang xét vào. Cuối cùng ta xóa trường đó ra khỏi danh sách xếp hạng đang xét.
2. Nếu không còn tồn tại học sinh nào có danh sách xếp hạng khác rỗng, ta kết thúc thuật toán, danh sách học sinh hiện tại của các trường trở thành danh sách chính thức.

Thuật toán này luôn đảm bảo những học sinh có điểm số cao vào được một trường nào đó, các học sinh top đầu vào được trường, ngành mình yêu thích và các ngành, trường tốt nhất chọn được học sinh giỏi. Nói cách khác, thuật toán đảm bảo được tính công bằng và cho các học sinh nhiều lợi ích nhất.

Một đặc tính ưu việt của DAA (student-proposer) đó là việc thí sinh không thể can thiệp được vào kết quả. Đây là một tính chất rất đáng cân nhắc. Hiện nay rất nhiều thí sinh ở Việt Nam lựa chọn trường chỉ dựa vào khả năng được trường đó nhận học (thi đỗ) mà không quan tâm nhiều đến giá trị của ngành mình sẽ học, trường mình sẽ học. Hệ thống xét tuyển sử dụng DAA sẽ hiệu quả nếu các thí sinh nộp đơn với danh sách nguyện vọng thực tâm của mình.

##### 3.3.2. Một số vấn đề phát sinh

Có một sự thật là, mô hình ghép cặp bác sĩ với bệnh viện có những điểm khác với mô hình tuyển sinh đại học. Có thể kể đến một vài điểm như sau:

1. Các bác sĩ đã được phỏng vấn trước, biết khả năng mình sẽ được vào những trường cỡ nào, nên việc lựa chọn bản thân nó đã có sự chính xác tương đối cao. Các học sinh nộp hồ sơ đi học đại học thì ngược lại, không biết gì lắm về những môi trường đang chờ đón mình. Nhất là sinh viên Việt Nam.
2. Người đã trưởng thành, đi tìm việc tâm lý thái độ khác với học sinh đi học đại học. Thay vào đó, mô hình sinh viên sư phạm ra trường xin việc sẽ giống với mô hình ghép cặp bác sĩ – bệnh viện hơn.
3. DAA sẽ hạn chế quyền độc lập tuyển sinh của các trường.

Ba điều trên dẫn tới hệ quả là, DAA sẽ tạo ra một số sự không hài lòng cho nhiều bên, thí sinh, gia đình, trường đại học,... Điều này dẫn tới việc, nếu muốn áp dụng DAA vào việc tuyển sinh đại học ở Việt Nam, cần có sự cân nhắc nhiều yếu tố. Theo các thành viên của nhóm Đối thoại giáo dục, các yếu tố đó có thể bao gồm:

1. Sự khác nhau giữa các nền giáo dục. DAA được thực hiện thành công tại Mỹ vì các trường đại học Mỹ tuyển sinh dựa trên nhiều yếu tố: điểm số, hoạt động ngoài giờ, bài luận,... dẫn tới độ chính xác trong việc chọn trường cho sinh viên tốt hơn. Việt Nam chỉ xét tuyển sinh viên dựa trên điểm thi, nên sự khách quan giảm đi nhiều.
2. Giảm chất lượng sinh viên giỏi tại các trường đại học nhỏ hoặc các trường đại học mới thành lập, qua đó vô tình giảm cơ hội phát triển của họ.

### Tài liệu

1. D. Gale and L. S. Shapley, *College admissions and the stability of marriage*. `https://www.maa.org/sites/default/files/pdf/pubs/monthly_jan1962-StabilityofMarriage.pdf`
2. Alvin E. Roth, Lloyd S. Shapley, *Stable matching: Theory, evidence, and practical design*. `https://mk0nrmp3oyqui6wqfm.kinstacdn.com/wp-content/uploads/2013/08/popular-economicsciences2012.pdf`
3. Blog Toán học cho mọi người, *Vài nét về bài toán hôn nhân bền vững*. `https://blogm4e.wordpress.com/2016/09/09/vai-net-ve-bai-toan-hon-nhan-ben-vung/`
4. Wikipedia, *Bài toán hôn nhân bền vững*. `https://vi.wikipedia.org/wiki/B%C3%A0i_to%C3%A1n_h%C3%B4n_nh%C3%A2n_b%E1%BB%81n_v%E1%BB%AFng`
5. Vũ Thị Nhinh, *Bài toán hôn nhân bền vững và ứng dụng trong thực tế*. `https://katatunix.wordpress.com/2008/09/14/bai-toan-hon-nhan-b%E1%BB%81n-v%E1%BB%AFng/`
6. Trần Vinh Dự, *Khi kinh tế học nghiên cứu về cách "ghép đôi"*. `tuoitre.vn/khi-kinh-te-hoc-nghien-cuu-ve-cach-ghep-doi-516607`
7. Thetalog, *Deferred-Acceptance Algorithm và bài toán hôn nhân bền vững*. `https://thetalog.com/algorithm/deferred-acceptance/`
8. Wikipedia, *Hall's marriage theorem*. `https://en.wikipedia.org/wiki/Hall%27s_marriage_theorem`
