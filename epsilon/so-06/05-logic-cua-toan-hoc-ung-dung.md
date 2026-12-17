---
layout: epsilon_article
issue_slug: "so-06"
slug: "05-logic-cua-toan-hoc-ung-dung"
section: "Toán học ứng dụng"
title: "Logic của toán học ứng dụng"
author: "I. I. Blekman, A. D. Myshkis, Ya. G. Panovko (Dịch giả: Trần Tất Thắng)"
pages: "39–53"
year: 2015
lang: vi
permalink: /epsilon/so-06/logic-cua-toan-hoc-ung-dung/
---

*Bài viết này được chúng tôi trích từ "Toán học Ứng dụng", nhà xuất bản Khoa
học Kĩ thuật Hà Nội, 1985. Đây là bản dịch Việt ngữ của Trần Tất Thắng từ bản gốc
ở tiếng Nga của ba tác giả I. I. Blekman, A. D. Myshkis, và Ya. G. Panovko (độc
giả có thể đối chiếu thêm với tựa tiếng Anh của sách là “Mechanics and Applied*

Mathematics: Logics and Special Features of the Applications of Mathematics").

## Phương hướng ứng dụng và lý thuyết trong phát triển toán học
## Hai nguồn toán học cơ bản

Phương hướng ứng dụng và lý thuyết: Vị trí hiện nay của toán học ứng dụng sẽ trở nên rõ ràng
hơn nếu như theo dõi sơ bộ con đường phát triển của bản thân toán học. Rõ ràng là động lực phát
triển của toán học có hai nguồn cơ bản tồn tại một cách khách quan. Một là nguồn bên ngoài do
việc cần thiết phải dùng các phương tiện toán học để giải những bài toán nằm ngoài phạm vi
toán học, các bài toán của các khoa học khác, cả kỹ thuật, kinh tế, ... chính đây là nguồn đầu tiên
về mặt lịch sử. Nguồn thứ hai là nguồn bên trong do việc cần thiết phải hệ thống hóa các sự kiện
toán học đã khám phá được, giải thích các mối liên hệ giữa chúng với nhau, hợp nhất chúng lại
bằng các quan niệm khái quát lý luận, phát triển lý luận đó theo các quy luật bên trong nó, chính
nguồn này ở thời điểm đó đã dẫn tới chỗ tách toán học thành một khoa học. 1
Tất nhiên đôi khi cũng khó phân giới các nguồn này. Ví dụ những nguồn thúc đẩy nảy sinh do
việc áp dụng các phương pháp của một lĩnh vực toán học và một lĩnh vực khác 2 đôi khi lại rất
giống các nguồn thúc đẩy thâu nhận được khi áp dụng các phương tiện toán học ở ngoài phạm vi
của toán học. Mặt khác, việc hệ thống hóa có thể là do có những nhu cầu thực tiễn trực tiếp.
Vì vậy có thể là mạo hiểm nếu xác định quá chi tiết về ranh giới giữa hai nguồn đó. Tuy nhiên
những đặc điểm của các nguồn đó và ảnh hưởng của chúng trong đại bộ phận các trường hợp vẫn
dễ dàng nhận thấy được. Hai phương hướng phát triển của toán học ứng với hai nguồn đó được
gọi là phương hướng ứng dụng và phương hướng lý thuyết (thuần túy).
Xin nhấn mạnh là ở đây muốn nói về những ảnh hưởng chiếm ưu thế trong việc xây dựng và phát
triển của các phương pháp toán học, của các khái niệm và những khẳng định. Còn đối với bất kỳ
1

Trong lời giới thiệu cho một cuốn sách phổ biến nổi tiếng của R.Courant và G.Robbins [28] đã nói: “Rõ ràng là
sự vận động đi lên trong lĩnh vực toán học là do sự xuất hiện những nhu cầu mà ở mức độ nhiều hay ít đều có mang
một tính chất thực tiễn. Nhưng một khi đã xuất hiện thì sự vẫn động ắt phải có những khuôn khổ nội tại của nó và
vượt ra ngoài phạm vi của tính hữu ích trực tiếp. Chính vì vậy sự biến đổi hoàn toàn một khoa học ứng dụng thành
khoa học lý thuyết đã thấy trong lịch sử cổ đại và ở ngày nay cũng không phải ở mức độ kém hơn: Người ta đã thừa
nhận sự đống góp của các kỹ sư và các nhà vật lý vào toán học hiện đại.”
2
Ví dụ áp dụng giải tích và toán học
bản chất toán học nào đã được xây dựng thì vấn đề nó thuộc phương hướng nào - lý thuyết hay
ứng dụng - thường là vô nghĩa. Nên quy phương pháp Bubnov - Galeckin hoặc khái niệm hàm
delta của Dirac, hoặc công thức của Taylor thuộc về phương hướng nào? Chỉ có thể trả lời được
những câu hỏi đó nếu muốn nói về lịch sử phát sinh các khái niệm đó hoặc về nhưng hoàn cảnh
cụ thể trong đó đã bắt gặp chúng. Đúng là một số chương như đại số đồng điều chẳng hạn thì
hiện nay hoàn toàn thuộc về phương hướng lý thuyết và một ít vấn đề như phương pháp chọn xác
suất xác định khả năng thực tiễn của sự kiện, khái niệm về tính hội tụ thực tiễn hay vô hạn thực
tiễn thì hiện thời hoàn toàn thuộc về phương hướng ứng dụng (ở đây không phải ngẫu nhiên mà
có các từ “hiện nay, hiện thời”).

## Giai đoạn đầu của phát triển toán học

Ở những giai đoạn phát triển sớm của toán học thì hai phương hướng này có thể thấy được đặc
biệt rõ nét. Bởi vì lúc đấy các phương hướng này tác động lẫn nhau tương đối yếu nên thậm chí
còn có thể nói được đó là hai ngành toán học hầu như tách biệt nhau - toán học ứng dụng và toán
học lý thuyết (thuần túy).
Ví dụ toán học cổ Ai Cập công nhiên là toán học ứng dụng, nó liên hệ trực tiếp với việc đo đạc
ruộng đất, tính toán thể tích các bình, tính đếm thực tiễn, tính thời gian (nói riêng là để dự đoán
nhật thực và nguyệt thực), ... Toán học ở Mehico cổ đại và ở một số các dân tộc khác cũng có
tính chất ấy. Toán học thuần túy có lẽ phát sinh lần đầu tiên ở Cổ Hy Lạp liên hệ với khoa học
ngụy biện và tách hẳng khỏi toán học ứng dụng. 3 Chính khoa học Cổ Hy Lạp đã đề ra phương
pháp suy diễn trong việc xây dựng lý thuyết. Theo phương pháp này thì mọi khẳng định trong
lĩnh vực này hay khác đều có thể bằng những phương pháp khác của logic hình thức mà suy ra từ
một số những khẳng định không chứng minh được gọi là tiên đề (chẳng hạn xem [30]). Kể từ đó
phương pháp trình bày này được gọi là một trong những nét tiêu biểu quan trọng nhất của toán
học (nếu không phải là một nét duy nhất). Tính chặt chẽ của phương pháp suy diễn đã gây được
một số ấn tượng mạnh mẽ cho những thế hệ sau đến nỗi đã có những ý đồ (nói thêm là không
thành) gắn hình thái suy diễn chặt chẽ cho các lĩnh vực tri thức khác. Ý đồ ấy thậm chí đã có cả
triết học (“Đạo đức học” của B.Spinoza).
Xin lưu ý một tình tiết đáng chú ý là từ đó khoa học cổ Hy Lạp đã tiếp cận khái niệm vô hạn,
tình tiết đó về sau đã được xóa bỏ và rồi lại được tái sinh ở mức cao hơn chỉ ở các công trình
về logic toán học của thế kỷ XX. Khoa học cổ Hy Lạp không thừa nhận tính vô hạn thực tại và
không thể tìm thấy ở một phát biểu toán học nào thời đó điều mà hiện nay được gọi là một tập
hợp vô hạn hoặc một quá trình vô hạn. Một ví dụ tiêu biểu mệnh đề mà hiện nay được phát biểu
là: “Tập hợp các số nguyên tố là vô hạn” thì Euclide phát biểu đại để là: “Nếu cho một tập hợp
nào đó (hiểu ngầm là hữu hạn) các số nguyên tố thì còn ít nhất một số nguyên tố nữa” . Ở đây có
3

Về điểm này F.Klein [29, tr. 146 147] đã viết rõ “Nếu bắt đầu từ những người Hy Lạp cổ thời ta sẽ thấy có sự
phân giới rõ rệt giữa toán học thuần túy và toán học ứng dụng từ thời Paton và Aristotel. Thuộc toán học thuần túy
trước hết có phép dựng hình Euclide quen thuộc. Thuộc toán học ứng dụng đặc biệt có các phép toán về số gọi là
logistic ($$\lambda\omicron\gamma\iota\sigma\tau\iota\kappa\eta$$ — nghệ thuật tính toán). Ở đây toán học ứng dụng khá bị thành kiến coi thường và trong nhiều trường hợp
vẫn còn đến tận ngày nay, nhưng đại bộ phận chỉ thấy ở những người tự mình không biết tính toán. Tình hình này của
logictic có thể phần nào do nó được phát triển trong mối liên hệ với lượng giác và với những nhu cầu đo đạc thực
tiễn ruộng đất mà thời xưa là do những người làm những nghề không được cao quý lắm thực hiện. Tất nhiên nó lại
đã được phục hồi một phần nào là do nếu thiếu nó thì không thể làm được khoa học khác, tuy có giống như trắc địa
nhưng lại ngược với nó ở chỗ luôn luôn được coi là một trong những khoa học cao quý nhất: Đó là thiên văn học”.
thể thấy có sự tương tự trực tiếp với khái niệm tính tiếp tục được không hạn chế là khái niệm mà
một trong những phương hướng hiện đại của logic toán đã được thừa nhận là thay thế khái niệm
tính vô hạn thực tại.
Mọi người đều biết rằng không thừa nhận tính vô hạn thực tại sẽ kéo theo những khó khắn nhất
định về mặt logic (về điểm này ta nhớ lại những ngụy biện của Zenon) mà người Hy Lạp nói
chung đã thấy rõ khi họ nhận xét rằng không gian và thời gian có thể phân chia được vô hạn
nhưng về mặt hiện thực thì không thể phân chia được vô hạn như vậy. Dưới đây sẽ còn thấy rằng
thừa nhận vô hạn thực tại còn kéo theo những khó khăn không những lớn hơn về mặt logic mà
còn cả những khó khăn thực tiễn nữa.
Những biểu hiện cao nhất về tính chặt chẽ trong toán học cổ Hy Lạp là lý thuyết các tỷ lệ và
phương pháp vét cạn của Evdocs tương tự như lý thuyết tương tự như lý thuyết hiện đại về số
thực và phương pháp chuyển qua giới hạn nhưng khác ở chỗ là ở người Hy Lạp không thấy nói
đến những tập hợp vô hạn các quá trình vô hạn. 4
Tuy nhiên cùng với những kiệt tác này về tính chặt chẽ, trong logic của toán học Hy Lạp còn có
cả những lỗ hỗng mà theo quan điểm hiện nay thì quá rõ ràng. Ví dụ những định nghĩa ban đầu
về các khái niệm điểm, đường thẳng, ... thực chất không phải là các định nghĩa (“điểm là cái
không có bộ phận, ...” ) và về sau đã không được nhắc tới nữa. Các tiền đề chỉ bao hàm các mối
tương quan giữa các đại lượng nhưng không phải tất cả các mối quan hệ đã được dùng đến. Hoàn
toàn không có những định nghĩa và các tiên đề liên quan tới khái niệm thứ tự các điểm trên một
đường thẳng hoặc trên một đường tròn, tức là khái niệm này dường như thuộc về số các từ (giống
như “cho trước”, “người ta cho” , ...) được ngầm hiểu khi xây dựng lý thuyết. Ngoài ra điều đáng
chú ý là những người Hy Lạp đã tính toán chiều dài, diện tích, thể tích của các đường thẳng, các
hình, các vật thể khác nhau và đôi khi khá phức tạp những vấn đề về bản thân sự tồn tại độ đo ấy
thì lại không được đặt ra, ...
Trong khi đó người Hy Lạp (Archimede nói riêng) đã dùng cả các phép chứng minh dựa trên
những tương tự một cách máy móc, song những phép chứng minh ấy bị coi là không chặt chẽ,
chỉ có tính chất chuẩn bị, và những khẳng định thu nhận được nhất thiết về sau phải được chứng
minh một cách chặt chẽ (chúng tôi sẽ còn quay lại khái niệm tính chặt chẽ trong toán học).
Có lẽ sự tách biệt rõ nét giữa toán học thuần túy và toán học ứng dụng cũng là nét tiêu biểu cho
các nước đạo Hồi thời Trung cổ. Ở đây lý thuyết và thực tiễn giải các phương trình đại số cũng
như giải tích tổ hợp ngày càng ăn nhập sâu vào toán học thuần túy, nói riêng, những phát minh
toán học lớn hồi đó như các hệ số nhị thức, các công thức giải phương trình bậc 3 và bậc 4 thì
hoàn toàn thuộc về toán học thuần túy.

4

Không loại trừ một việc là do chính đã phát hiện được rất sớm những khó khắn liên quan tới những đại lượng
vô ước nên đã khiến người Hy Lạp không phát triển nghiên cứu các phép toán về số mà trong những thời đại trước
đã đạt được những thành tựu đáng kể ở Phương Đông. Thay vào đó họ đã đi tìm phương hướng trong con đường rối
ren của hình học tiên đề thuần túy. Thế là bắt đầu một trong những nỗ lực mò mẫn kỳ lạ trong lịch sử khoa học và có
thể ở đây những khả năng sáng chói đã bị nhỡ nhằng. Hầu như trong hai thiên niên kỷ ảnh hưởng của truyền thống
hình học Hy Lạp đã kìm hãm sự tiến hóa tất yếu của quan niệm về số và về phép tính bằng chữ mà sau này đã trở
thành nền tảng của khoa các học chính xác [28, Lời giới thiệu]

## Phục hưng khoa học

Với giai đoạn đầu của thời kỳ Phục hưng khoa học, tình hình đã thay đổi về cơ bản, từ những
công trình của G.Galilei, I.Kepler và của các nhà khoa học khác. Đối với họ, toán học là phương
tiện tư duy toán học đã trở thành một trong những vũ khí chính của khoa học tự nhiên. Áp lực
mạnh mẽ của khoa học tự nhiên đã có tác dụng rất tốt đối với sự phát triển của toán học. Trong
những thế kỷ XVI - XVIII cả hai phương hướng ứng dụng và lý thuyết đã liên tục tác động lẫn
nhau. Một khung cảnh điển hình là sự ra đời và phát triển của khái niệm toán học phục thuộc vào
những bài toán của khoa học tự nhiên hay của hình học (lúc đó những ứng dụng vào hình học
ít được phân biệt với những ứng dụng vào cơ học hay quang học), và sau khi khái niệm đó đã
được xây dựng thì chẳng bao lâu nó đã có một cuộc sống độc lập và tiếp tục được phát triển theo
những quy luật nội tại của toán học. Một số những kết quả của sự phát triển “thuần túy” đó lại
được áp dụng vào khoa học tự nhiên và điều này lại làm xuất hiện những khái niệm và bài toán
toán học nữa. Ví dụ rõ ràng và mọi người đều biết về sự phát triển ấy là việc hình thành các phép
tính vi phân và tích phân.
Trong thời “hoàng kim” này của phát triển toán học một cách hài hòa thì sự tách biệt và hơn nữa,
sự đối lập giữa toán học thuần túy và toán học ứng dụng trở nên mất hết cả ý nghĩa. Có được
điều đó cũng còn là do các nhà khoa học lớn thời kỳ đó như N.Newton, L.Euler, J.Lagrange và
những người khác không chỉ là các nhà toán học mà còn là nhà vật lý, các nhà cơ học nữa. Trong
các công trình của mỗi nhà khoa học đó đã phát triển cả phương hướng lý thuyết lẫn phương
hướng ứng dụng của toán học.

## Thời kỳ thống trị của phương hướng lý thuyết tập hợp

Thời kỳ quá độ sang giai đoạn tiếp sau đã kéo dài nhiều thập niên và vì vậy chỉ có thể quy ước
cho rằng thời gian bắt đầu thời kỳ đó là thế kỷ XIX. Nó liên hệ với hàng loạt các công trình xuất
sắc nhất về lý thuyết tập hợp (G.Cantor) và lý thuyết hàm (K.Weierstrass), về xây dựng các cấu
trúc đại số trừ tượng đầu tiên và phân tích các tiên đề hình học. Các công trình nổi tiếng và tiến
bộ sâu sắc thời kỳ đó đã biến một bộ phận đáng kể của toán học thành một khoa học thống nhất
có những yêu cầu thống nhất về các định nghĩa, các khẳng định và các phép chứng minh và có
những tiêu chuẩn thống nhất về tính chặt chẽ.
Nguyên nhân chủ yếu của giai đoạn quá độ này là do cuối thời kỳ trước trong toán học đã tích lũy
nhiều sự kiện, đã ra đời hàng loạt các lý thuyết không thống nhất với nhau và không có những cơ
sở lập luận vững chắc là điều có thể phát triển những lý thuyết đó một cách tin tưởng. Sự phát
triển tiếp sau của các bộ môn giải tích trong đó đã tự phát ra đời phương pháp dựa trên việc áp
dụng vô hạn thực tại - các chuỗi vô hạn, những đại lượng vô cùng bé - đã đòi hỏi phải xác định
rõ ràng những khái niệm về hàm số và về việc chuyển qua giới hạn, điều đó tất nhiên đã kéo theo
sự ra đời của lý thuyết số thực và lý thuyết các tập hợp số, ... Quan điểm lý thuyết tập hợp đã cho
phép phát biểu được rõ nét khái niệm nhóm, môt khái niệm quan trọng nhất trong đại số học và
đã dẫn tới một kết cấu logic của hình học thỏa mãn những người đương thời. 5
5

Như P.S.Aleksandrov đã viết trong lời nói đầu của cuốn sách [31]: “Lý thuyết tập hợp và những ứng dụng gần
gũi nhất của nó không những chỉ hình thành một đối tượng nghiên cứu mới của toán học, ý nghĩa của lý thuyết tập
hợp dường như vô cùng to lớn vì nó đưa ra một phương pháp tổng hợp mới bao trùm nhanh chóng toàn bộ toán
học”. Tất nhiên ở đây là nói về toán học thuần túy.
Như vậy bước chuyển tiếp trong toán học sang quan điểm lý thuyết tập hợp dựa trên cơ sở, như
hiện nay vẫn nói một cách khoan dung của lý thuyết tập hợp ngây thơ 6 là sự cần thiết và vì vậy
là tiến bộ. Trong khi đó việc sắp xếp thứ tự các cơ sở của khoa học, những khả năng mới và to
lớn đã khám phá được qua việc đó, nói riêng những khả năng khá mạnh mẽ của sự tương tác giữa
các bộ môn khoa học khác nhau 7 đã thực sự nâng cao vai trò của phương hướng lý thuyết trong
toán học mà trong giai đoạn này (kéo dài mãi tới chiến tranh thế giới thứ hai) đã chiếm ưu thế và
quyết định phong cách của toàn bộ toán học nói chung.
Còn đối với phương hướng ứng dụng thì nó tiếp tục được phát triển trước hết trong mối liên hệ
với sự phát triển của vật lý học và cơ học thiên thể song có lẽ ở đây không có một bước ngoặt
nào cả. Thời kỳ này đã mở ra những con đường ứng dụng mới, chẳng hạn như đại số vector và
giải tích, đại số tenxơ và giải tích và về sau còn có cả phép tính toán tử, lý thuyết hàm suy rộng,
... nhưng bản thân tính chất của những ứng dụng thì trong một thời gian nào đó về nguyên tắc
vẫn như cũ. Bộ máy toán học cổ điển kết hợp với những quan niệm sâu xa về mặt vật lý đã dẫn
tới chỗ thực hiện được nhiều khám phá nổi tiếng, như người ta vẫn viết trong các sách phổ biến
rằng “đầu nhọn của ngòi bút” những ví dụ loại này được mọi người biết đến rộng rãi là sự tiên
đoán về các sóng điện từ của C.Maxwell, việc khám phá ra các hành tin Neptun và Pluton, sự
tiên đoán của P.Dirac về Positron, ... Trên cơ sở này đã ra đời một trong những lĩnh vực quan
trọng nhất của khoa học ngày nay là vật lý lý thuyết.
Những thành tựu của phương hướng lý thuyết, việc xây dựng một mức chặt chẽ thống nhất cho
toàn bộ toán học đã dẫn tới phương hướng giải các bài toán toán học ra đời trong những ứng
dụng cũng ở mức chặt chẽ của phương hướng lý thuyết. Biểu hiện rõ nhất của khuynh hướng này
thấy ở D.Holbert và A.M.Liapunov mà chúng tôi sẽ nói chi tiết sau. Trong một số các trường
hợp, khuynh hướng này đã tỏ ra có thể thực hiện được và ngoài ra điều đó đã dẫn tới tính đối
ngẫu khi giải một bài toán ứng dụng nói chung bởi vì việc đặt bài toán và biểu thị phép giải
được tiến hành ở mức chặt chẽ vật lý (những cố gắng trong việc tiên đề hóa từng chương riêng lẻ
của vật lý trên cơ sở lý thuyết tập hợp dường như không thành công cho nên ở đây không thể
tránh khỏi mực chặt chẽ vật lý) những phép giải toán học lại được thực hiện ở mức chặt chẽ toán
học (sự phân biệt này chính là đặc trưng cho thời kỳ này bởi vì ở thời kỳ “hoàng kim” thì các
mức chặt chẽ rất gần nhau nếu không phải trùng nhau). Trong những trường hợp phức tạp hơn
cũng như khi các nhà vật lý giải những bài toán toán học ứng dụng thì trong phép giải thường có
những luận cứ về vật lý, song các nhà toán học thì coi phép giải như vậy là không được đầy đủ
và tìm cách thay nó bằng phép giải hoàn toàn đạt mức chặt chẽ “Weierstrass”. Thế là có một sự
phân đôi nữa về “nghề nghiệp” giữa những yêu cầu về mức chặt chẽ của phép giải một bài toán
ứng dụng của các nhà toán học và các nhà ứng dụng.
Góp phần vào việc phân đôi này còn có thể có mặt các phép tính toán mà mọi người đều biết là
hầu như không bao giờ thực hiện được đầy đủ ở mức chặt chẽ “Weierstrass”. Song rút ra khỏi
những ứng dụng truyền thống của Euler và của những nhạc trưởng khác trong thời kỳ “hoàng
kim” các nhà toán học của phương hướng lý thuyết tập hợp đã ngừng việc tính toán và hoạt động
này được đặt ra các nhà thiên văn học, các nhà pháo binh, ... cũng như cho một nhóm không lớn
6

Nó đối lập với một quan điểm hiện đại hơn dựa hoàn toàn vào các phương pháp của logic toán.
Ví dụ chỉ dựa trên cơ sở lý thuyết tập hợp mà đã đưa ra cách lập luận theo tiên đề cho lý thuyết xác suất ở mức
các lĩnh vực khác của toán học thuần túy. Những thành tự này đã dẫn tới một số các quan điểm cực đoan, ví dụ
F.Doob [32, tr.7] đã viết: “Lý thuyết xác suất chỉ là một ngành của lý thuyết độ đo và khác ở chỗ nó đặc biệt chú ý tới
một số các khái niệm chuyên môn của lý thuyết ấy và ở lĩnh vực ứng dụng đặc biệt của nó”. Có lẽ trên cơ sở đó cũng
có thể nói được rằng văn học là một ngành ngôn ngữ học “khác ở chỗ nó đặc biệt chú ý tới, ...”
các chuyên gia tính toán là những người được coi là đứng ở một chỗ nào đó giữa các nhà khoa
học và các kỹ sư. Những thành tựu mà đại bộ phận các nhà toán học đạt được trong lĩnh vực này
đã không được coi trọng và trong mọi trường hợp chúng bị coi là hoàn toàn không so sánh được
với những thành tựu đáng ngạc nhiên của phương hướng mới.
Hoàn toàn mới gần đây, trong những bài giảng của một trong những nhà đại số học nổi tiếng đã
có nhấn mạnh một cách hệ thống đến sự khác nhau chủ yếu giữa khoa học và “tính toán” 8 .
Xin lưu ý là về sau, khi toán học tính toán đã trở thành mốt rồi thì lại diễn ra sự phân tầng tiếp
sau: Theo cách diễn tả hóm hỉnh của R.S.Guter [1, tr.13] thì “những người làm việc trong lĩnh
vực toán học tính toán chia thành những người chứng minh tính hội tụ của các quá trình tính
toán và sự tồn tại của nghiệm và những người áp dụng các quá trình tính toán và tìm lời giải”.
Chính những người sau đã trực tiếp phục vụ hữu ích cho các khoa học ứng dụng.
Còn đối với mức chặt chẽ đạt được dựa trên cơ sở lý thuyết tập hợp ngây thơ và trong giải tích
toán thì dựa trên lý thuyết giới hạn mô tả bằng cái gọi là ngôn ngữ - $$\epsilon$$ 9 thì dường như nó thực
tiễn đã thu hút được tất cả các nhà toán học. Đúng là cũng có những người “không hài lòng”
(ví dụ L.Brauer, G.Weyl, ...) nhưng trong hoạt động thực tiễn thì họ cũng sử dụng mức chặt chẽ
ấy. Ở chỗ này chỗ khác nơi chân trời cũng đã có thấy những mâu thuẫn trong lý thuyết tập hợp
nhưng đại bộ phận các nhà toán học chỉ thấy đó chỉ là chuyện buồn cười không đáng khó chịu
bởi vì nó chỉ đụng đến những con ngáo ộp không ai cần đến như tập hợp của tất cả các tập hợp,
hoặc tập hợp của tất cả các tập hợp không chứa chính nó, ... Cuộc thảo luận về tiền đề chọn (tiên
đề Zermelo) đã kết thúc với thỏa thuận rằng để tránh được nó, nếu có thể, thì trong trường hợp
ngược lại phải chỉ ra rõ ràng việc áp dụng nó, tất nhiên nếu nghĩ cẩn thận thì sự thỏa thuận đó quả
là có ngây thơ vì dường như những chỉ dẫn như vậy có làm thay đổi một cái gì đó. Trong những
năm gần đây trong những công trình về toán học thuần túy, tiên đề chọn có được sử dụng quá
rộng rãi, thậm chí những mệnh đề được chứng minh bằng tiên đề đó đã được ứng dụng một cách
có hệ thống, điều đó khiến người ta có ấn tượng khá rõ ràng là có sự tùy tiện đối với tiên đề đó.
Những thành tựu của những phương hướng lý thuyết tập hợp, ngôn ngữ và phương pháp của nó
đã trở thành quen thuộc đối với một vài thế hệ các nhà toán học và đã tạo ra một quan niệm về
mức chặt chẽ đạt được dường như tuyệt đối. Nhiều nhà toán học (và nhất là những người không
phải là toán học) hiện nay vẫn có thói quen tin tưởng vào tuyệt đối và chỉ đưa vào toán học những
mệnh đề được chứng minh “chặt chẽ tuyệt đối”, những bài toán được đặt ra một cách “chặt chẽ
tuyệt đối”, ...
8

Cuốn sách hữu ích của C.Lanczos [33] đã bắt đầu bằng những lời như sau: “Trong nhiều năm tác giả đã nghiên
cứu các lĩnh vực của giải tích toán là những lĩnh vực trước hết được sự quan tâm của các kỹ sư và các nhà vật lý học.
Việc lĩnh vực này của toán học làm việc trong suốt thế kỷ XIX không được chú ý như những công trình cổ điển của
giải tích có lẽ là kết quả của một quan niệm sai lầm về mặt lịch sử. Cho mãi tới thời Gauss và Legendre, các phương
pháp làm việc của giải tích mới thu hút được sự chú ý của các nhà toán học nổi tiếng. Phát minh về lý thuyết giới
hạn đã làm thay đổi tình hình. Kể từ thời gian đó việc đưa ra một quá trình xấp xỉ vô hạn để có thể xác lập được tính
đúng đắn của các kết quả giải tích xác định độc lập với việc quá trình áp dụng đó có được thực hiện trong bài toán
hay không, đã được coi là thỏa đáng. Kết quả là đã dần dần phân cách toán học thuần túy và toán học ứng dụng và
như vậy là ta có các nhà giải tích thuần túy phát triển tư tưởng của họ trong thế giới trong thế giới kết cấu thuần túy
lý thuyết và các nhà giải tích số là những người chuyển các quá trình giải tích thành các phép tính toán trên máy.”
9
Cách nói “Đối với một $$\epsilon > 0$$ bất kỳ tìm được số n”, “với bất kỳ $$\epsilon > 0$$, tìm được $$\delta$$” đã trở thành quá quen thuộc
đến nỗi chữ $$\epsilon$$ biến thành dấu hiệu dường như chỉ mức chặt chẽ “Weierstrass”.

## Quan điểm về hiện đại

Trong lời giới thiệu đã có nói về nét “đặc thù toán học” trong giai đoạn hiện nay, một giai đoạn
có liên hệ với sự mở rộng một cách mạnh mẽ ngoại vi và khối lượng của những ứng dụng toán
học và mặt khác với sự xuất hiện và phát triển kỹ thuật tính toán điện tử là cái đã làm tăng nhiều
lần tính hiệu lực của các ứng dụng đó. Rõ ràng là ngay cả bên trong toán học trong những năm
gần đây cũng đã có những thành tựu xuất sắc, về sau chúng tôi sẽ nói tới một số những thành tựu
đó. Song nếu xét sự phát triển của khoa học chẳng hạn như trong 30 năm lại đây theo lập trường
của nền văn minh nói chung thì những thành tựu “bên ngoài” của toán học sẽ thấy là lớn hơn
nhiều. Nói cách khác, hiện nay chính sự phát triển của phương hướng ứng dụng trong toán học
(xét trong tất cả những biểu hiện của nó) đã trở nên trội hơn. Rõ ràng là trong thập niên tới đây,
ưu thế này sẽ được bảo đảm và thậm chí sẽ còn được đẩy mạnh nữa.
Điều đó cho phép nói được rằng sau những giai đoạn phát triển của toán học mà đã có thể quy
ước gọi được là giai đoạn tiền hy Lạp, giai đoạn Hy Lạp, phục hưng và giai đoạn lý thuyết tập
hợp, ta đã bước sang một giai đoạn mới về chất của việc “toán học hoá tổng quát”. Có thể quy
ước đánh dấu giai đoạn đầu của thời kỳ này là từ những năm 40 của thế kỷ XX (thời gian xây
dựng những máy tính điện tử đầu tiên). Bước chuyển mình về chất trong toán học đã và đang kéo
theo những biến đổi về chất trong nhiều lĩnh vực của khoa học tự nhiên, kỹ thuật, của các khoa
học và đời sống xã hội.
Nếu dùng các thuật ngữ trong lịch sử phát triển xã hội thì có thể gọi giai đoạn hiện nay là giai
đoạn “lưỡng quyền” (trong thời kỳ quá độ sang giai đoạn dân chủ).
Một mặt toán học của phương pháp lý thuyết tập hợp vẫn tiếp tục phát triển. Sự kết hợp, phát
triển và hình thành những quan niệm mới của đại số học, của tôpô đại cương và tôpô đại số, của
giải tích cổ điển và giải tích hàm, của lý thuyết hàm và hình học đã cho phép xây dựng được
những chương mới, chín muồi của toán học, cho phép tiến hành những khái quát suy rộng và tìm
ra những phương pháp mới cho các bài toán cũ và đã giải được nhiều những bài toán đó, cho
phép nêu lên các lớp những bài toán mới đáng chú ý. Một sự kiện nổi bật là việc xây dựng giáo
trình “Cơ sở toán học” gồm nhiều tập của N. Bourbaki, mục đích của giáo trình này là xây dựng
một cơ sở tổng quát, một nguồn tư liệu bằng một ngôn ngữ thống nhất để có thể tiếp tục phát
triển được toán học theo lý thuyết tập hợp. 10 N. Bourbaki còn chưa đề cập đến nhiều chương
của toán học (nhưng thật đã vĩ đại!) và rất có thể cả những chương ấy sẽ không tránh được sự
“Bourbaki hoá”. Hiện nay khuynh hướng này của toán học thuần tuý đang vang lên một thanh
điệu lất át các thanh điệu khác.
Tuy nhiên trong những thập niên gần đây người ta còn thấy cả những mặt yếu của khuynh hướng
này. 11 Điều đó biểu thị theo hai tuyến – logic toán và những ứng dụng. Tuy nhiên , như đã thấy,
chúng lại có liên hệ với nhau. Trước hết, tính chặt chẽ “tuyệt đối” của lý thuyết tập hợp ngây thơ
và những lý thuyết lấy nó làm cơ sở dường như không hoàn toàn là tuyệt đối và điều này có thể
thấy được từ những luận cứ chung nhất vì nó không thể không cần đến các nhà logic học. Không
phải mọi người đều nghĩ rằng ở lý thuyết tập hợp ngây thơ không có một hệ thống hợp lý các tiên
10

Chi tiết xem [34].
W.Spohn đã nói về sự nguy hiểm đối với toán học hiện đại và xu hướng nghiêng về phía các chương trừu tượng
nhất và kết luận rằng : “Hãy để cho toán học quay về hướng phát triển chính của nó để nó có thể trở thành của cải
chung của mọi người và chiếm một vị trí thích đáng với nó với tinh cách một lực lượng thống trị trong xã hội của
chúng ta”.
đề làm cơ sở và nó chỉ dựa vào sự “dễ thấy” và những đường ngăn cấm tuỳ tiện, ví dụ được phép
coi tập hợp tất cả các số tự nhiên là có lực lượng nhưng cấm không được coi tập hợp tất cả các
số thứ tự (siêu hạn) hay tập hợp tất cả các bản số là có lực lượng. Việc phân tích của các nhà
logic về hệ thống các tiên đề của lý thuyết tập hợp, một hệ thống đã đưa ra một thứ tự nào đó, đã
chứng minh rằng một số các lập trường quan trọng nhất “tự nó đã được giải quyết” (ví dụ tiên đề
chọn) mà thực ra có thể hoặc chấp nhận hoặc không và điều đó có thể dẫn tới sự cùng tồn tại
bình đẳng các “môn toán học lý thuyết tổng hợp” khác nhau, không tương đương với nhau tựa
như các môn hình học khác nhau vậy. Sự độc lập của giả thiết continum với các tiên đề khác của
lý thuyết tập hợp được phát hiện tròn các công trình của K. Gidel và P. Cohen (1960) cond có
hiệu lực hơn : nó có nghĩa là khi xây dựng một lý thuyết như vậy thì hoặc có thể chấp nhận giả
thiết này như là một tiên đề bổ sung, hoặc chấp nhận một khẳng định trái ngược như một tiên đề,
nhưng từ đó suy ra rằng vấn đề giả thiết continum “thực ra” có đúng hay không lại là vô nghĩa !
(xem vấn đề này ở [39]). Nói riêng, phát kiến nổi tiếng này đã chứng minh rằng khái niệm tồn tại
mà lý thuyết tập hợp ngây thơ bám chắc vào thực ra không phải tự nó đã được giải quyết.
Song theo quan điểm đang được phát triển thì điều còn quan trọng hơn là mặt yếu ớt của toán học
lý thuyết tập hợp đối với những ứng dụng. Chúng ta sẽ không than phiền rằng tất cả những khẳng
định của nó đều thuộc cái ngẫu nhiên khi một bài toán ứng dụng đã được chuyển hoàn toàn sang
ngôn ngữ toán học. Điều tồi hơn là trong nhiều trường hợp, điều khẳng định về nghiệm chỉ có
tính chất thuần tuý về tồn tại, tức là chứng minh được định lý về sự tồn tại của nghiệm chứ trong
định lý đó không hề nói gì đến việc nghiệm đó có thể tìm thấy một cách chính xác hay xấp xỉ.
Mặc dầu đôi khi kết cấu của nghiệm có thể suy ra được từ phép chứng minh định lý nhưng điều
này thường gây thất bại, cho nên, nói vui một chút thì người ứng dụng giống như ở vào hoàn
cảnh của một người đàn ông đã đăng ký kết hôn với một người phụ nữ mà anh ta chưa hề được
trông thấy và cũng không biết nàng ở đâu nữa. Theo cách nói rất đúng của H. Weyl thì “Toán học
là một kho tàng khổng lồ trong bản vị tiền giấy”. [40, tr. 106]. Trong nhiều trường hợp, kết cấu
được coi là kết quả thực hiện một quá trình vô hạn này hay khác mà không phân tích phép xấp xỉ
hữu hạn của nó. Nếu như công thức xấp xỉ dùng để giải có kèm theo sự đánh giá về sai số thì, trừ
những trường hợp quá giản đơn hoặc những ví dụ được lựa chọn đặc biệt để giảng dạy, sự đánh
giá ấy thường không áp dụng được hữu hiệu trong những ví dụ cụ thể hiện thực (ấy là chưa nói
rằng trong đại bộ phận các đánh giá lại có tính chất gần đúng và bao gồm cả những nhân tử hằng
số chưa biết). Những tính toán hằng số, nhất là trên máy tính điện tử có phần đóng góp của nó
bởi vì thực hiện sự đánh giá “tuyệt đối chặt chẽ” về ảnh hưởng của việc làm tròn số trong những
phép tính cồng kềnh tỏ ra lại rất khó khăn và vì vậy sự đánh giá này thực tế chưa hề bao giờ được
làm cả.
Những tiêu chuẩn cứng ngắc về mức độ chặt chẽ của toán học lý thuyết hiện đại đã dẫn tới chỗ
làm trì trệ không đáng mong muốn đối với việc nghiên cứu các khái niệm toán học mà thoạt đầu
không thoả mãn những tiêu chuẩn đó, ví dụ như hàm denta, entropi, ...
Tất cả những điều kiện nhận xét trên đây dẫn tới một tình hình là trong đại bộ phận những nghiên
cứu ứng dụng thì những lập luận toán học tuyệt nhiên không ở mức suy diễn thuần tuý mà toán
học thuần tuý đòi hỏi, chúng không thể và không cần phải ở mức đó như chúng tôi sẽ nói chi tiết
ở dưới đây về vấn đề này. Có thể nói rằng những kết cấu suy diễn không theo kịp nhịp điệu của
cuộc sống hiện nay 12 và trong quá trình tiếp cận đến chân lý thì chúng thường có một hiệu suất
12

“Nếu như ngay từ đầu khoa học đã được phát triển bởi những bộ óc chặt chẽ và tinh vi có ở một số các nhà toán
quá thấp đến nỗi những nhà ứng dụng đã tự phát tìm ra một biện pháp hữu hiệu hơn nhiều cho
các lập luận toán học 13 mà chúng tôi sẽ nói chi tiết ở dưới. Những biện pháp lập luận ở mức chặt
chẽ “vật lý”, “ứng dụng” đối với các nhà ứng dụng thuộc các phương hướng khác nhau là khá
giống nhau. Những biện pháp ấy cũng đặc trưng cho phong cách lập luận của toán học ứng dụng,
nó cũng phổ biến trong các nhà ứng dụng như là phong cách suy diễn phổ biến trong các nhà
toán học thuần tuý. Đó chính là điều đã đề cập tới ở phần trên khi nói về sự “lưỡng quyền”. 14
Cần phải đặc biệt lưu ý rằng các phương hướng ứng dụng đã ảnh hưởng đáng kể đến toàn bộ toán
học hiện đại nói chung kể cả phương hướng lý thuyết của nó. Nói riêng chính điều này đã giải
thích sự đặc biệt chú ý đến vấn đề thuật toán hoá cũng như vấn đề tối ưu hoá đặc trưng cho toán
học hiện đại và đã có vết tích biểu hiện ở lĩnh vực đa dạng của nó.
Để kết luận chúng tôi xin đưa ra một đặc trưng nổi bật của phát triển toán học bắt đầu từ thời kỳ
phục hưng trong lời nói đầu của cuốn sách R. Courout và G. Robin. [28] “Sau thời kỳ tích luỹ lực
lượng một cách chậm chạp – vào thế kỷ 17 cùng với sự ra đời của hình học giải tích và phép tính
vi tích phân – đã mở ra một thời kỳ cách mạng như vũ bão trong phát triển của toán học và vật
lý. Trong những thế kỷ XVII và XVIII, tư tưởng của người Hy Lạp về sự kết tinh theo tiên đề và
sự suy diễn một cách có hệ thống đã mờ dần và mất ảnh hưởng của nó dù rằng hình học cổ đại
vẫn tiếp tục có những bông hoa nở rộ. Tư tưởng tuyệt vời về logic xuất phát từ những định nghĩa
rõ nét và những tiên đề “hiển nhiên” không mâu thuẫn gì nhau đã ngừng nhập cảng vào những
người khai phá mới những tri thức toán học. Ham mê cuộc say sưa chân chính với những thông
đoán trực quan, chuyển dịch những kết luận bất khả xâm phạm với những lời khẳng định nửa
huyền bí và vô nghĩa, tin tưởng mù quáng vào lực lượng siêu nhân của các thủ tục hình thức, họ
đã khám phá được một thế giới toán học mới vô cùng phong phú. Nhưng rồi ít một, trạng thái
nhập định của tư tưởng bị ham mê bởi những thành tựu làm chóng mặt đã nhường chỗ cho tinh
thần nhẫn nại và phê phán. Trong thế kỷ XIX, ý thức về sự cần thiết phải củng cố khoa học, nhất
là trong mối liên hệ với những yêu cầu của nền giáo dục cao đẳng phổ biến rộng sau cách mạng
Pháp đã dẫn đến việc xét lại những cơ sở của môn toán học mới, nói riêng, sự chú ý đã hướng về
các phép tính vi tích phân và tích phân nhằm làm sáng tỏ khái niệm giới hạn đã ngầm hiểu trong
giải tích. Như vậy thế kỷ XIX không những chỉ là một thời đại của các thành tựu mới mà còn là
thời đại chứng kiến sự hoàn lại tính chính xác và độ chặt chẽ của các phép chứng minh lý tưởng
học hiện nay mà tôi rất ngưỡng mộ thì độ chính xác sẽ không cho phép được đẩy mạnh lên” L.J.Mandeishtam đã nói
như vậy. [42, tr. 51] Phụ hoạ thêm là lời phát biểu của Kapys.P.L [40, tr. 30] : “Tư duy logic sắc bén, thuộc tính của
các nhà toán học, khi tiền đề hoá những cơ sở mới thì lập tức gây nên phiền toái vì nó đã làm te liệt óc tưởng tượng”.
13
Và thậm chí đã có một ngôn ngữ riêng, trong đó các thuật ngữ “Sự hội tụ thực tiễn”, “chất lượng của phương
pháp tính”, “chất lượng của mô hình toán học”, ...
14
V.V.Novozhilov [44] viết : Hiện nay ngày càng thấy rõ khuynh hướng phân công lao động: Có những nhà bác
học đang hoàn thiện toán học theo hướng logic phát triển nội tại của nó, có các nhà khoa học khác lại nghiên cứu
các phương pháp toán học và được áp dụng một cách mau chóng. Những đại biểu của hai phương hướng này rõ ràng
khác nhau không những chỉ ở nhóm các vấn đề “của họ” mà còn ở tư chất của tư duy.
Nhà toán học lý thuyết tìm mọi cách lập luận một cách chặt chẽ nhất cho mỗi một hành động và luôn luôn bó
tròn trong khuôn khổ khoa học của mình trong khi các nhà toán học ứng dụng lại dùng các phương pháp mà tính
chặt chẽ và độ sai còn chưa được đánh giá. Khả năng tránh sai sót của anh ta là dựa vào kinh nghiệm, so sánh các
két quả tính toán với thực nghiệm. Anh ta cần làm như vậy vì đại bộ phận các bài toán hiện nay trong vật lý và kỹ
thuật đều không được giải quyết một cách chặt chẽ. Về những bài toán học đa dạng nảy sinh trong công tác thực
tiễn của người kỹ sư hiện nay, cũng như về đặc điểm của các phương pháp toán học tương ứng có được nói đến
trong tuyển tập [45], nói riêng xin lưu ý những bài báo có tính chất tổng hợp của N.F.Garasjuta. Ju.A.Mitropolski và
A.V.Skorokhod. Về mối tương quan giữa toán học và kỹ thuật, xem thêm [46]. Về mối tương quan giữa toán học và
vật lý hiện nay, xem thêm [47-49]. Về triển vọng phát triển của toán học, xem thêm [50].
cổ điển. Về mặt này thì hình ảnh Hy Lạp quả là có trội hẳn lên. Lại một lần nữa con lắc lại đưa
về phía tính tuyệt vời logic và tính trừu tượng. Có lẽ hiện nay chúng ta chưa bước ra khỏi thời
kỳ đó dù rằng được phép hy vọng là sự gián đoạn đáng tiếc giữa toán học thuần tuý và những
ứng dụng sinh động của nó sẽ được thay thế bởi một kỷ nguyên hợp nhất chặt chẽ hơn. Phần dự
trữ đã có của các lực lượng bên trong và cùng với sự cực kỳ giản lược khác đạt được trên cơ sở
những quan niệm rõ ràng cho phép ngày nay nghiên cứu được lý thuyết toán học mà không tách
rời khỏi những ứng dụng. Xác lập một lần nữa mối liên hệ hữu cơ giữa tri thức thuần tuý và tri
thức ứng dụng, sự cân bằng lành mạnh giữa tính tổng quát trừu tượng và tính cụ thể sinh động –
đó là điều chúng tôi thấy ở nhiệm vụ của toán học trong một tương lai không xa”. 15

## Trong toán học gồm có những gì?

Toán học ứng dụng là cái gì? và nói chung nó có tồn tại hay không? Những vấn đề này đã đến
lúc cần phải thảo luận một cách triệt để. Đáng chú ý là thuật ngữ “toán học ứng dụng” hiện nay
đã trở thành một thuật ngữ rất mốt (nhất là ở những người không phải chuyên gia).
Có lẽ quan điểm phổ biến nhất đối với khái niệm “toán học ứng dung” trong hàng ngũ các nhà
toán học là quan điểm cho rằng nói chung không có toán học ứng dụng. Ngoài ra, các nhà toán
học khác nhau lại cho những từ này một nội dung hoàn toàn khác tuỳ theo các nhà toán học ấy
có gia nhập vào bản thân môn toán học hay không. 16
Có những người cho rằng chỉ những kết cấu thuần tuý suy diễn mới được gọi là toán học. Tất cả
những gì nằm ngoài kết cấu đó, không có quan hệ với toán học hoặc những bộ môn của toán học
thì cũng không được gọi là toán học. 17 Hiện nay quan điểm này ít được phát biểu ầm ĩ song một
cách “không chính thức” nó vẫn còn khá phổ biến, bên cạnh những việc khác, quan điểm này tỏ
ra “thuận tiện” cho nhiều người dạy toán với những người không phải các nhà toán học.
Thực tế quan điểm này đã thu hẹp một cách vô lý và đáng kể ranh giới của Khoa học Toán học vĩ
đại và trước hết mang lại cái bất lợi cho chính môn Toán học (và tất nhiên cho chính sự nghiệp
đào tạo các nhà bác học trẻ). Về vấn đề này M. Las và S. Ulam đã viết : “Những cố gắng – tiếc
rằng lại khá phổ biến – nhằm tách rời toán học “thuần tuý” khỏi toàn bộ phần hoạt động khoa
học còn lại và nhằm chắt nó lại để nấu thành một loại nước cốt đặc biệt chỉ làm nghèo nàn cả
toán học lẫn các môn khoa học khác”. [13, tr. 234].
F. Klein cũng đã phát biểu một tư tưởng như vậy : “Những quan niệm logic thuần tuý phải tạo
ra, như người ta vẫn nói, một bộ xương rắn chắc của cơ thể toán học, đảm bảo cho nó độ ổn định
15

A.N.Kolmorokov đã có nói rằng ước mơ mà ông theo đuổi từ lâu là thanh toán phân cách giữa những phương
pháp “chặt chẽ” của các nhà toán học thuần tuý và những biện pháp “không chặt chẽ” của những lập luận toán học
của các nhà toán học ứng dụng, các nhà vật lý và các kỹ thuật (dẫn theo [51]).
16
Khi liệt kê các quan điểm ở các phần 6 và 7 nói riêng đã dùng những ý kiến nói miệng của M.A.Krasnoselski.
17
Đây là một câu nói cực đoan nhất của lập trường này “Toán học là sự xây dựng một lý trí thuần tuý và vì vậy nó
không cần các mối liên hệ với những lĩnh vực hoạt động khác của con người” (L.Mordell [52, tr. 28]). Xin dẫn thêm
lời phát biểu của J.Diendonne về vấn đề này (dẫn theo [53, tr. 18]) : “... về nguyên tắc, trong cơ sở toán học hiện
đại không có một mục đích hữu dụng nào và là một bộ môn trí lực mà lợi ích thực tiễn quy về số khôn, nhà toán
học trong các công trình nghiên cứu của mình không hề vương vấn tư tưởng về mức hữu ích của các kết quả đạt
được trong tương lai (hơn nữa điều đó cũng không thể thấy trước được) mà chỉ theo đuổi ước muốn hiểu được hiện
tượng toán học, một hiện tượng tự kết thúc ở chính nó, toán học không hơn gì sự “xa xỉ” mà một nền văn minh có
thể tự cho phép mình”. Rất tiếc rằng điều đó lại được nói ra ở một người, một trong những người lãnh đạo nhóm
“Bourbaki” và có ảnh hưởng đáng kể đến bộ mặt của toàn bộ toán học hiện đại.
và đáng tin cậy. Nhưng bản thân cuộc sống của toán học, những quy nạp quan trọng nhất và tính
tích cực của nó lại là chủ yếu liên hệ với những ứng dụng của nó, tức là với mỗi tương quan giữa
những khách thể trừu tượng với toàn bộ các lĩnh vực khác. Loại trừ những ứng dụng khỏi toán
học chẳng khác gì đi tìm một thực thể sống chỉ từ một hài cốt, không bắp thịt, không thần kinh,
không mạch máu”. [29, tr.46].
Cuối cùng chúng tôi xin dẫn lời của A. Poincaré: “Vật lý học không nhũng chỉ cho chúng ta (các
nhà toán học – tác giả) cái lý để giải quyết vấn đề, nó còn giúp chúng ta tìm thấy các phương
tiện để giải quyết vấn đề nữa. Điều này xảy ra theo hai con đường. Một là nó cho ta linh cảm của
phép giải, hai là gợi ý cho ta tiến trình của các lập luận”. [54, tr.108].
Thực chất ở đây đã biểu thị một quan điểm thứ hai mà chúng tôi cho rằng dễ dàng chấp nhận
được hơn, quan điểm đó cho rằng gia nhập vào lĩnh vực hoạt động của toán học còn có cả các
phương pháp giải thực tiễn đối với các bài toán bắt nguồn từ bên ngoài toán học.
Song chúng ta còn phấn khởi hơn với một quan điểm thứ ba, rộng nhất, cho rằng toán học không
những chỉ bao hàm các lĩnh vực suy diễn mà còn bao hàm toàn bộ những thực chất toán học –
các khách thể toán học, các phương pháp và tư tưởng gặp trong toán học lý thuyết cũng như trong
các ứng dụng : tức là kết cấu các mô hình toán học, thực nghiệm toán học, những lập luận quy
nạp hay những lập luận hợp lý khác có tính chất toán học, ...
Trong cuốn sách rất hay của G. Polya [56, tr.309] có nói rằng : “Giới hạn của toán học là miền
những lập luận chứng minh thuộc bất kỳ khoa học nào đã đạt mức phát triển là những khái niệm
thuộc khoa học ấy có thể biểu thị được dưới dạng logic toán trừu tượng”. Chúng tôi muốn thêm
vào ở đây là trong khái niệm chứng minh không nên gắn cho nó một nội dung giáo điều, hẹp hòi.
Tất nhiên những môn sinh của quan niệm này, một quan niệm mà chúng tôi cho rằng tiến bộ và
chín muồi hơn cả đối với toán học (và điều đó cũng khá cơ bản đối với các nhà toán học) phải
khước từ “tính thống nhất lý thuyết tập hợp” của toán học mà chỉ coi nó như một “hạt nhân” nào
đó của toán học mà thôi.

## Các quan điểm về toán học ứng dụng

Trước hết chúng tôi lấy làm buồn rầu mà lưu ý rằng theo ý kiến của một số nhà toán học thì
nghiên cứu những ứng dụng nói chung là một điều hổ thẹn.
Về vấn đề này F. Klein đã viết : “Rất tiếc rằng ... vẫn còn gặp những giáo viên đại học đã không
che dấu những lời lẽ quá ngạo mạn đối với những người làm về ứng dụng. Cần phải đấu tranh
quyết liệt nhất với cái tính kiêu căng thể hiện trong những quan điểm đó. Mọi thành tựu xác
đáng, cho dù nó thuộc lĩnh vực lý thuyết hay ứng dụng, đều phải được đánh giá cao như nhau vì
nó tạo cho mỗi người khả năng nghiên cứu những vật mà mình cảm thấy gần gũi hơn cả. Khi đó
mỗi người sẽ biểu hiện đa dạng hơn số lớn những tài năng mình có : vì những thiên tài vĩ đại
như Aschimede, Newton, Gauss là những người luôn luôn chiếm lĩnh cả lý thuyết lẫn thực tiễn
như nhau”. [57, tr.314].
Xin dẫn thêm lời của R. Courant : “Thực ra giữa toán học “thuần tuý” và toán học “ứng dụng”
không thể vạch ra một ranh giới rõ rệt được. Vì vậy trong toán học không thể phân ra một lớp
người thầy tứ tối cao thiên về cái vẻ đẹp hoàn thiện của toán học và chỉ chú ý đến thiên hướng đó
của mình, và những người phục vụ cho họ. Sự “phân đẳng cấp” đó trong trường hợp tốt nhất
cũng chỉ là một triệu chứng của những bộ óc hẹp hòi”. [12, tr.27]. N.Bailey cũng nói về sự bất
lợi của sự đua đòi ấy trong cuốn sách hữu ích của ông [58, tr.138] khi nói về những ứng dụng của
toán học trong vào sinh vật và y học.
V.V. Novozbilov viết : “Tiếc rằng nhà lý thuyết cho đến nay vẫn thường coi “nhà ứng dụng” như
một nhà toán học loại hai, một nhà khoa học không có khả năng làm việc một cách thật chặt chẽ
và lấy cái riêng làm tổn thất cái chung. Dễ dàng phát hiện ở các “nhà ứng dụng” những sai sót
trong lập luận xét về tính chặt chẽ, nhà lý thuyết thường tỏ ra thờ ơ với những thành tựu của họ đó là việc họ biết cách giải những bài toán thực tại với một số chính xác đủ dùng cho những mục
đích thực tiễn mà bản thân nhà lý thuyết không thể giải được bằng các phương pháp chặt chẽ”.
[44]
Qua những câu trích dẫn trên ta thấy khá nổi bật khía cạnh tâm lý của vấn đề. Nhưng độc lập với
điều đó tưởng cần phải nhấn mạnh rằng hiện nay người ta ngày càng thừa nhận sự tồn tại khách
quan của toán học ứng dụng. Song đằng sau sự thừa nhận đó còn nhiều quan điểm khác nhau.
Ví dụ một số người cho rằng toán học ứng dụng là một bộ phận toán học “thường dùng hằng
ngày” với nghĩa xấu của từ đó, tồn tại dưới dạng một số các biện pháp, các đơn thuốc và quy
tắc thiếu chặt chẽ và không hoàn thiện về mặt logic (có thể là do trình độ toán học còn thấp của
các chuyên gia trong lĩnh vực này). Những thiếu sót đó của toán học ứng dụng có thể khắc phục
được và kết quả sẽ là cái “toán học khuyết” đó sẽ được nâng lên mức toán học tiêu chuẩn. 18
Chúng tôi cho rằng quan điểm ngây thơ nhưng phổ biến này, nếu như nó không phải một biểu
hiện của sự đua đòi thì cũng là dựa trên một cơ sở không nhận thức được tình hình đúng đắn của
vấn đề. Thực ra theo quan điểm này thì làm thế nào có thể giải thích được một sự việc là các nhà
vật lý, các kỹ sư nghiên cứu lý thuyết và các chuyên gia khác trong đó rõ ràng có không ít những
người khá thông minh khi áp dụng toán học đã cố tình né tránh ngôn ngữ suy diễn chặt chẽ? Và
mặc dầu ở các học viện họ đã được học ngôn ngữ đó một cách có hệ thống song họ vẫn muốn
(liệu có hại chăng?) được học lại khi chuyển sang ngôn ngữ của toán học ứng dụng và xây dựng
lại toàn bộ phong cách tư duy suy diễn thuần tuý đòi hỏi nhất thiết phải có. Chúng tôi nghĩ rằng
sự xây dựng lại đó hoàn toàn là tự nhiên và điều giải thích duy nhất cho nó là: Sự xây dựng lại đó
là cần thiết. Dưới đây chúng tôi sẽ cố gắng chứng minh rằng sự vắng mặt yêu cầu nhất thiết phải
có về sự hoàn thiện logic hình thức trong những ứng dụng của toán học là điều không thể tránh
được, và đó không phải là một dấu hiệu của sự thua kém mà là một nguồn sức mạnh đặc biệt của
toán học ứng dụng.
Một quan niệm khác đã đồng nhất toán học ứng dụng với toán học tính toán và toán học máy
tính. Đây là một quan điểm hẹp hòi và có xu hướng phiến diện.
Bây giờ chúng tôi xin đề cập đến một quan điểm đã được phát biểu trong một bài báo của chúng
tôi [2]. Xuất phát điểm của chúng tôi là cho rằng phép giải toán học những bài toán ứng dụng có
18

Đôi khi quan điểm này thể hiện sự phản đối những công trình, và tuyệt nhiên, không phải là hiếm, trong đó sự
nông nỗi về toán học đã dẫn tới nhưng sai lầm trực tiếp (mà dưới đây chúng tôi sẽ nói một cách chi tiết) hoặc còn tồi
hơn, những công trình trong đó sự kém cỏi về toán học đã được “đền bù” bằng cách dẫn ra các ý nghĩa thực dụng
của các kết quả. Tiếc rằng quan điểm này đôi khi cũng có ở ý thức những nhà ứng dụng khi họ dùng một tổng thể
nào đó không còn có giá trị đầy đủ. Điều này lại dẫn đến những động tác có vẻ khoa học rất lố lăng mà thường còn
là trào phúng nữa.
những nét đặc thù của nó. Ở đây, trước hết về mặt nguyên tắc thì không thể tiến hành phép chứng
minh ở mức các công trình nghiên cứu toán học thuần tuý ít ra bởi vì mô hình toán học của một
khách thể thực tại chỉ có thể mô tả những nét cơ bản theo nghĩa này hay khác của khách thể ấy
chứ không khi nào có ý định và không thể có ý định mô tả nó một cách đầy đủ. Mặt khác trong
việc giải những bài toán thực tiễn thì trước hết có những yêu cầu mà trong nghiên cứu toán học
thuần tuý chỉ được coi là những yêu cầu thứ cấp: Bởi vì một bài toán ứng dụng phải được giải
không những đúng mà còn phải kịp thời, tiết kiệm sức lực, nghiệm phải chấp nhận được đối với
các phương tiện tính toán hiện có và phải thuận tiện trong sử dụng thực tiễn và phải có độ chính
xác thích hợp với bài toán, ... 19
Chúng tôi quy định gọi việc thực hiện tốt nhất tất cả những yêu cầu đó mà đôi khi còn mâu thuẫn
nhau nữa là tính tối ưu của nghiệm (đối với những ứng dụng) dù phải lưu ý trước rằng trong giai
đoạn phát triển hiện nay của khoa học thì khó mà chỉ ra được một chức năng duy nhất về mục
đích. Xuất phát từ điều đó đã đề nghị một định nghĩa là: Toán học ứng dụng là khoa học về các
phương pháp giải tối ưu, mà về thực tiễn là chấp nhận được, những bài toán học nảy sinh từ bên
ngoài toán học. Như vậy, toán học ứng dụng là toán học bị gián tiếp bởi thực tiễn, một bộ phận
khoa học hợp thành tựa như sinh hoá hay nhiệt kỹ thuật. Sự phát triển của bộ môn này được xác
định bởi sự mở rộng nhóm những ứng dụng cũng như bởi sự thay đổi nội dung cụ thể của khái
niệm tính tối ưu của phép giải bài toán, nói riêng, nội dung này hoàn toàn thay đổi do ảnh hưởng
của các phương tiện tính toán hiện nay. Tất nhiên nếu chúng ta tìm thấy nghiệm tối ưu thì điều đó
không có nghĩa là ta loại bỏ những nghiệm chỉ đáp ứng gần đúng yêu cầu của tính tối ưu. Phần
lớn các nghiệm thực tại mà chúng ta dùng thì cũng là những nghiệm mà trong một thời gian nào
đó, ở một mức độ nào đó đã thoả mãn yêu cầu đó.
Về vấn đề này ta có thể nhớ đến một câu cách ngôn nổi tiếng : “Toán học thuần tuý làm cái có
thể khi cần còn toán ứng dụng làm cái cần khi có thể ”. 20 Câu cách ngôn đó truyền đi một xu
hướng nói chung là đúng, dù rằng từ “cần” được dùng ở đây theo những nghĩa khác nhau. Chỉ để
ý đến ý nghĩa thứ hai, dưới đây chúng tôi sẽ cố gắng chứng minh rằng toán học ứng dụng làm cái
cần khi cần làm.
Cũng đáng chú ý đến một quan điểm được L.V. Ovsjannikov phát biểu bằng lời: “Toán học ứng
dụng là khoa học về các mô hình toán học, chi tiết hơn, có thể nói rằng, là khoa học về các kết
cấu, nghiên cứu, diễn tả và tối ưu hoá các mô hình toán học. Định nghĩa này nhằm vào đối tượng
của khoa học đó và theo chúng tôi thì không mâu thuẫn gì với định nghĩa trên là định nghĩa nặng
về tính chất chức năng hơn. Như vậy, nếu muốn so sánh tương tự - nói chung cũng khá xa – giữa
toán học và ngôn ngữ thì toán học thuần tuý và toán học ứng dụng có thể sẽ làm người ta lần
lượt nhớ đến văn phạm và ngữ nghĩa”.
Bàn về vấn đề toán học ứng dụng có tạo thành một khoa học độc lập không là việc làm có chút ít
kinh nghiệm vì do tính nhiều nghĩa của cách nói “khoa học độc lập” thì đúng đắn hơn có thể
19

Với tinh thần này, I.Babuska, E.Vitasek và M.Phager đã viết trong một cuốn sách rất hay [59, tr.9] : “... ngày
nay, một bài toán chỉ được coi là đã giải được khi có một phương pháp hiệu lực cho một kết quả cần thiết với một độ
chính xác dủ dùng trong một khoảng thời gian nhất định”. Trong cuốn sách của N.S.Bakhvalov [60, tr.14] được viết
với một quan niệm sâu sắc về những tình huống ứng dụng thực tại đã có nói rằng: “Tìm thấy một nghiệm thoả mãn
bài toán mà kịp thời thì tốt hơn là có được nghiệm đầy đủ của bài toán đó vào lúc nó đã mất ý nghĩa”.
20
Về điểm này xin dẫn lời của J. Dixon: “Nếu những phương pháp đầy sức mạnh của toán học không cho phép
thu được kết quả đôi khi đã xảy ra thì cần phải tiếp tục tìm tòi. Nên nhớ rằng khi phân tích về kỹ thuật thì cần có
được một kết quả bằng số bằng bất kỳ phương pháp nào. [20, tr. 78].
không nên nói về một khoa học mà là về một khía cạnh của toán học ra đời trong những ứng
dụng của nó, và nếu có thể, thì nên nói về kết quả của phép “chiếu” toán học một cách độc đáo
lên nền văn minh, điều quan trọng là với phép chiếu đó thì toán học có những nét mới về chất và
phép chiếu ấy, những nét ấy cũng sẽ định nghĩa cho toán học ứng dụng.
Do đó chúng tôi sẽ dùng các từ toán học ứng dụng coi như một thuật ngữ làm việc được xác
định bởi quan điểm cuối cùng nêu ở trên và dành vấn đề về tính độc lập của sự tồn tại toán học
ứng dụng với tính cách một khoa học cho các nhà triết học. 21 Để phân biệt với điều đó, khi
nói về toán học thuần tuý, chúng tôi trước hết sẽ quan niệm rằng đó là toán học chính thống từ
Weierstrass đến Bourbaki dựa trên cơ sở lý thuyết tập hợp ngây thơ. 22
Chúng tôi chủ yếu chú ý đến những vấn đề cụ thể hơn : đó là những nét đặc trưng nảy sinh trong
ứng dụng của toán học, đặc điểm của phương pháp lập luận của toán học ứng dụng và nói riêng
là những lập luận nào được thừa nhận là đã được chứng minh trong toán học ứng dụng đó, ...
Việc thảo luận những vấn đề này có thể là hữu ích, thậm chí khá sôi sôi nổi trong cả các công
trình hoàn toàn có tính chất cụ thể.
Để kết luận, chúng tôi đưa ra những lời nói sáng sủa R. Courant nói về sự khác nhau trong
phương pháp tiếp cận các vấn đề của toán học thuần tuý và toán học ứng dụng và cũng dùng làm
phần giới thiệu độc đáo cho phần trình bày tiếp sau của chúng tôi.
“Cùng một vấn đề toán học có thể được giải quyết khác nhau, người theo quan niệm toán học
chặt chẽ (và khuynh hướng này đôi khi còn thấy ở mọi người nghiên về tư duy khoa học) thì đòi
hỏi một sự hoàn thiện không nhân nhượng. Anh ta không cho phép có những lỗ hỗng trong logic
của tư duy và trong cách giải các bài toán được đặt ra, và kết quả đạt được theo ý anh ta phải là
một đỉnh cao của một mắt xích liên tục những lập luận toàn thiện. Và nếu như đối phương của
quan điểm này mà gặp những khó khăn dường như không khắc phục nổi thì anh ta sẽ mau chóng
tìm cách phát biểu lại bài toán hoặc thạm chí đặt nó khác đi nhưng cùng loại với bài toán cũ,
trong đó có thể khắc phục được những khó khăn (“cái có thể khi cần” – tác giả). Còn có một con
đường vòng khác nữa, xác định lại xem cái gì được coi là “nghiệm của bài toán”. Trong thực tế,
cách làm này đôi khi là một bước sơ bộ khá được chấp nhận để đi tới nghiệm chân chính của bài
toán ban đầu.
Trong các công trình nghiên cứu có tính chất ứng dụng thì mọi thứ đều khác. Trước hết không
thể dễ dàng làm thay đổi hoặc lảng tránh bài toán đã được đặt ra. Ở đây đòi hỏi một cái khác là
đưa ra một câu trả lời đúng đắn và đáng tin cậy theo quan điểm chung của người ta. Trong trường
hợp cần thiết, nhà toán học có thể có nhân nhượng: Anh ta phải sẵn sàng đưa những dự đoán vào
21

Về điểm này còn có một khó khăn phụ nữa là những khái niệm “nghiên cứu ứng dụng”, “chương ứng dụng”, ...
chỉ là tương đối, điều đó đôi khi dẫn đến sự hiểu lầm khác nhau. Ví dụ dẫn đến chỗ có những người không hề là như
vậy những cũng gọi nhau là những nhà ứng dụng (và tương ứng là những nhà lý thuyết). Có nhiều những công trình
nghiên cứu các cuốn sách có thể gọi được là ứng dụng (nếu chúng được xem xét theo những lập trường trừu tượng
hơn) cũng như gọi được là toán học thuần tuý (giả sử theo lập trường của một kỹ sư). Tất nhiên tính tương đối của
khái niệm “ứng dụng” cũng có trong vật lý, cơ học và các bộ môn khoa học khác. Về khái niệm và triển vọng phát
triển của toán học ứng dụng xem thêm [61-72].
22
Cần nhấn mạnh rằng việc tách ra toán học thuần tuý và toán học ứng dụng là không có tính chất tuyệt đối vì
thực chất đó là những khía cạnh khác nhau của một khoa học vẫn giữ nguyên các nét quan trọng về sự thống nhất
(trước hết chủ yếu ở đối tượng nghiên cứu là các cáu trức, nhưng cũng không phải cũng chỉ có vậy). Trong mỗi một
khía cạnh này lại nảy sinh những tư tưởng sâu sắc tác động lẫn nhau một cách tích cực (vì vậy, nói toán học “thuần
tuý” là không đạt mà nên nói toán học “lý thuyết”). Song sự tương tác dó còn lâu mới tối ưu được.
xích các lập luận cũng như cho phép một sai số nhất định trong những giá trị bằng số. Những
ngay cả những bài toán chủ yếu theo phương hướng thực tiễn, ví dụ bài toán về các dòng có sóng
va chạm, cũng có thể đòi hỏi một công trình nghiên cứu toán học cơ bản để xác định xem bài
toán đó được đặt ra có đúng hay không. Trong các công trình nghiên cứu ứng dụng có thể đòi hỏi
cả những phép chứng minh những định lý toán học thuần tuý về sự tồn tại bởi vì sự tin tưởng là
có nghiệm có thể đảm bảo cho độ tin cậy của mô hình toán học được sử dụng, (thực ra điều này
có phức tạp hơn đôi chút và về sau chúng tôi sẽ nói lại vấn đề này – tác giả). Và cuối cùng, chế
ngự trong toán học ứng dụng là các phép xấp xỉ vì thiếu chúng thì không thể chuyển được các
quá trình vật lý thực tại thành các mô hình toán học.
Việc quay lại với hiện thực đã được biến đổi thành các mô hình toán học trừu tượng và sự đánh
giá những sự tương ứng đã đạt được ở đây đòi hỏi phải có những thói quen trực quan hoàn thiện
qua kinh nghiệm. Thường cần phải biến đổi như thế nào đó đối với bài toán học lúc đầu tỏ ra rất
phức tạp để có thể giải được bằng các phương pháp hiện đại. Điều này phần nào giải thích được
tính chất rủi ro về trí óc và sự thoả mãn có ở các nhà toán học làm việc với các kỹ sư và các nhà
khoa học tự nhiên để giải các bài toán hiện thực có ở khắp nơi, tại đó con người tìm cách nhận
thức thiên nhiên và điều khiển nó”.
