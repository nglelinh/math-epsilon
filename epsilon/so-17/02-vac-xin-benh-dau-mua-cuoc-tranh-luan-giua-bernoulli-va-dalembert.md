---
layout: epsilon_article
issue_slug: "so-17"
slug: "02-vac-xin-benh-dau-mua-cuoc-tranh-luan-giua-bernoulli-va-dalembert"
section: "Toán học ứng dụng"
title: "Vắc-xin bệnh đậu mùa: Cuộc tranh luận giữa Bernoulli và d'Alembert và tính toán xác suất"
author: "Camila Colombo, Mirko Diamanti (Nguyễn Vũ Duy Linh, Trần Nam Dũng dịch)"
pages: "5–19"
year: 2020
lang: vi
permalink: /epsilon/so-17/vac-xin-benh-dau-mua-cuoc-tranh-luan-giua-bernoulli-va-dalembert/
---

*Camila Colombo (UK), Mirko Diamanti (Italy)*
*Người dịch: Nguyễn Vũ Duy Linh, Trần Nam Dũng*

### Lời Ban Biên tập

Đại dịch COVID-19 vẫn đang hoành hành và thu hút sự quan tâm của toàn nhân loại. Trên tuyến đầu là các y, bác sĩ chống chọi trực tiếp với con virus nguy hiểm để giành giật sự sống, bảo vệ cho các bệnh nhân, chính quyền cùng các lực lượng y tế cộng đồng, quân đội, cảnh sát, ... thì triển khai các hoạt động cách ly, giãn cách xã hội, các nhà khoa học thì gấp rút nghiên cứu thử nghiệm vắc-xin ngừa virus và thuốc chữa virus. Và còn hàng trăm, hàng ngàn các công việc liên quan khác. Các nhà toán học cũng không ngoài cuộc, bằng các phương pháp thống kê, họ cũng đã có những phân tích, dự đoán để từ đó đưa ra các khuyến cáo thích hợp cho các nhà hoạch định chính sách, để có thể lựa chọn phương án chống dịch một cách hiệu quả nhất. Được sự giới thiệu của GS. Đàm Thanh Sơn (ĐH Chicago), chúng tôi chọn dịch bài viết của Camila Colombo và Mirko Diamanti về cuộc tranh luận cách đây hơn 200 năm giữa Daniel Bernoulli và Jean Le Rond d'Alembert về việc tiêm chủng bệnh đậu mùa và ứng dụng của xác suất trong nghiên cứu các vấn đề thực tế. Chúng ta có thể thấy trong câu chuyện của hơn 200 năm trước có những vấn đề rất gần gũi với thực tiễn chống dịch COVID-19 trên thế giới hôm nay.

---

### 1. Tổng quan

Nhu cầu cấp thiết và kịch tính nhằm giới thiệu và quảng bá vắc-xin chống bệnh đậu mùa, một tai họa cho xã hội vào cuối những năm 1700, đã tạo cơ hội cho một cuộc tranh luận sôi nổi giữa Daniel Bernoulli và Jean Le Rond d'Alembert. Bài viết này thảo luận những động cơ và lập luận trong cuộc tranh luận giữa Bernoulli, tác giả của mô hình xác suất chứng minh việc sử dụng vắc-xin là hợp lý hơn và d'Alembert, người phản bác lại lập luận này. Mục đích của bài phân tích này cho thấy "nghệ thuật phỏng đoán" mới tìm được là đối tượng của những diễn giải khác nhau, từ việc mô tả các nguyên tắc lý thuyết của nó, như khái niệm về kỳ vọng, cho đến câu hỏi về tính hợp pháp của nó trong các ứng dụng như là một "hướng dẫn về cách sống thực tế", sau khi diễn đạt lại những đóng góp của cả hai tác giả.

### 2. Dẫn nhập

Từ nửa đầu thế kỷ XVII, vấn đề dịch bệnh đậu mùa được coi là cấp bách và kịch tính. Ở các thành phố có mật độ dân số cao, chẳng hạn như London và Paris, người ta ước tính rằng khoảng mười phần trăm của tất cả các trường hợp tử vong là do bệnh đậu mùa. Hơn ai hết, trẻ em và thanh thiếu niên dễ bị mắc bệnh do một loại virus trong không khí gây ra, mặc dù không phải lúc nào bệnh cũng gây tử vong, nó thường khiến nạn nhân bị sẹo nặng hoặc mù vĩnh viễn. Do sự lây lan rộng rãi và tỷ lệ phần trăm dân số bị ảnh hưởng, bệnh đậu mùa được coi là một tai họa xã hội và là một biểu tượng của sự bất lực của y học. Do đó, các phương pháp phòng và chữa bệnh đã thu hút sự chú ý tập trung của các nhà khoa học và công chúng.

Mặc dù chưa có phương pháp điều trị hiệu quả nào được biết đến, nhưng có thời tại châu Á, người ta đã tiến hành một kỹ thuật tiêm chủng thô sơ, được gọi là chủng đậu, một cách đưa virus vào người thông qua việc tiêm truyền chất bị nhiễm virus. Cách làm này được giới thiệu ở Anh vào năm 1718 bởi Lady Montague, vợ của đại sứ Anh tại Đế chế Ottoman. Tuy nhiên, những rủi ro liên quan đến các phương pháp điều trị là rất đáng kể, vì thường những người bị tiêm nhiễm mắc bệnh và đã chết trong vòng 2 tháng. Hơn nữa, việc tiêm vắc-xin gây sốt thấp cũng như truyền nhiễm thấp: Do đó, bệnh nhân phải ở một mình trong vài tuần sau khi tiêm, làm cho nó trở nên thiết thực trừ các tầng lớp xã hội giàu có nhất. Mặc dù nước Pháp có tỷ lệ mắc bệnh cao ở mọi tầng lớp xã hội, vắc-xin đã được xem xét với sự hoài nghi. Trên thực tế, người ta lo ngại rằng kỹ thuật này sẽ góp phần vào việc lây lan bệnh truyền nhiễm và chỉ mang lại lợi ích đáng ngờ. Tóm tắt tình hình của Voltaire trình bày trong *Những Lá Thư Triết Học* là biểu tượng của sự dè dặt chung:

> Tại các quốc gia Kitô giáo ở châu Âu, người ta khẳng định vô tư rằng người Anh là những kẻ ngốc và điên. Ngốc, bởi vì họ cho con cái họ nhiễm đậu mùa để ngăn chính căn bệnh này và điên, bởi vì họ cố tình gây ra một sự bất an rối loạn đáng sợ và chắc chắn cho con cái họ chỉ để ngăn chặn một tai họa không chắc chắn xảy ra ([7], Thư XI)[^1].

[^1]: *On dit doucement, dans l'Europe chrétienne, que les Anglais sont des fous et des enragés: Des fous, parcequ'ils donnent la petite vérole à leurs enfants, pour les empêcher de l'avoir, des enragés, parce qu'ils communiquent de gaieté de coeur à ces enfants une maladie certaine et affreuse, dans la vue de un mal incertain* (Voltaire, *Lettres Philosophiques*, Onzième Lettre. Sur l'insertion de la petite vérole).

Do đó, trong một bối cảnh rất sôi nổi và được mọi người quan tâm cấp bách, giới trí thức đã tiến hành một chiến dịch văn hóa để vận động tiêm chủng, một chiến dịch thường được xem là nội dung chính của một trận chiến thực sự về ý thức hệ nhân danh tiến bộ ([2], pp. 83–89). Từ các tổ chức đến các tờ báo, vấn đề ủng hộ hay chống lại tiêm chủng là đối tượng của các cuộc tranh luận thường xuyên từ năm 1750 đến 1770, với sự đóng góp đầy nhiệt huyết của nhiều trí thức Pháp. Voltaire, người sống sót sau khi mắc bệnh đậu mùa năm 1723, sau khi quan sát trực tiếp một số trường hợp tiêm chủng ở Anh, đã nhiệt tình tuyên bố ủng hộ nó trong *Những Lá Thư Triết Học* năm 1743. La Condamine đã đặt câu hỏi về chủ đề nói chuyện với Viện Hàn Lâm Khoa Học ở Paris vào năm 1754. Mục tiêu của những người ủng hộ tiêm chủng là các nhà chức trách phải xem việc tiêm chủng là bắt buộc, hoặc ít nhất là công khai khuyến khích nó, và bằng cách đó vượt qua sự chống đối của những kẻ ngu dân và thù địch với sự tiến bộ.

Trong bầu không khí hào hứng của cuộc thập tự chinh này, Daniel Bernoulli và Jean Baptiste Le Rond d'Alembert đã giữ vị trí đối lập nhau khi cân nhắc những rủi ro và lợi ích của việc tiêm phòng. Năm 1760, một bài báo của Bernoulli đã được xuất bản trên tờ *Mércure de France*, trong đó ông đưa ra kết quả thu được bằng cách áp dụng giải tích cho xác suất để trả lời câu hỏi về vắc-xin. Một phân tích định lượng như vậy, theo ý kiến của tác giả, sẽ chứng minh cho bất kỳ "một người có lương tri" nào sự cần thiết của tiêm chủng. Cùng năm đó, Bernoulli đã trình bày chi tiết tính toán của mình cho Viện Hàn Lâm Khoa Học, nhưng bài báo có tựa đề *"Luận văn về cách phân tích mới đối với tỷ lệ tử vong của bệnh đậu mùa và lợi ích của việc tiêm phòng để ngăn chặn nó"*, không được công bố cho đến năm 1766. Trả lời của d'Alembert về sự can thiệp của Bernoulli, có trong cuốn *"Kỷ yếu thứ mười một, Về việc áp dụng tính toán xác suất trong tiêm phòng bệnh đậu mùa"*. Đề xuất của Bernoulli đã bị chỉ trích gay gắt trước khi xuất bản văn bản cuối cùng, dẫn đến các cuộc tranh luận và phàn nàn về sự thiếu tôn trọng của các đồng nghiệp của Bernoulli.

Vượt ra ngoài các trận bút chiến trong các cuộc tranh luận, các khẳng định của d'Alembert rất thú vị bởi vì chúng chuyển câu hỏi sang mức độ tổng quát hơn khi giải thích chính khái niệm xác suất cũng như các tiêu chuẩn có thể có và nhược điểm tương đối của việc áp dụng phép tính giải tích mới. Chính xác đó là những hàm ý trong lời chỉ trích [của d'Alembert] đối với công trình của Bernoulli đã đề ra sự kiểm tra sâu sắc hơn từ quan điểm lý thuyết của d'Alembert. Trong nỗ lực đưa ra một đóng góp với tư cách một nhà bách khoa toàn thư sở đắc xác suất trong hệ thống kiến thức của nhân loại, chúng tôi dự định sẽ chỉ ra ở đây các lý lẽ về nhận thức luận mà ông ta sử dụng đã hoàn tất việc giới hạn lĩnh vực ứng dụng xác suất trong bối cảnh hoàn toàn trừu tượng, khi từ bỏ bất kỳ khả năng nào góp phần vào việc kiểm soát sự không chắc chắn trong đời thường.

### 3. Đề xuất của Daniel Bernoulli

Năm 1759, Maupertuis, một người nhiệt tình ủng hộ tiêm chủng, đã thuyết phục Daniel Bernoulli, đồng nghiệp của ông ở Basel, dành tâm trí cho một phân tích toán học về vấn đề vắc-xin. Giải pháp cho vấn đề này, theo Bernoulli, phải có dạng một giải đáp cho câu hỏi sau: *Chính phủ có nên thúc đẩy việc tiêm chủng cho mọi cá nhân khi mới chào đời hay không?* Mục đích của tính toán là, đưa ra xác suất bị bệnh và tử vong vì bệnh đậu mùa do tiêm vắc-xin, so sánh rủi ro và lợi ích của hai chiến lược khả dĩ. Khi những khó khăn do thiếu dữ liệu và độ tin cậy của dữ liệu không cao đã được khắc phục, Bernoulli tin rằng một phân tích nghiêm túc sẽ giúp chính phủ xác định nên theo chiến lược nào. Kết luận của tác giả là giải đáp tích cực cho câu hỏi ban đầu: Nên khuyến khích tiêm chủng vì nó dẫn đến tăng tuổi thọ trung bình.

Chúng ta có thể tóm tắt lý luận của Bernoulli trong ba bước:

1. Xây dựng một mô hình dân số, nghĩa là một đường cong mô tả sự thay đổi của dân số theo thời gian (tỷ lệ tử vong).
2. Tính toán sự thay đổi của tuổi thọ với điều kiện ban đầu là bệnh đậu mùa đã được loại bỏ (nghĩa là, nếu tất cả các cá nhân đã được tiêm phòng khi sinh).
3. Tính toán sự thay đổi của tuổi thọ xét đến nguy cơ tử vong do tiêm chủng.

Một cách ngắn gọn, Bernoulli đề nghị so sánh hai "tình trạng của nhân loại" chỉ khác nhau duy nhất bởi sự hiện diện của bệnh đậu mùa. Tiêu chuẩn để so sánh các đường cong dân số mô tả hai trạng thái ấy là tích phân của đường cong theo tuổi thọ trung bình. Điều kiện cần để thực hiện thao tác so sánh này là sự cô lập yếu tố tử vong do bệnh đậu mùa với tỷ lệ tử vong toàn phần.

### 4. Mô hình

Lý luận của Bernoulli được trình bày tường minh dưới dạng mô hình toán học dựa trên các giả thuyết được tác giả thừa nhận là dữ liệu đã bị đơn giản hóa, không chính xác và có lỗi. Như chúng ta sẽ thấy thêm, khả năng áp dụng tính toán xác suất khởi đầu từ dữ liệu không chắc chắn và không đầy đủ tạo thành một trong những động cơ trong lời chỉ trích trong luận văn của d'Alembert. Các giả thiết ban đầu của Bernoulli như sau:

- Những người bị nhiễm bệnh đậu mùa lần đầu tiên chết với xác suất $$p$$ và sống sót với xác suất $$1 - p$$.
- Mỗi cá nhân có xác suất bị nhiễm mỗi năm là $$q$$. Trong một khoảng thời gian vô cùng bé $$dx$$, xác suất bị nhiễm giữa tuổi $$x$$ và tuổi $$x + dx$$ (với $$dx = 1$$ cho đơn giản) là $$qdx$$.
- Những người sống sót sau khi mắc bệnh đậu mùa được miễn dịch trong phần còn lại của cuộc đời họ.

Dùng $$m(x)$$ là tỷ lệ tử vong do các nguyên nhân khác với bệnh đậu mùa và đại lượng tương ứng $$m(x)dx$$, Bernoulli xây dựng một mô hình dân số phù hợp trong đó tỷ lệ tử vong do bệnh [đậu mùa] được tách biệt ra. Đặt $$P_0$$ là một nhóm các cá nhân sinh cùng năm; $$S(x)$$ là số người, có nguy cơ nhiễm bệnh, sống và chưa bao giờ bị bệnh đậu mùa tính cho đến tuổi $$x$$; $$R(x)$$ là số người sống sót sau khi mắc bệnh đậu mùa ở tuổi $$x$$, vậy thì ta có $$P(x) = S(x) + R(x)$$ là số người còn sống ở tuổi $$x$$. Bernoulli sau đó cho $$x = 0$$ tương ứng với lúc chào đời, trong đó $$S(0) = P(0) = P_0$$ và $$R(0) = 0$$. Giữa $$x$$ và $$x + dx$$, mỗi cá nhân có nguy cơ bị nhiễm $$qdx$$ và $$m(x)dx$$ chết do các nguyên nhân khác. Do đó, vi phân của những người có nguy cơ là $$dS = -Sqdx - Sm(x)dx$$, dẫn đến phương trình vi phân

$$\frac{dS}{dx} = -qS - m(x)S. \tag{1}$$

Trong đó $$dS$$ là vi phân của hàm $$S(x)$$. Trong cùng một khoảng thời gian, số người chết vì bệnh đậu mùa là $$pSqdx$$ và số người sống sót sau khi mắc bệnh đậu mùa là $$(1 - p)Sqdx$$. Số này sau đó được cộng thêm vào lượng những người chết vì các nguyên nhân khác $$Rm(x)dx$$. Vì thế

$$\frac{dR}{dx} = q(1 - p)S - m(x)R \tag{2}$$

Cộng các phương trình (1) và (2), ta có

$$\frac{dP}{dx} = -pqS - m(x)P \tag{3}$$

Đến lúc này, Bernoulli có thể suy ra tỷ lệ các cá nhân có nguy cơ [nhiễm bệnh] trong cộng đồng dân cư ứng với một độ tuổi nhất định $$x$$ bằng cách sử dụng các phương pháp đã biết trong giải tích đối với phương trình vi phân

$$\frac{S(x)}{P(x)} = \frac{1}{(1 - p)e^{qx} + p} \tag{4}$$

### 5. Số liệu của bài toán

Sau khi tách biệt nhóm $$R(x)$$ các cá nhân có nguy cơ nhiễm bệnh trong cộng đồng dân cư, Bernoulli đã có tất cả các yếu tố để tính sự biến thiên của tuổi thọ trung bình. Tuy nhiên, mô hình phải được "điền" đầy đủ dữ liệu trong khoảng từ $$x$$ đến $$x + 1$$ cùng với tỷ lệ mắc bệnh và tử vong tương ứng của bệnh đậu mùa là $$p$$ và $$q$$. Những dữ liệu đó không dễ dàng có được: Trong phần lớn các cơ quan đăng ký rửa tội và tang lễ thời đó không có tuổi tử vong nào được đưa ra, khiến cho người ta không thể xác định được tỷ lệ tử vong ứng với tuổi $$x$$. Mặc dù vướng phải những trở ngại này, bắt đầu từ những năm 1660, sự phát triển của những công ty bảo hiểm nhân thọ đã góp phần thúc đẩy các kỹ thuật tính toán tỷ lệ tử vong. Giải pháp được áp dụng bao gồm sử dụng dữ liệu của cộng đồng dân cư ổn định, trong đó số ca sinh và tử mỗi năm bằng nhau, để có thể xây dựng đường cong dân số. Năm 1693, Halley đã công bố một phân tích về dân số của thành phố Breslau, trong Đế chế Hapsburg [6], đáp ứng những yêu cầu này. Kết quả của nghiên cứu, được gọi là Bảng Nhân Thế Halley, bảng này cho biết trong số $$1.300$$ cá nhân sinh năm $$0$$, có bao nhiêu người vẫn còn sống ở tuổi $$x$$.

Căn cứ trên các quan sát mỗi ngày, Bernoulli sau đó đã chọn $$p = \frac{1}{8}$$ và $$q = \frac{1}{8}$$, phép chọn này hóa ra là khá chính xác. Sử dụng Bảng của Halley và mô hình dân số của ông ta, người ta có thể tính ra đại lượng $$S(x)$$ các cá nhân có nguy cơ nhiễm bệnh ở tuổi $$x$$ và số $$R(x) = P(x) - S(x)$$ những người ở độ tuổi $$x$$ mắc bệnh đậu mùa và sống sót. Số ca tử vong do bệnh đậu mùa giữa tuổi $$x$$ và tuổi $$x + 1$$ phải là $$pq \int_x^{x+1} S(x)dx$$, nhưng công thức được Bernoulli sử dụng $$pq[S(x) + S(x + 1)]/2$$, là một xấp xỉ tốt.

### 6. Phép so sánh tuổi thọ trung bình

Tại đây, Bernoulli xem xét tình huống tiêm vắc-xin vào từng cá nhân khi sinh (đề xuất của ông ở *Mércure de France* là khởi đầu bằng việc tiêm vắc-xin bắt buộc ở trại trẻ mồ côi), mà không gây ra bất kỳ trường hợp tử vong nào. Do đó, điều quan tâm là tính toán sự gia tăng tuổi thọ trung bình một khi bệnh đậu mùa được loại bỏ. Bắt đầu với cùng số lần sinh $$P_0$$, chúng ta gọi $$P^*(x)$$ là số người ở tuổi $$x$$ khi bệnh đậu mùa biến mất: $$\frac{dP^*}{dx} = -m(x)P^*$$. Như vậy

$$P^* = \frac{P(x)}{1 - p + pe^{-qx}},$$

trong đó $$P(x)$$ là bộ phận dân cư ở tuổi $$x$$ trước khi loại trừ được bệnh đậu mùa. So sánh $$P(x)$$ và $$P^*(x)$$ có nghĩa là ước lượng tuổi thọ trung bình từ lúc sinh ra, nghĩa là tích phân

$$\frac{1}{P_0} \int_0^\infty P(x)dx.$$

[với bệnh đậu mùa, hoặc không có bệnh đậu mùa thay thế bằng $$P^*(x)$$]. Bernoulli sử dụng công thức gần đúng

$$\frac{\frac{1}{2}P(0) + P(1) + P(2) + \cdots}{P_0}.$$

Kết quả thu được:

- Tuổi thọ với bệnh đậu mùa là[^2]

$$E = \frac{\frac{1}{2} \cdot 1300 + 00 + \cdots + 20}{1300} \cong 26.57 \quad \text{(năm)}$$

- Tuổi thọ không có bệnh đậu mùa

$$E^* = \frac{\frac{1}{2} \cdot 1300 + 1015 + \cdots + 23}{1300} \cong 29.65 \quad \text{(năm)}$$

[^2]: Giá trị 1300 được tham chiếu bởi số liệu của bảng Halley mà Bernoulli sử dụng để nghiên cứu.

Do đó, tiêm vắc-xin khi chào đời đảm bảo tăng hơn 3 năm tuổi thọ.

Tuy nhiên, tiêm vắc-xin phòng bệnh đậu mùa không phải là một quy trình an toàn, và do vậy Bernoulli xem xét $$p^l$$, xác suất tử vong do vắc-xin, với $$p^l < p$$ tuổi thọ trung bình khi ấy sẽ là $$(1 - p^l)E^*$$ nếu tất cả mọi người đều được tiêm chủng khi sinh ra.

Để việc tiêm chủng là hợp lý, tác giả nhận thấy rằng bất đẳng thức sau đây phải được thỏa mãn

$$p^l < 1 - \frac{E}{E^*}.$$

nghĩa là, $$p^l = 11\%$$. Ngay cả khi không có dữ liệu chính xác, Bernoulli ước tính rằng tỷ lệ tử vong sau khi tiêm chủng sẽ dưới $$1\%$$. Do đó, việc tiêm chủng phải được chính phủ thúc đẩy tích cực: *"Tôi chỉ đơn giản hy vọng rằng, trong một câu hỏi liên quan chặt chẽ đến sự khỏe mạnh của loài người, sẽ không có quyết định nào được đưa ra mà không xem xét tất cả các thông tin từ một phân tích và tính toán khiêm tốn"* [1].

### 7. Những lời chỉ trích của d'Alembert

Phục dựng một cách mạch lạc lại quan điểm của d'Alembert bằng cách nói rõ thông qua hàng loạt các chỉ trích mô hình của Bernoulli không phải là một công việc dễ dàng. Khởi đầu từ Kỷ yếu thứ mười một và tiếp theo được mở rộng trong các bài tiếp theo, các chỉ trích có phạm vi rất rộng, từ các cơ hội chính trị đến đề xuất sử dụng dữ liệu khác. Hơn nữa, ở phần cuối của cuốn kỷ yếu d'Alembert tuyên bố mình ủng hộ việc tiêm phòng, rõ ràng trái ngược với giọng điệu mà ông duy trì trong toàn bộ văn bản.

Sự nhầm lẫn xuất phát từ điều này có thể được coi là sự cạnh tranh cá nhân đối với Bernoulli, cùng với mong muốn không thể hiện mình công khai chống lại quan điểm (có lợi cho vắc-xin) được ủng hộ bởi giới khoa học và văn hóa.

Với kịch bản phức tạp của tranh luận, sẽ rất hữu ích khi tập trung vào hai yếu tố có liên quan về mặt khái niệm của những lời chỉ trích của d'Alembert mà không thể bắt nguồn từ cách giải thích yếu tố "cơ hội" cho quan điểm của ông.

### 8. Quan điểm của cá nhân so với xã hội: Phê phán tiêu chí về tuổi thọ trung bình

Điểm khác biệt đầu tiên giữa hai tác giả liên quan đến hướng đi mà từ đó tính hợp lý của vắc-xin được đánh giá. Như đã trình bày trong phần trước, Bernoulli đặt ra câu hỏi liệu có hợp lý không nếu chính phủ thúc đẩy tiêm chủng và như một hệ quả, sẽ tối đa hóa tuổi thọ trung bình, điều này sẽ giúp cho nhà nước có một số lượng lớn hơn các cá thể có thể làm việc và có thể làm việc hữu ích. Quan điểm này rõ ràng được hỗ trợ bởi quan sát của Bernoulli, về sự mất mát mà xã hội phải gánh chịu do cái chết của một người trẻ, người đã được nuôi dưỡng và lớn lên mà chưa đóng góp gì cho sự thịnh vượng chung của nó. Nói cách khác, Bernoulli đặt câu hỏi như một chủ đề về sức khỏe cộng đồng, tập trung vào các hậu quả xã hội của một chính sách có lợi cho vắc-xin.

Ngược lại, d'Alembert giải thích vấn đề tương tự như một sự lựa chọn cá nhân, tự hỏi mình điều gì hợp lý cho một cá nhân khi phải lựa chọn giữa việc tiêm vắc-xin hay không (hoặc có nên tiêm vắc-xin cho con mình hay không). Theo hướng đi này, tác giả nhận xét, tối đa hóa tuổi thọ trung bình không phải là một tiêu chí hợp lý để quyết định. Trước hết, không phải tất cả các năm của cuộc đời đều như nhau: Đối với một người đàn ông đứng tuổi, việc thêm 2 tuổi già không đáng chấp nhận nguy cơ tử vong trong 2 tháng tiêm chủng. Thứ đến, phân tích do Bernoulli đề xuất là không đủ để tính đến "kinh nghiệm đạo đức" mà người ta có khi chấp nhận rủi ro.

Bằng một thí nghiệm tinh thần của xổ số giả định mà ở đó chỉ định xác suất $$\frac{1}{2}$$ cho cái chết và cùng xác suất $$\frac{1}{2}$$ cho cuộc sống khỏe mạnh với kỳ vọng 100 tuổi, d'Alembert cho thấy tâm lý của rủi ro không thể được mô tả bằng thuật ngữ hoàn toàn định lượng. D'Alembert cho rằng mặc dù tuổi thọ trung bình là một chỉ số tối đa hóa cho chính phủ, nhưng nó không dành cho cá nhân: Vì lý do này, chính phủ không có quyền áp dụng tiêm chủng cho cá nhân, chí ít là với những người chọn một tiêu chí tối đa hóa khác.

Ngoài một số quan sát chung về tâm lý rủi ro, d'Alembert không xây dựng một giải pháp thay thế cho mô hình của Bernoulli, ông cũng không đề xuất một chỉ số phù hợp cho tối đa hóa cá nhân. Theo ông, cần so sánh nguy cơ tử vong từ hôm nay với một vài tuần sau khi tiêm vắc-xin với nguy cơ tử vong tự nhiên do bệnh đậu mùa trong cùng một khoảng thời gian. Tuy nhiên, về khả năng chính thức hóa kinh nghiệm đạo đức này, tác giả rất hoài nghi: Làm thế nào chúng ta có thể so sánh rủi ro hiện tại với một lợi ích không xác định hoặc từ xa? Liên quan đến vấn đề này, việc phân tích các trò chơi may rủi không nói cho chúng ta được điều gì ([3], trang 33–34).

Sự không tin tưởng vào tính thỏa đáng của tính toán xác suất áp dụng vào vấn đề về vắc-xin bệnh đậu mùa là điểm bất đồng thứ hai của d'Alembert với Bernoulli. Trong giai đoạn này, sự chỉ trích của d'Alembert, một cách chung hơn được định hướng chống lại nỗ lực áp dụng các phương pháp xác suất cho một chủ đề liên quan thực tế. Giả thuyết này đòi hỏi một phân tích rộng hơn về quan điểm của d'Alembert với tư cách là một nhà lý thuyết về xác suất.

### 9. Nghệ thuật của phỏng đoán

Tập IV của cuốn *Mélanges de littérature, d'histoire et de philosophie* năm 1759 có bài của d'Alembert *Essai sur les éléments de philosophie*. Sau khi trình bày phác thảo của tác phẩm, trong đó tác giả đặt ra để phân định kiến trúc của kiến thức con người, cho thấy các nguyên tắc làm nền tảng cho các lĩnh vực kiến thức khác nhau với sự phụ thuộc và tương quan tương đối của chúng, d'Alembert nói về logic trong chương V, chỉ trích tuyên bố của những nhà triết học cho rằng sử dụng logic như một kỹ thuật với các quy tắc chung, mà sự tôn trọng chúng đảm bảo tính đúng đắn của lý luận:

> Chúng ta có vô số bài viết về logic, nhưng liệu khoa học lý luận có cần nhiều quy tắc như vậy không? Để có được thành công trong đó, không cần thiết phải đọc tất cả các tác phẩm này cũng giống như không cần thiết phải đọc các chuyên luận lớn về đạo đức để trở thành những người đàn ông trung thực. Các nhà hình học, vốn không bị mệt mỏi với các giới luật của logic, và chỉ dùng các suy nghĩ tự nhiên làm kim chỉ nam, đã tìm được con đường đi đến được những chân lý xa nhất và trừu tượng nhất, trong khi đó nhiều nhà triết học, hay đúng hơn, những người viết về triết học, hình như là đã đặt vào ngay từ ban đầu tác phẩm của họ những chuyên luận lớn về nghệ thuật lý luận, sau đó đánh mất chính mình ở vài phương pháp, tương tự như những người chơi không may mắn, tính toán này nọ để rồi cuối cùng thua.[^3]

[^3]: *Nous avons sur la logique des écrits sans nombre; mais la science du raisonnement a-t-elle besoin de tant de règles? Pour y réussir, il est aussi peu nécessaire d'avoir lu tous ces écrits, qu'il l'est d'avoir lu nos grands traités de morale pour être honnête homme. Les géomètres, sans s'épuiser en préceptes sur la logique, et n'ayant que le sens naturel pour guide, parviennent par une marche toujours sure aux vérités les plus détournées et les plus abstraites, tandis que tant de philosophes, ou plutôt d'écrivains en philosophie, paraissent n'avoir mis à la tête de leurs ouvrages de grands traités sur l'art du raisonnement, que pour s'égarer ensuite avec plus de méthode, semblables à ces joueurs malheureux qui calculent longtemps et finissent per perdre* ([5], I, p. 152).

D'Alembert cũng đặt ra nghệ thuật phỏng đoán trong lĩnh vực logic, giải thích sự lựa chọn này bằng cách lưu ý rằng biết cách phỏng đoán tốt là một phần không thể thiếu của năng lực lý luận:

> Người chỉ nhận ra sự thật khi nó ảnh hưởng trực tiếp kém xa người không chỉ nhận biết nó khi nó ở gần mà dự đoán và nhận biết được nó từ xa, ngay cả với tính cách bí ẩn của nó.[^4]

[^4]: *L'esprit qui ne reconnait le vrai que lorsqu'il en est directement frappé, es bien au-dessous de celui qui sait non-seulement le reconnaitre de près, mais encore le pressentir et le remarquer dans le lointain à des caractères fugitifs* ([5], I, p. 154).

Tập V của cuốn *Mélanges*, có bài *Eclairsissements sur les éléments de philosophie*, trong đó d'Alembert mở rộng và phân biệt rõ các quan sát mà ông đã thực hiện trong *Essai*. Chương VI dành riêng cho nghệ thuật phỏng đoán và phân biệt ba lĩnh vực mà nó có thể được áp dụng. Thứ nhất là để *"phân tích các xác suất trong các trò chơi may rủi có thể tuân theo các quy tắc đã biết và tất định, hoặc ít nhất là được các nhà toán học nhìn thấy như vậy"*[^5]. Lĩnh vực thứ hai được xác định là phần mở rộng của phân tích này cho các câu hỏi liên quan đến cuộc sống hàng ngày, chẳng hạn như thời gian sống, lương hưu, bảo hiểm hàng hải, tiêm chủng và các chủ đề tương tự khác.

[^5]: *... l'analyse des probabilités dans les jeux de hasard ... soumise à des règles connues et certaines, ou du moins regardées comme telles par les mathématiciens ...* ([5], p. 157).

Theo d'Alembert, những câu hỏi này khác với các vấn đề liên quan đến trò chơi may rủi vì:

> ... trong khi trong [các vấn đề về trò chơi may rủi], các quy tắc kết hợp toán học đủ để xác định số lượng và tỷ lệ của các trường hợp có thể, trong các [vấn đề của cuộc sống hàng ngày], ngược lại, chỉ có kinh nghiệm và quan sát mới có thể hướng dẫn chúng ta số lượng các trường hợp, và chỉ hướng dẫn chúng ta một cách gần đúng.[^6]

[^6]: *... que dans celles-ci, les règles des combinaisons mathématiques suffisent... pour déterminer le nombre et le rapport des cas possibles, au lieu que dans celles-là, l'expérience et l'observation seules peuvent nous instruire de nombre de ces cas, et ne nous en instruisent qu'à peu prés* ([5], p. 157).

Tuy nhiên, d'Alembert tuyên bố trong nhánh ứng dụng thứ hai của nghệ thuật phỏng đoán này, việc truy đòi tính toán vẫn có thể xảy ra bởi *"sự không chắc chắn, nếu có, chỉ liên quan đến các sự kiện đóng vai trò nguyên tắc, những sự kiện này cho rằng các hệ quả nằm ngoài tầm với"*[^7].

[^7]: *... l'incertitude, s'il y en a, ne tombe que sur les faits qui servent de principes, ces faits supposés, les conséquences sont hors d'atteinte* ([5], p. 157).

Loại nghệ thuật phỏng đoán thứ ba liên quan đến các môn trong đó hiếm khi hoặc không bao giờ có thể chứng minh. Ở đây nghệ thuật phỏng đoán là rất cần thiết. Những môn khoa học này được chia thành quan sát và thực tế. Khoa học quan sát bao gồm vật lý và lịch sử, khoa học thực tế bao gồm y học, luật học và "khoa học thế giới", nghĩa là khả năng của một con người sống trong xã hội, rút ra từ mối quan hệ với những người khác lợi ích tối đa cho chính họ.

### 10. D'Alembert và "lý thuyết thông thường về xác suất"

Trong khi trong bối cảnh phân tích cấu trúc của kiến thức con người, d'Alembert có vẻ như đã chấp nhận khả năng sử dụng phép tính xác suất trong các đấu trường trong đó nghệ thuật phỏng đoán là cần thiết, hàng loạt các bài tiểu luận về xác suất cho thấy điều trái ngược với sự hoài nghi của ông. Điều ấn tượng là, trong thực tế, hai lĩnh vực đầu tiên của nghệ thuật phỏng đoán trong đó đòi hỏi tính toán xác suất lại dẫn đến một cách chấp nhận được đến cái thứ ba.

Chúng ta đã thấy trường hợp tiêm chủng, được trích dẫn rõ ràng trong *Eclairsissement* như một ví dụ về một chủ đề được đưa vào lĩnh vực thứ hai của nghệ thuật phỏng đoán, được d'Alembert cho là không có khả năng xử lý được bằng phân tích toán học.

Thay vào đó, liên quan đến trường hợp phân tích các trò chơi may rủi, thật thú vị khi lưu ý rằng d'Alembert dường như cũng đặt ra nghi ngờ về khả năng áp dụng toán học cho loại câu hỏi này. D'Alembert đã dành nhiều bài tiểu luận khác nhau để chỉ trích những nền tảng của những gì ông định nghĩa là "lý thuyết thông thường về xác suất"[^8].

[^8]: Bổ sung thêm vào các bài báo trong *Encyclopédie* thảo luận về chủ đề này (*Avantage*, *Croix ou pile*, *Gageur*, *Dé*, *Loterie*, *Pari*), chúng tôi cũng nhắc lại các tiểu luận có trong tập II (Hồi ký 10 và 11) và tập IV (Hồi ký 23) của *Opuscules mathématiques* và tiểu luận với tiêu đề *"Doutes et questions sur le calcul des probabilités"* trong *Mélanges*.

Các lập luận được đưa ra bởi d'Alembert có thể được chia thành hai loại, toán học và thực nghiệm[^9]. Với các lập luận toán học, d'Alembert đưa ra nghi ngờ về các khía cạnh lý thuyết của tính toán xác suất, chịu sự chỉ trích, trong số những khái niệm khác, có định nghĩa của khái niệm kỳ vọng, cách tính xác suất của biến cố trên cơ sở sự xác định của các trường hợp đồng khả năng.

[^9]: Sự khác biệt này, mặc dù không được phát biểu một cách rõ ràng bởi d'Alembert, toát lên trong tiểu luận *"Doutes et questions sur le calcul des probabilités"* trong *Mélanges*, mà trong đó d'Alembert phân biệt chủ đề chỉ trích mà có thể được hiểu bởi các nhà toán học và các chủ đề mà các độc giả không chuyên nghiệp cũng có thể hiểu: *J'adopte donc, o plutôt j'admets pour bonne dans la rigueur mathématique, la théorie ordinaire des Probabilités, & je vais seulement examiner si les résultats de cette théorie, quand ils seroient hors d'atteinte dans l'abstraction géométrique, ne sont pas susceptibles de restriction, lorsqu'on applique ces résultats à la nature* ([4], p. 277). Do đó, tôi chấp thuận, hoặc tốt hơn, tôi chấp nhận, lý thuyết xác suất thông thường, và tôi tự giới hạn mình trong việc phân tích xem liệu kết quả của lý thuyết này, khi chúng vượt quá khả năng trừu tượng hình học, có chịu trách nhiệm hạn chế khi áp dụng vào tự nhiên hay không.

Quan điểm mà d'Alembert dường như đã sử dụng trong những lời chỉ trích này giống như một nhà triết học, người đã vạch trần những ngụy biện của các nhà giả hình học, mặc dù lý thuyết xác suất, hơn cả một chủ đề của nghiên cứu toán học, là một câu hỏi được coi là logic.

Ngoài ra, chính sự phân loại của *Éléments* và công trình liên quan *Eclairsissement* cho thấy một vị trí trung gian cho lý thuyết này, nằm đâu đó giữa toán học và logic. Theo nghĩa này, một trong những lập luận thú vị nhất của phê bình là việc ông buộc tội các nhà lý thuyết xác suất về việc sử dụng các phép ngụy logic để chứng minh các kết quả của họ. Trong kỷ yếu thứ mười của *Opuscules*, d'Alembert coi lập luận này là ngụy biện:

1. Xác suất được mặt sấp trong lần tung đầu tiên bằng xác suất mặt ngửa trong lần tung đầu tiên.
2. Xác suất được mặt ngửa trong lần tung đầu tiên gấp đôi xác suất được mặt ngửa trong lần tung đầu và sấp trong lần tung thứ hai, hay ngửa trong lần đầu và ngửa trong lần thứ hai.
3. Như vậy xác suất được mặt sấp trong lần tung đầu tiên gấp đôi xác suất được mặt ngửa trong lần tung đầu và sấp trong lần tung thứ hai, hay ngửa trong lần đầu và ngửa trong lần thứ hai.

Và đây là chỉ trích của d'Alembert đối với lập luận này:

> Trong hai mệnh đề [1 và 2], thuật ngữ trung bình không giống nhau, vì trong mệnh đề thứ nhất, thuật ngữ trung bình có nghĩa là xác suất để được mặt ngửa sau lần tung đầu tiên trước khi thực hiện nó và trong mệnh đề thứ hai là xác suất được mặt ngửa trong lần tung đầu tiên trong sự so sánh với xác suất nhận được mặt ngửa hoặc mặt sấp trong lần tung thứ hai. Bây giờ, xác suất cuối cùng này (tức là nhận được mặt ngửa hoặc mặt sấp trong lần tung thứ hai) giả định rằng lần tung đầu tiên đã được thực hiện và nó đã ra mặt ngửa, do đó, xác suất cuối cùng này giả định rằng điều đầu (tức là nhận được mặt ngửa trong lần tung đầu tiên) không còn là một xác suất, mà là một sự chắc chắn.[^10]

[^10]: *... je dirai que dans cet argument le moyen terme n'est pas le même dans les deux Propositions. Car le moyen terme dans la premiere Proposition, est la probabilité d'amener pile au premier coup, avant d'avoir joué ce premier coup. Dans la seconde Proposition, le moyen terme est la probabilité d'amener pile au premier coup, comparée à la probabilité d'amener croix ou pile au second coup. Or cette derniere probabilité (celle d'amener croix ou pile au second coup) suppose que le premier coup est joué, & qu'il a donné pile, ainsi cette dernier probabilité suppose que la premiere probabilité (celle d'amener pile au premier coup) n'est plus une probabilité mais une certitude* ([3], pp. 20–21).

Các thuật ngữ của logic được sử dụng bởi d'Alembert trong đoạn văn này cho thấy rõ ràng giọng điệu phê phán của ông. Rất thú vị khi lưu ý rằng sự phản đối được đưa ra bởi nhà bách khoa toàn thư vào thời điểm này, mặc dù không hoàn toàn rõ ràng, đã dẫn đến khái niệm xác suất có điều kiện, vốn sẽ chỉ xuất hiện vào cuối những năm 1700, với công trình của Bayes.

Các lập luận thực nghiệm mà d'Alembert sử dụng như sự chỉ trích cho khả năng áp dụng tính toán xác suất vào các tình huống cụ thể trong các trò chơi may rủi có thể được truy nguyên từ định nghĩa của các phạm trù khả năng siêu hình và khả năng vật lý:

> Cần phân biệt cái nào là khả năng siêu hình và cái này là khả năng vật lý. Lớp đầu tiên bao gồm tất cả những thứ mà sự tồn tại của nó không có gì là vô lý, trong lớp thứ hai, không chỉ có điều kiện về sự tồn tại của nó không có gì là vô lý, mà còn phải không có gì quá phi thường và nằm ngoài tiến trình bình thường của các sự kiện. Một cách siêu hình ta có thể tung hai con xúc sắc đều ra hai mặt sáu một trăm lần liên tiếp, nhưng về mặt vật lý điều này là không thể, bởi nó chưa từng xảy ra và sẽ không bao giờ xảy ra.[^11]

[^11]: *C'est qu'il faut distinguer entre ce qui est métaphysiquement possible, & ce qui est possible physiquement. Dans la premiere classe sont toutes les choses dont l'existence n'a rien d'absurde, dans la seconde sont toutes celles dont l'existence non-seulement n'a rien d'absurde, mais même rien de trop extraordinaire, & qui ne soit dans le cours journalier des événemens. Il est métaphysiquement possible, qu'on amene rafle de six avec deux dez, cent fois de suite, mais cela est impossible physiquement, parce que cela n'est jamais arrivé, & n'arrivera jamais* ([3], p. 10).

Sự khác biệt giữa khả năng siêu hình và khả năng vật lý có một hậu quả nghiêm trọng từ quan điểm phân tích xác suất của một hiện tượng thực. Một ví dụ quan trọng là phân tích các lần tung đồng xu. Theo d'Alembert, để xác lập khả năng vật lý cần phải thực hiện các thí nghiệm, qua đó xác định xác suất xảy ra một kết quả nhất định. Liên quan đến vấn đề này, ông cũng lưu ý rằng sự xuất hiện của một kết quả nhất định nhiều lần thường làm cho sự xuất hiện của nó ít có thể xảy ra trong tương lai. Điều này, đến lượt mình dẫn đến rằng một dãy các lần tung đồng xu không còn đồng khả năng: Một dãy các lần tung gồm số lần ra mặt ngửa và mặt sấp gần như nhau sẽ có khả năng vật lý cao hơn dãy mà ở đó một kết quả ít hơn kết quả kia nhiều lần.

### 11. Kết luận

Như chúng ta đã thấy, một trong số các lập luận chỉ trích lý thuyết xác suất truyền thống là việc vạch trần một ngụy biện giả định, được thực hiện bởi d'Alembert vay mượn ngôn ngữ của các nhà logic học mà ông phê phán gay gắt. Chiến lược giải thích này không phải là nội tại cũng không phải là cơ hội: Chúng ta đã thấy cách d'Alembert, trong các phân loại của *Eléments de philosophie*, dẫn dắt lập luận xác suất đến bối cảnh của logic của phỏng đoán, do đó, đến một trong hai nhánh của logic mà ông đã xác định. Mặc dù trong *Eclairsissements*, ông bày tỏ sự ủng hộ tính ứng dụng của toán học vào nghệ thuật phỏng đoán, những lời chỉ trích về xác suất được phân tích ở đây cho thấy một sự không tin tưởng về khả năng đưa ra luận điểm này một cách cụ thể.

D'Alembert đã miễn cưỡng coi logic là một công cụ có thể được chuẩn bị để nói với con người cách suy luận trong tất cả các lĩnh vực kiến thức. Việc tính toán xác suất, được sắp xếp một cách mơ hồ giữa lĩnh vực logic và toán học, phải chịu những nghi ngờ giống như logic. Logic, được coi là nghệ thuật của lý trí, phải giới hạn bản thân trong việc cung cấp một vài hướng dẫn sơ bộ về cách suy luận:

> Điều này nằm trong việc quan sát chính xác sự phụ thuộc lẫn nhau [của sự thật], không dùng đến một gia phả sai để lấp đầy những khoảng trống nơi thiếu hồ sơ, cuối cùng, bắt chước những nhà địa lý, những người tỉ mỉ đưa ra các chi tiết của các khu vực đã biết, không sợ để lại những khoảng trống tương ứng với những vùng đất chưa biết.[^12]

[^12]: *Elle consiste à observer exactement leur dépendance mutuelle, à ne point remplir par une fausse généalogie les endroits où la filiation manque, à imiter enfin ces géographes qui, en détaillant avec soin sur leurs cartes les régions connues, ne craignent point de laisser des espaces vides à la place des terres ignorées* ([5], vol. I, p. 152).

D'Alembert dường như ngụ ý rằng nỗ lực áp dụng xác suất vào tự nhiên, giống như công việc của một nhà địa lý học không chuyên nghiệp, không đủ cẩn trọng trong việc đánh dấu những vùng đất chưa biết, những nơi mà sự không chắc chắn thống trị và lý luận chỉ có thể lấy được chút ít.

*(Nguồn: Lettera Mathematica 2, 185–192 (2015); dịch từ tiếng Ý sang tiếng Anh bởi Kim Williams)*

### Tài liệu

1. Bernoulli, D.: *Essai d'une nouvelle analyse de la mortalité causée par la petite vérole et des avantages de l'inoculation pour le prévenir*. Histoire et Mémoires de l'Académie des Sciences, 1760, parte 2, pp. 1–79 (1760).
2. Daston, L.: *Classical Probability in the Enlightenment*. Princeton University Press, Princeton, NJ (1988).
3. D'Alembert J.-B. L. R.: *Opuscules mathématiques*, t. II. Chez David, Paris (1761).
4. D'Alembert J.-B. L. R.: *Mélanges de litterature, d'histoire, et de philosophie*, t. V. Chatelain, Amsterdam (1767).
5. D'Alembert, J.-B.L.R.: *Oeuvres de d'Alembert*. A. Belin, Paris (1821).
6. Halley, E.: *An Estimate of the Degrees of the Mortality of Mankind, drawn from the curious Tables of the Births and the Funerals at the City of Breslau, with an Attempt to ascertain the Price of Annuities on Lives*. Philosophical Transactions of the Royal Society of London 17: 596–610 (1693).
7. Voltaire, F. M. A. de.: *Letters on the English*. Vol. XXXIV, Part 2: The Harvard Classics. P.F. Collier & Son, New York (1909–14).
