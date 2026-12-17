---
layout: epsilon_article
issue_slug: "so-11"
slug: "19-cac-van-de-co-dien-va-hien-dai"
section: "Các vấn đề cổ điển và hiện đại"
title: "Các vấn đề cổ điển và hiện đại"
author: "Ban Biên tập Epsilon"
pages: "156–171"
year: 2016
lang: vi
permalink: /epsilon/so-11/cac-van-de-co-dien-va-hien-dai/
---

## Giới thiệu

Chuyên mục này dành cho các vấn đề cổ điển và hiện đại được trình bày dưới dạng các bài toán xâu chuỗi. Đó có thể là chuỗi các bài để giải bài toán đẳng chu, chứng minh đẳng thức Euler kỳ diệu $$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \frac{\pi^2}{6}$$; một chuỗi bài toán vận trù... Cách trình bày xuất phát từ những vấn đề đơn giản, dễ hiểu, những khái niệm mới sẽ được định nghĩa luôn trong bài để có thể đọc tương đối độc lập. Và mỗi một chuỗi bài sẽ nêu ra những vấn đề nhất định, có thể là giải quyết một bài toán kinh điển hay nêu ra những giả thuyết mới, những vấn đề mới. Lời giải và thảo luận về các bài toán sẽ được đăng ở số $$N + 3$$.

---

# Bài dự thi vòng chung kết "Entropy – Khai phá dữ liệu" (tiếp theo kỳ trước)

## Bài dự thi của Lê Tạ Đăng Khoa (Bảng A)

### Phần I. Phân tích dữ liệu phi cấu trúc

#### A. Giới thiệu vấn đề

**Tóm tắt:** Cho $$28\,000$$ bài báo thiếu chủ đề, hãy nhóm các bài báo có nội dung tương tự lại, rồi đặt tên chủ đề phù hợp nhất cho từng nhóm.

**Phát biểu lại bài toán:**

- **Yêu cầu 1:** Do các bài viết đều thiếu chủ đề (không có nhãn): Áp dụng Unsupervised Learning để nhóm $$28\,000$$ file text theo nội dung:
  1. Biểu diễn file text thành các features (feature extraction).
  2. Sử dụng một thuật toán để nhóm các file text theo nội dung (clustering).
  3. Tối ưu hóa hai bước trên (optimization).
- **Yêu cầu 2:** Sau khi có các nhóm, đặt tên chủ đề phù hợp nhất cho từng nhóm đó. Sau đó xuất một `file.csv` gồm tên bài báo và chủ đề tương ứng.

#### B. Giải quyết vấn đề

**Ý tưởng:** Ta dựa trên những từ được sử dụng trong mỗi bài báo để định lượng sự liên quan về mặt nội dung giữa chúng.

##### Yêu cầu 1.1: Feature extraction

- **Bước 1:** Ta sẽ clean các file text để đảm bảo nội dung chỉ còn các từ thuần túy (lowercased, no punctuation).
  *Lý do:* Vì "Tôi" và "tôi", "học" và "học!" hay "ngồi" và "ngồi," là như nhau. Việc có nhiều biến thể của cùng một từ sẽ sinh ra nhiều features hơn cần thiết, làm chương trình chạy chậm hơn. Kết quả cũng có thể không chính xác.
- **Bước 2:** Sử dụng mô hình Tf-Idf để biểu diễn các file text.
  *Lý do:* Mô hình Tf-Idf định lượng một cách hiệu quả độ liên quan của một từ đến nội dung của bài báo chứa nó. Biểu diễn này kết hợp Term Frequency ($$\sim$$ số lần xuất hiện trong bài) và Document Frequency ($$\sim$$ số bài viết chứa từ đó).
  1. Term Frequency: Xuất hiện càng nhiều thì độ liên quan càng cao.
  2. Document Frequency: Xuất hiện trong càng nhiều bài báo thì từ này càng thông dụng, nên độ liên quan đến nội dung càng thấp.
  Inverse, tức nghịch đảo lại, ta được một chỉ số tỉ lệ thuận với độ liên quan.
  *Kết quả:* Gọi $$S$$ là tập hợp tất cả $$n$$ từ được dùng trong $$28\,000$$ bài báo. Một bài báo $$A$$ sẽ được biểu diễn dưới dạng $$(i_1, i_2, \dots, i_n)$$, trong đó $$i_k$$ là chỉ số Tf-Idf thể hiện độ liên quan của từ vựng thứ $$k$$ trong $$S$$ đến nội dung của $$A$$.

- Code để clean các file text:

```python
def parse_out_text(f):
    f.seek(0)

    # decode utf-8, lowercase and strip, then encode
    content = f.read().decode('utf-8').lower().strip()
    content = content.encode('utf-8')

    ### remove punctuation
    text = content.translate(string.maketrans("", ""), string.punctuation)
    return text
```

- Code để áp dụng biểu diễn Tf-Idf cho các file text:

```python
# 1. Apply tf-idf model to all texts
from sklearn.feature_extraction.text import TfidfVectorizer
vectorizer = TfidfVectorizer(sublinear_tf = True, max_df = 0.5)
tfidf_model = vectorizer.fit_transform(all_texts)
```

*Chú thích 1.* Tham số `sublinear_tf = True`.
Một từ xuất hiện $$10$$ lần, so với chỉ xuất hiện $$1$$ lần, không có nghĩa là độ liên quan giữa nó và nội dung mạnh hơn $$10$$ lần, đây là vấn đề của Term Frequency. Ở đây, ta áp dụng "Sublinear Tf Scaling" để giải quyết nó.

*Chú thích 2.* Tham số `max_df = 0.5`.
Sau bước 2, ta có một lượng features rất lớn, chương trình chắc chắn sẽ chậm. Mặt khác, ta chỉ cần quan tâm đến những từ thật sự liên quan đến nội dung, mà những từ quá phổ biến thường không như vậy. Bằng cách loại bỏ những từ đó, số lượng features sẽ giảm đi đáng kể, chương trình cũng sẽ chạy nhanh hơn. Ở đây, từ nào xuất hiện trên $$50\%$$ số bài báo ($$\sim 14\,000$$) là quá phổ biến để được xem xét.

##### Yêu cầu 1.2: Clustering

Ta sử dụng thuật toán K-Means Clustering để nhóm các bài báo này thành $$K$$ nhóm.

*Lý do:* Thuật toán này khá nhanh.

*Tóm tắt hướng đi:* Sau yêu cầu 1.1, một bài báo $$A$$ sẽ được biểu diễn bởi một vector thể hiện sự liên quan của từng từ vựng đến nội dung của $$A$$. Có thể khẳng định, các vector càng gần nhau thì nội dung của các bài báo tương ứng càng liên quan đến nhau. Thuật toán K-Means Clustering sẽ nhóm $$28\,000$$ vector này thành $$K$$ nhóm theo khoảng cách. Khi đó, các vector gần nhau, tức các bài báo có nội dung liên quan đến nhau, sẽ nằm trong cùng một nhóm.

- **Bước 1:** Xác định $$K$$ (số lượng nhóm).
  Bằng lấy mẫu ngẫu nhiên, ta thấy các bài báo nhiều khả năng thuộc trang VNExpress ($$18$$ chuyên mục). Ngoài ra, các trang báo nổi tiếng khác có số chuyên mục dao động từ $$12$$ đến $$20$$ chuyên mục. Để chắc chắn, ta dự đoán $$K$$ có thể nhận các giá trị từ $$10$$ đến $$24$$.

  *Phương pháp:* Ta sử dụng phương pháp elbow. Với mỗi giá trị của $$K$$, áp dụng K-Means Clustering rồi ghi lại chỉ số lỗi (inertia). Vẽ đồ thị rồi xác định vị trí "thoải" nhất của nó, tức giá trị của $$K$$ mà tăng $$K$$ lên thì inertia giảm chậm hơn trước. Đây rất có thể là số nhóm thật sự, vì inertia giảm chậm đồng nghĩa với các vector đã đủ gần để tạo thành $$1$$ nhóm.

  Tuy nhiên, việc chạy thuật toán nhiều lần trên $$28\,000$$ bài viết là rất chậm. Ta giải quyết vấn đề này bằng cách lấy ngẫu nhiên $$3\,000$$ ($$\sim 10\%$$) bài viết, sau đó thực hiện thuật toán trên mẫu này:

```python
# 1B. Take a random sample
random.seed(107)
random_texts = random.sample(all_texts, 3000)
```

  Về lý thuyết thì xác suất mà mẫu mang tính đại diện là rất cao, nên giá trị tìm ra cho $$K$$ có thể chấp nhận được.

  *Kết quả:* Ta có đồ thị sau:

![Đồ thị Inertia vs # of Clusters (Elbow Method)](/public/epsilon/so-11/figures/fig19-1.svg)

  Vị trí "thoải" nhất của đồ thị là: $$K = 18$$. Ta dự đoán đây là số nhóm thật sự của $$28\,000$$ bài báo.

- **Bước 2:** Áp dụng thuật toán K-Means Clustering với $$K = 18$$.

```python
# =================================================
# 2. Fit the tf-idf model to the final K-Means Model
from sklearn.cluster import KMeans

km_model_final = KMeans(n_clusters = 18, max_iter = 300, n_init = 5)
km_model_final.fit(tfidf_model)

# =================================================
# 3. Using dict to represent clusters
import collections

clustering = collections.defaultdict(list)
for text_id, label in enumerate(km_model_final.labels_):
    clustering[label].append(text_id)
```

  *Chú thích.* Tham số `max_iter = 300` và `n_init = 5`: Về lý thuyết, K-Means clustering lấy ngẫu nhiên $$18$$ điểm là tâm của $$18$$ nhóm, sau đó điều chỉnh vị trí của $$18$$ điểm này cho đến khi phù hợp (không thay đổi nữa). Do việc lấy ngẫu nhiên mà quá trình này có thể không dừng lại, cũng như dừng lại không đúng vị trí, vì vậy mà ta dùng $$2$$ tham số trên. Ở đây, chúng ta chọn vị trí ngẫu nhiên $$5$$ lần. Ở mỗi lần, ta không cập nhật vị trí tâm quá $$300$$ lần. Sau đó lấy kết quả của lần có inertia tốt nhất.

##### Yêu cầu 1.3: Optimization

Trong bài toán này, tốc độ chạy của chương trình phụ thuộc vào số lượng features ta dùng để biểu diễn từng bài báo. Và ta đã giải quyết vấn đề này trong yêu cầu 1.1 bằng cách chỉnh lại tham số `max_df`.

Ta thử xem xét $$2$$ phương pháp thường dùng khác để giảm số features trong Text Analysis:

- **Stemming:** Trong tiếng Anh, ta thường dùng phương pháp này để giảm số biến thể của cùng một từ, ví dụ như "reserve" và "reservation" được xem là có cùng một root. Tuy nhiên, theo hiểu biết của tôi thì tiếng Việt không có các kiểu biến thể như vậy.
- **Bỏ các stopwords:** Stopwords là các từ thường dùng nhưng không liên quan đến nội dung, ví dụ như "sẽ", "đã", "à", v.v. Chúng ta có thể dùng thư viện JVnTextPro [1] để liệt kê và loại bỏ những từ này ngay từ đầu. Tuy nhiên, do stopwords là những từ thường dùng, nên phần lớn có thể đã bị ta loại bỏ từ việc tùy chỉnh tham số `max_df`.

##### Yêu cầu 2: Đặt tên nhóm

Sau yêu cầu 1, ta có một dictionary bao gồm `label` (tên nhóm) và các `text_id` (thứ tự bài báo) của từng nhóm đó. Ta thực hiện việc đặt tên nhóm như sau:

1. Lấy ngẫu nhiên $$10$$ bài báo ở mỗi nhóm.
2. Google tiêu đề của từng bài báo để xác định chủ đề của nó.
3. Chọn chủ đề được lặp lại nhiều nhất.

Về lý thuyết thì việc lấy ngẫu nhiên này tuy nhỏ nhưng vẫn có thể mang tính đại diện vì chúng cùng thuộc $$1$$ nhóm nên nội dung khá giống nhau.

Output của đoạn code trên có thể được tham khảo tại file `tmp.txt` nằm trong link source code ở phần kết luận của báo cáo ([2]). Sau khi có tên của tất cả các nhóm, ta có thể dễ dàng xuất ra `file.csv` như yêu cầu của bài toán.

#### C. Kết luận

Trong báo cáo này, chúng ta đã phân và đặt tên nhóm cho $$28\,000$$ bài báo như sau:

1. Clean các bài báo để đưa về những từ thuần túy.
2. Áp dụng mô hình Tf-Idf để biểu diễn các bài báo.
3. Tối ưu hóa chương trình qua việc giảm số features.
4. Kết hợp thực tế bài toán với phương pháp elbow để chọn ra giá trị $$K$$ phù hợp cho thuật toán K-Means Clustering.
5. Áp dụng thuật toán K-Means Clustering với tham số phù hợp để phân nhóm $$28\,000$$ bài báo.
6. Lấy mẫu ngẫu nhiên ở từng nhóm để đặt tên cho nó.

Báo cáo đã sử dụng:

1. Ngôn ngữ lập trình Python.
2. Thư viện scikit-learn.
3. Thư viện matplotlib.

---

### Phần II. Phân tích dữ liệu có cấu trúc

#### A. Giới thiệu vấn đề

**Tóm tắt:** Dựa trên dữ liệu doanh số và chi phí thịt trộn trong vòng $$24$$ quý của công ty QK, hãy:

- Xây dựng một mô hình hồi quy tuyến tính để dự đoán doanh số.
- Quyết định nên đầu tư vào quảng cáo hay khuyến mãi.
- Xác định thị trường thịt trộn có tính chất phản chu kỳ hay không.
- Xác định doanh số có tính chất mùa vụ hay không.

**Phát biểu lại bài toán:**

- **Yêu cầu 1.** Xác định các biến độc lập có liên quan (explanatory variables) để đề xuất một mô hình hồi quy tuyến tính có khả năng dự đoán doanh số.
- **Yêu cầu 2.** Định lượng tác động ngắn hạn và dài hạn đến doanh số trong trường hợp \\$1000 quảng cáo, và trường hợp \\$1000 khuyến mãi.
- **Yêu cầu 3.** Định lượng quan hệ giữa chỉ số kinh tế và doanh thu.
- **Yêu cầu 4.** Định lượng quan hệ giữa các quý và doanh thu.

#### B. Giải quyết vấn đề

Báo cáo sẽ xây dựng một mô hình hồi quy tuyến tính duy nhất để giải quyết cả $$4$$ yêu cầu trên. Ta lần lượt thực hiện $$3$$ bước sau:

1. Xác định những biến độc lập có liên quan (explanatory variables).
2. Xác định hệ số cho từng biến và ước lượng tính chính xác của nó.
3. Dựa trên các hệ số và ước lượng tính chính xác, ta có thể định lượng mối quan hệ giữa các biến và doanh số, từ đó trả lời các câu hỏi được yêu cầu.

Do đề bài yêu cầu một mô hình hồi quy tuyến tính, ta có thể giả định các quan hệ cần khảo sát là tuyến tính (ta có thể vẽ đồ thị để khẳng định điều này).

##### Bước 1. Xác định các biến liên quan

- **Quảng cáo và Khuyến mãi:** Để khẳng định quảng cáo và khuyến mãi có tác động dài hạn đến doanh số hay không, cũng như định lượng các quan hệ này, ta sử dụng $$4$$ biến:
  1. `adv`: Chi phí quảng cáo trong quý.
  2. `pre_adv`: Chi phí quảng cáo của quý trước.
  3. `prom`: Chi phí khuyến mãi trong quý.
  4. `pre_prom`: Chi phí khuyến mãi của quý trước.

  Cần giải quyết $$2$$ vấn đề sau:
  1. Hệ số của $$2$$ biến `pre_adv` và `pre_prom` có significance hay không?
  2. Để tránh lỗi multi-collinearity, ta cần tính correlation giữa `(adv, pre_adv)`, cũng như `(prom, pre_prom)`.

- **Chỉ số Kinh tế:** Để khẳng định thị trường thịt trộn có tính phản chu kỳ hay không, ta sử dụng biến `diff_index` là hiệu giữa chỉ số kinh tế của quý này, và chỉ số kinh tế của quý trước.
  *Lý do:* Chỉ số kinh tế tự thân nó không nói lên được điều gì. "$$\text{Index} = 100$$" chỉ có ý nghĩa khi ta đem so sánh nó với index của một giai đoạn khác. Vì vậy, muốn xác định tình hình kinh tế của một quý là tốt hơn hay tệ đi, ta cần so sánh với index của quý trước.
  Cần trả lời $$2$$ câu sau:
  1. Hệ số của `diff_index` có significance hay không?
  2. Hệ số đó là âm hay dương?

- **Tính Mùa vụ:** Để khẳng định doanh số có tính mùa vụ hay không, ta sử dụng biến `cold_quarter` bằng $$1$$ nếu đó là mùa lạnh (quý 1 và quý 4), bằng $$0$$ nếu đó là mùa nóng (quý 2 và quý 3).
  Cần trả lời: Hệ số của `cold_quarter` có significance hay không?

##### Bước 2. Xây dựng mô hình hồi quy

Dựa trên $$6$$ biến đã xác định, ta có bảng dữ liệu sau:

| `sales` | `prom` | `pre_prom` | `adv` | `pre_adv` | `diff_index` | `cold_quarter` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 504.72 | 15.6 | | 30 | | | 1 |
| 406.59 | 22.2 | 15.6 | 36 | 30 | 2 | 0 |
| 398.55 | 0 | 22.2 | 45 | 36 | 2 | 0 |
| 587.76 | 0 | 0 | 57 | 45 | 0 | 1 |
| 598.92 | 0 | 0 | 39 | 57 | 0 | 1 |
| 703.62 | 31.8 | 0 | 21 | 39 | -4 | 0 |
| 387.24 | 21.3 | 31.8 | 12 | 21 | -2 | 0 |
| 365.67 | 3.9 | 21.3 | 6 | 12 | -2 | 1 |
| 388.71 | 0 | 3.9 | 6 | 6 | 2 | 1 |
| 372.96 | 8.4 | 0 | 30 | 6 | 5 | 0 |
| 603.3 | 45.3 | 8.4 | 30 | 30 | 2 | 0 |
| 614.73 | 50.1 | 45.3 | 33 | 30 | 2 | 1 |
| 484.38 | 39.6 | 50.1 | 6 | 33 | 0 | 1 |
| 227.76 | 4.2 | 39.6 | 33 | 6 | 0 | 0 |
| 329.13 | 0 | 4.2 | 6 | 33 | 1 | 0 |
| 308.25 | 0 | 0 | 3 | 6 | -3 | 1 |
| 433.86 | 0 | 0 | 45 | 3 | -2 | 1 |
| 514.98 | 13.8 | 0 | 48 | 45 | 5 | 0 |
| 404.7 | 17.7 | 13.8 | 0 | 48 | 2 | 0 |
| 245.43 | 0 | 17.7 | 15 | 0 | 2 | 1 |
| 433.2 | 17.4 | 0 | 9 | 15 | 1 | 1 |
| 627.24 | 37.8 | 17.4 | 54 | 9 | -1 | 0 |
| 647.61 | 42.3 | 37.8 | 36 | 54 | 1 | 0 |
| 342.81 | 11.4 | 42.3 | 39 | 36 | 1 | 1 |

Dựa trên bảng dữ liệu này, ta có các số liệu sau:

| Regression Statistics | Giá trị |
| :--- | :---: |
| Multiple R | 0.95 |
| R Square | 0.91 |
| Adjusted R Square | 0.88 |
| Standard Error | 47.00 |
| Observations | 23 |

| Biến | Coefficients | Standard Error | t Stat | P-value | Lower 95% | Upper 95% |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Intercept | 255.32 | 27.58 | 9.26 | 7.92801E-08 | 196.87 | 313.78 |
| `prom` | 6.21 | 0.71 | 8.74 | 1.73325E-07 | 4.70 | 7.71 |
| `pre_prom` | -3.72 | 0.67 | -5.58 | 4.16909E-05 | -5.14 | -2.31 |
| `adv` | 2.53 | 0.59 | 4.30 | 0.000550791 | 1.28 | 3.77 |
| `pre_adv` | 2.88 | 0.61 | 4.69 | 0.000243632 | 1.58 | 4.18 |
| `diff_index` | -12.62 | 4.65 | -2.71 | 0.015361754 | -22.49 | -2.76 |
| `cold_quarter` | 51.72 | 21.49 | 2.41 | 0.028558628 | 6.16 | 97.28 |

##### Bước 3. Trả lời câu hỏi

Dựa trên những số liệu ở bước 2, ta có:

*Nhận xét.* Mô hình tốt vì có chỉ số $$R^2$$ cao. Các biến đều có quan hệ đến doanh số vì p-value bé hơn $$5\%$$ (tức hệ số có significance).

- **Yêu cầu 1.** Phương trình hồi quy tuyến tính là:
  $$\text{sales} = 255.32 + 6.21 \cdot \text{prom} - 3.72 \cdot \text{pre\_prom} + 2.53 \cdot \text{adv} + 2.88 \cdot \text{pre\_adv} - 12.62 \cdot \text{diff\_index} + 51.72 \cdot \text{cold\_quarter}.$$
- **Yêu cầu 2:** Nên đầu tư vào quảng cáo hay khuyến mãi?
  Correlation của `(adv, pre_adv)` là $$0.25$$, không đáng kể. Correlation của `(prom, pre_prom)` là $$0.46$$, tuy không nhỏ nhưng không đáng kể so với mức giảm của chỉ số $$R^2$$ khi chỉ chọn $$1$$ trong $$2$$ biến. Do đó, ta có thể bỏ qua lỗi multi-collinearity.
  Ảnh hưởng của quảng cáo lên doanh thu: $$2.53 + 2.88 = 5.41$$.
  Ảnh hưởng của khuyến mãi lên doanh thu: $$6.21 - 3.72 = 2.49$$.
  Suy ra đầu tư vào quảng cáo cho kết quả dài hạn tốt hơn đầu tư vào khuyến mãi. Tuy nhiên, đầu tư vào khuyến mãi cho kết quả tốt hơn trong ngắn hạn (hệ số dương lớn), nhưng tệ đi trong tương lai (hệ số âm).
- **Yêu cầu 3:** Thị trường thịt trộn có tính chất phản chu kỳ hay không?
  Có. Do hệ số của `diff_index` âm ($$-12.62$$), và significance.
- **Yêu cầu 4:** Doanh số có tính chất mùa vụ hay không?
  Có. Do hệ số của `cold_quarter` là significance. Cụ thể hơn, hệ số của `cold_quarter` là dương, chứng tỏ doanh số tốt hơn vào mùa lạnh.

#### C. Kết luận

Trong báo cáo này, chúng ta đã chọn ra $$6$$ biến để xây dựng mô hình hồi quy:

1. `adv`: Chi phí quảng cáo trong quý.
2. `pre_adv`: Chi phí quảng cáo của quý trước.
3. `prom`: Chi phí khuyến mãi trong quý.
4. `pre_prom`: Chi phí khuyến mãi của quý trước.
5. `diff_index`: là hiệu giữa chỉ số kinh tế của quý này, và chỉ số kinh tế của quý trước.
6. `cold_quarter`: bằng $$1$$ nếu đó là mùa lạnh (quý 1 và quý 4), bằng $$0$$ nếu đó là mùa nóng (quý 2 và quý 3).

Mô hình hồi quy đó là:

$$\text{sales} = 255.32 + 6.21 \cdot \text{prom} - 3.72 \cdot \text{pre\_prom} + 2.53 \cdot \text{adv} + 2.88 \cdot \text{pre\_adv} - 12.62 \cdot \text{diff\_index} + 51.72 \cdot \text{cold\_quarter}.$$

Dựa trên mô hình này, ta cũng đi đến các kết luận:

1. Nên đầu tư vào quảng cáo vì nó tăng doanh số nhiều hơn trong dài hạn.
2. Thị trường thịt trộn có tính phản chu kỳ.
3. Doanh số có tính chất mùa vụ, cụ thể là tăng vào mùa lạnh (quý 1 và quý 4).

Báo cáo đã sử dụng phần mềm Microsoft Excel để xây dựng mô hình hồi quy và ước lượng độ chính xác của các hệ số.

#### Tài liệu

1. Thư viện JVnTextPro: <http://jvntextpro.sourceforge.net/>
2. Source Code: <https://github.com/blackjack94/clustering_news>

---

## Bài dự thi của Lê Vũ Hoàng (Bảng B)

### Phần I. Phân tích dữ liệu phi cấu trúc

**Câu hỏi.** Với số lượng bài viết lớn như vậy (hơn $$28\,000$$ bài viết), bạn hãy tìm cách nào đó để nhóm các bài viết theo những chủ đề khác nhau. Bạn hãy đề xuất một phương pháp để có thể đặt tên cho từng chủ đề một cách hợp lý nhất.

#### Bước 1: Tách từ tiếng Việt

Vì các bài viết đều ở dạng tiếng Việt, yêu cầu đầu tiên là phải nhóm các từ tiếng Việt lại với nhau. Điều này giúp phân tích chủ đề và ngữ nghĩa trong tiếng Việt đúng hơn.

Phương pháp tách từ: Conditional Random Fields là một mô hình Markov (Lafferty et al., 2001) với xác suất của state space

$$p_\theta(s \mid o) = \frac{1}{Z(o)} \exp \left[ \sum_{t=1}^{T} F(s, o, t) \right],$$

$$F(s, o, t) = \sum_{i} \lambda_i f_i(s_{t-1}, s_t) + \sum_{j} \lambda_j g_j(o, s_t).$$

Ta sử dụng Viterbi algorithm để huấn luyện tập Train gồm các câu tiếng Việt bằng Maximum Likelihood:

$$L = \sum_{j=1}^{N} \left[ \log p_\theta(s^{(j)} \mid o^{(j)}) \right] - \sum_{k} \frac{\lambda_k^2}{2\sigma^2}.$$

Ví dụ file data gốc: `00014E4D9B4AD4F48B770F1AB5285494`:

> **Nội dung:**
> Nên mua Pentax K50 hay Pentax K S2?
> Mình định dấn thân vào con đường “hao tiền tốn của” này với một máy “entry level” để tập chụp. Do thích “hàng độc” so với tụi bạn nên mình quyết định mua một máy Pentax. Mình ở tỉnh lẻ nên không có điều kiện thử máy trực tiếp. Bạn nào từng chụp qua rồi cho mình nhận xét về hai máy này nhé. Mình chỉ mua máy Pentax thôi nên không quan tâm nhiều đến Nikon, Canon,... trong cùng phân khúc giá.
> Tin Khác. Đời sống số
> Vòng đeo tay thông minh từ các thương hiệu nổi tiếng thường có giá cao nên người Việt đang chuyển sang dùng hàng Trung Quốc với nhiều mẫu mã, tính năng và giá bán thấp hơn. Những chiếc máy nghe nhạc của Apple dù đã ngừng sản xuất vẫn được chào bán trên eBay với giá cao gấp vài lần giá... Lợi thế về khẩu độ mở giúp di động của Samsung chụp trong tối tốt hơn và khả năng xóa phông nền mạnh hơn với các bức chụp cận cảnh. Trang chủ.

**Kết quả word segmentation:**

```text
Mình định dấn_thân vào con_đường \" hao tiền tốn của \" này với một máy \" entry level \" để tập chụp .. Do_thích \" hàng_độc \" so vo với tụi bạn nên mình quyết_định mua một máy Pentax. Mình ở tỉnh_lẻ nên không có điều_kiện thử_máy trực tiếp. Bạn nào từng chụp qua rồi cho mình nhận_xét về hai máy này nhé. Mình chỉ mua máy Pentax thôi nên không quan_tâm nhiều đến Nikon , Canon ... trong cùng phân_khúc giá .. Tin Khác. Đời_sống số. Vòng đeo tay thông_minh từ các thương_hiệu nổi_tiếng thường có giá cao nên_người Việt đang chuyển sang dùng hàng Trung_Quốc với nhiều mẫu_mã , tính_năng và giá_bán thấp hơn .. Những chiếc máy_nghe nhạc của Apple dù đã ngừng sản_xuất vẫn được chào_bán trên eBay với giá cao gấp và
```

Từ được ghép: `sản xuất` $$\to$$ `sản_xuất` và `chào bán` $$\to$$ `chào_bán`.

#### Bước 2: Lọc các đoạn vô nghĩa

Chỉ lấy nội dung của bài viết, các bài viết không có nội dung được bỏ, các bài viết mang tính câu hỏi sẽ được liệt vào topic "Khách hỏi".

#### Bước 3: Topic modeling – chia các article giống nhau vào cùng một chủ đề

Phương pháp chia topic: Latent Dirichlet Allocation (LDA).

![Mô hình sinh của LDA](/public/epsilon/so-11/figures/fig19-2.svg)

LDA là phương pháp mở rộng của LSA và pLSA với phân phối Dirichlet trong dự đoán Bayes. LDA được chọn vì tính flexible và thường cho kết quả tốt hơn LSA.

Để tính số topic, tính harmonic mean của hàm likelihood:

![Đồ thị Harmonic Mean of Log Likelihood theo số chủ đề](/public/epsilon/so-11/figures/fig19-3.svg)

Như vậy, số topic cần là $$36$$.

### Phần II. Phân tích dữ liệu có cấu trúc

#### Phần câu hỏi

**1. Đề xuất một mô hình hồi quy tuyến tính (linear regression) để dự đoán doanh số bán thịt trộn cho QK.**

Khi xây dựng mô hình tuyến tính, ta có chỉ số R-squared để đo hiệu số fit của mô hình và data. Tuy nhiên R-squared không nói lên được mô hình có thích hợp với data mới hay không, nên chọn lựa theo R-squared sẽ bị nguy cơ overfit (điều sẽ xảy ra với data này).

Để tránh trường hợp trên, ta chia data $$24$$ quý thành $$2$$ tập training và test để chọn lựa mô hình tốt nhất dựa trên thang đo MSE (Mean Square Error – out-of-sample test) và R-squared (in-sample test).

- **Mô hình 1:** Lấy tất cả các biến đã cho (`training all = 24 quý`).

```text
Call:
lm(formula = Sales ~ ., data = train)

Coefficients:
            Estimate Std. Error t value Pr(>|t|)
(Intercept)  883.525    389.121   2.271 0.034377 *
Prom           5.215      1.133   4.604 0.000172 ***
Adv.           3.112      1.070   2.909 0.008677 **
Index         -5.629      3.746  -1.502 0.148618

Residual standard error: 88.74 on 20 degrees of freedom
Multiple R-squared: 0.6059,    Adjusted R-squared: 0.5467
```

Mô hình trên có $$\text{p-value} < 0.05$$ cho thấy mô hình tuyến tính khá tốt cho việc dự đoán doanh số sales. Tuy nhiên để ra quyết định thì hệ số mô hình là rất quan trọng. Việc cải thiện mô hình cần lấy từ các gợi ý của kinh doanh.

- **Mô hình 2:** Thêm chi phí khuyến mãi mùa trước.
  *Gợi ý:* "Một số người khác lại cảm thấy rằng việc khuyến mãi có tác động làm giảm doanh số bán hàng trong tương lai. Nghĩa là, họ cảm thấy các đại lý và quản lý cửa hàng mua rất nhiều trong thời gian khuyến mãi và sau đó không đặt hàng ở các giai đoạn tiếp theo cho đến khi họ cần."
  Suy ra thêm biến `Prom_bf = Promotion season before`, bỏ `Index`.

```text
Coefficients:
             Estimate Std. Error t value Pr(>|t|)
(Intercept)  1801.2820   530.5412   3.395 0.003444 **
Prom            5.7390     0.7741   7.414 1.01e-06 ***
Adv.            2.4240     0.6663   3.638 0.002033 **
Prom_bf        -3.5060     0.7491  -4.680 0.000215 ***
Ad_bf           2.6951     0.6916   3.897 0.001160 **
eco         -1508.4553   530.9226  -2.841 0.011282 *

Residual standard error: 53.39 on 17 degrees of freedom
Multiple R-squared: 0.8779,    Adjusted R-squared: 0.842
```

Ta có Adjusted R-squared tăng ($$0.68 \to 0.84$$). Test out-of-sample cho thấy mô hình 3 luôn có MSE thấp hơn 1 & 2. Suy ra ngược với nhận định, quảng cáo, khuyến mãi và nền kinh tế có ảnh hưởng đến doanh số. Ta chọn mô hình 3 để dự đoán doanh số:

$$\text{Doanh số} = 1801.2820 + 5.739 \cdot \text{Chi phí khuyến mãi quý này} - 3.506 \cdot \text{Chi phí khuyến mãi quý trước} + 2.424 \cdot \text{Chi phí quảng cáo quý này} + 2.6951 \cdot \text{Chi phí quảng cáo quý trước} - 1508.4553 \cdot (\text{Index kinh tế quý này} / \text{Index kinh tế quý trước}).$$

**2. Nếu bạn có \\$1.000 để dành cho một trong hai việc quảng cáo và khuyến mãi, thì bạn nên chọn cái nào và tại sao? Có những tác động như thế nào đến việc sử dụng \\$1.000 trong mỗi việc quảng cáo hoặc khuyến mãi?**

Dựa trên mô hình tuyến tính ta thấy nếu dành \\$1.000 cho khuyến mãi sẽ làm doanh số quý này tăng \\$5.739 nhưng sẽ giảm doanh số quý tới \\$3.506, suy ra tổng tăng $$=$$ \\$2.233.

Ngược lại, \\$1.000 đầu tư cho quảng cáo sẽ làm tăng doanh số quý này \\$2.424 và quý tới \\$2.695, suy ra tổng tăng $$=$$ \\$5.119.

Vậy ta nên chọn quảng cáo.

**3. Bạn có đồng ý với ý kiến của chuyên viên phòng tài chính rằng thị trường thịt trộn có tính chất "phản chu kỳ" (counter-cyclical) so với chỉ số kinh tế? Tại sao?**

Đồng ý thị trường thịt trộn có tính phản chu kỳ vì chỉ số $$\text{eco} = \text{Index kinh tế quý này} / \text{Index kinh tế quý trước}$$ có hệ số $$-1508.4553 < 0$$, suy ra Index tăng so với kỳ trước thì doanh thu giảm và ngược lại.

**4. Bạn có nghĩ rằng có tính chất mùa vụ trong doanh số bán hàng hay không? Tại sao?**

- **Test 1:** Kiểm định Independent test với $$2$$ biến `Sales` và `Season`.
  - $$H_0$$: `Sales` và `Season` độc lập.
  - $$H_1$$: `Sales` và `Season` không độc lập.

  *Contingency Table:*

  | Khoảng doanh số | Mùa lạnh | Mùa nóng |
  | :--- | :---: | :---: |
  | $$\le 400$$ | 5 | 5 |
  | $$401 - 500$$ | 3 | 2 |
  | $$> 500$$ | 4 | 5 |

  Test statistic: Chi-square

  $$\chi^2 = \sum_{i,j} \frac{(f_{ij} - e_{ij})^2}{e_{ij}}.$$

  $$\text{X-squared} = 0.31111, \quad \text{df} = 2, \quad \text{p-value} = 0.8559.$$

  Suy ra "Can not reject $$H_0$$", do đó doanh thu có thể độc lập với mùa vụ.

- **Test 2:** Correlation $$2$$ biến `Sales` và `Season` $$= 0.1018$$ suy ra gần như không có tương quan tuyến tính.

- **Kết luận:** Tính chất mùa vụ trong doanh số là rất yếu.
