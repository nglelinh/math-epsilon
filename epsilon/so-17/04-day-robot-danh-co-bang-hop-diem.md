---
layout: epsilon_article
issue_slug: "so-17"
slug: "04-day-robot-danh-co-bang-hop-diem"
section: "Toán học giải trí"
title: "Dạy robot đánh cờ bằng hộp diêm"
author: "Võ Bích Khuê, Nguyễn Hùng Sơn"
pages: "37–41"
year: 2020
lang: vi
permalink: /epsilon/so-17/day-robot-danh-co-bang-hop-diem/
---

*Võ Bích Khuê, Nguyễn Hùng Sơn*
*Tháng 4, 2020*

### Tóm tắt

Học máy (machine learning) là một trong những ngành thú vị nhất của tin học. Mục đích của học máy là tìm các thuật toán cho máy tính để giải quyết các vấn đề phức tạp bằng cách tự học. Chẳng hạn, một máy tính có thể sử dụng phương pháp thử nghiệm khi nó đang học cách chơi trò chơi và giành chiến thắng bằng cách học hỏi từ những sai lầm của nó.

### 1. Giới thiệu trò chơi

Trong bài báo này, chúng ta sẽ chơi trò chơi hexapawn.

Hexapawn là một trò chơi dành cho hai người, được Martin Gardner [1] phát minh vào năm 1962. Trò chơi tổng quát được tiến hành trên các bảng hình chữ nhật có kích thước $$m \times n$$, mỗi người chơi bắt đầu bằng một hàng gồm $$n$$ con tốt, mỗi con đứng trong một ô vuông trên hàng gần nhất với người đó.

Chúng ta sẽ minh họa dùng bàn cờ $$3 \times 3$$ cho đơn giản. Trường hợp này sẽ có 9 ô vuông, 2 người chơi, mỗi người chơi có 3 con tốt.

![Trò chơi Hexapawn trên các bàn cờ 3x3 và 4x4](/public/epsilon/so-17/figures/fig04-1.svg)

Mỗi người chơi sẽ lần lượt thực hiện một nước đi. Người chơi chỉ có thể dịch chuyển một con tốt vào ô vuông về phía trước (nếu ô vuông đó còn trống), hoặc ăn con tốt của đối phương theo đường chéo.

Có 3 cách để giành chiến thắng:

1. Con tốt tiến đến dòng cuối phía bên kia bàn cờ.
2. Ăn hết các con tốt của đối phương.
3. Đối phương không còn nước đi (như chiếu hết trong cờ vua).

### 2. Phương pháp đào tạo robot chơi Hexapawn

Từ lúc này chúng ta sẽ gọi một trong hai đối thủ là "người chơi", còn đối thủ thứ hai là "robot" hoặc "máy tính". Hexapawn là trò chơi mà robot có thể luyện tập (học) để thắng người chơi. Chúng ta sẽ minh họa phương pháp mà máy tính sử dụng để chơi trò chơi Hexapawn trên bàn cờ $$3 \times 3$$. Người chơi sẽ đi trước (theo tác giả trò chơi) nên sẽ dùng quân trắng đi ở các nước đi lẻ $$1, 3, 5, 7$$. Máy tính sẽ đi ở các nước đi thứ $$2, 4, 6, 8$$ vì ta có thể chứng minh được rằng trò chơi sẽ kết thúc sau cùng lắm là 8 nước.

Bạn đọc đã hiểu nguyên lý trò chơi, vậy chúng ta hãy làm quen với phương pháp huấn luyện máy tính hoặc robot chơi cờ Hexapawn nhé.

#### 2.1. Chuẩn bị

Đầu tiên chúng ta có thể nhận thấy rằng trong bước thứ nhất người chơi sẽ phải tiến một trong các con tốt lên hàng thứ 2. Như vậy, ở nước đi thứ 2, robot sẽ nhận được 1 trong 2 cấu hình của bàn cờ như trên Hình 2 (hai cấu hình có số 2 ở dưới). Tương tự nếu tiếp tục xét ta sẽ có 11 cấu hình ở nước thứ 4 và 11 cấu hình ở nước đi thứ 6. Hình 2 mô tả tất cả 24 cấu hình mà robot có thể gặp khi chơi Hexapawn.

![Tất cả các cấu hình và các nước đi của robot khi chơi trò Hexapawn](/public/epsilon/so-17/figures/fig04-2.svg)

Trước hết chúng ta chuẩn bị 24 chiếc hộp nhỏ tương ứng với các cấu hình có thể có trên bàn cờ. Bạn đọc có thể in các cấu hình ở Hình 2 và dán lên 24 hộp diêm.

Sau khi chuẩn bị xong các hộp diêm, bạn đọc sẽ cần phải đặt một viên bi tương ứng với mỗi mũi tên được vẽ trên hình chữ nhật (một mũi tên màu xanh sẽ là một viên bi màu xanh trong hộp, mũi tên đỏ thì viên bi đỏ, v.v.). Sau khi bạn đã chuẩn bị xong, chúng ta đã sẵn sàng huấn luyện cho robot chơi cờ.

#### 2.2. Thuật toán học chơi cờ Hexapawn

Các hộp diêm chính là cách để giúp robot chọn ra nước đi. Trong mỗi ván cờ, khi đến lượt mình, robot sẽ tìm hộp diêm tương ứng với cấu hình trên bàn cờ và sẽ chọn nước đi bằng cách lấy ra ngẫu nhiên một viên bi từ hộp diêm đó. Robot thực hiện nước đi theo mũi tên cùng màu với viên bi vừa lấy ra và sẽ để viên bi bên cạnh hộp diêm. Viên bi đó sẽ được xử lý tùy thuộc vào kết quả của trận đấu. Tất nhiên, nếu hộp diêm rỗng thì robot cũng đầu hàng và nhận thua.

Khi robot thắng trận, chúng ta sẽ bỏ lại các viên bi vào các hộp diêm tương ứng, nhưng khi robot thực hiện một nước đi nào đó dẫn đến bị thua, nó sẽ bị phạt bằng cách bỏ đi viên bi tương ứng với nước đi sai lầm đó. Bằng cách này, robot sẽ không thể lặp lại các nước đi sai lầm tương tự ở các trận tiếp theo khi tình huống này xảy ra. Bằng cách loại bỏ viên bi xấu này, robot sẽ học cách chơi cờ ngày một tốt hơn và chúng ta sẽ có cảm giác là nó sẽ ngày một thông minh hơn.

Nếu chơi với robot nhiều trận, chúng ta sẽ nhận thấy rằng càng chơi nhiều, thuật toán của robot sẽ càng hoàn thiện hơn và sẽ thắng nhiều hơn cho đến khi cuối cùng chúng ta (người chơi) sẽ không thể giành chiến thắng.

Nhưng sẽ có nhiều các nhà toán học, khoa học máy tính, nhà khoa học dữ liệu, hoặc bất kỳ lĩnh vực nào khác sẽ có ý kiến rằng thuật toán của chúng ta chưa đủ tốt. Tất nhiên họ có lý. Hy vọng bạn đọc đã có ý tưởng để làm tốt hơn.

Ví dụ, trong cách học chơi ở trên, chúng ta chỉ phạt robot khi nó bị thua? Việc phạt robot mỗi khi nào nó bị thua sẽ làm giảm khả năng robot chọn nước đi xấu và dần dần hoàn thiện cách chơi. Vấn đề là với thuật toán này, robot sẽ phải chơi rất nhiều ván để trở nên thông minh.

Nhưng điều gì sẽ xảy ra nếu chúng ta thưởng cho mỗi bước đi đúng?

Giả sử sau mỗi bước đi dẫn đến thắng lợi, ngoài việc trả lại bi vào hộp, chúng ta sẽ thưởng cho robot bằng cách cho thêm vào hộp diêm một viên bi cùng màu với nước đi đó. Bằng cách này, chúng ta sẽ làm giảm khả năng thua và tăng xác suất để robot chọn viên bi (bước đi) đúng. Và với thuật toán này, robot cuối cùng vẫn đạt được khả năng chơi hoàn hảo sau một số ít các ván cờ bởi vì nó đã giảm tác dụng hoặc loại bỏ các viên bi tương ứng với các bước đi sai.

Đây có thể không phải là thuật toán học đánh cờ đầu tiên. Chắc hẳn có nhiều thuật toán khác. Nhưng chúng ta có thể chắc chắn nói rằng đây là quá trình học đánh cờ thực sự, và máy tính của chúng ta sẽ chơi ngày càng hoàn hảo hơn.

Các em học sinh đều có thể lập trình cho máy tính chơi trò Hexapawn này một cách dễ dàng. Các thầy cô và các em học sinh có thể tham khảo cách viết chương trình chơi Hexapawn trong Scratch tại địa chỉ: `https://scratch.mit.edu/projects/16765763/remixes/`

### 3. Kết luận

Bài báo mang tính chất minh họa về phương pháp học chơi cờ tự động với mục đích giúp các học sinh và các thầy cô tiếp cận với bộ môn học máy cũng như ngành trí tuệ nhân tạo.

Chúng ta có thể thấy 24 hộp diêm tương ứng với 24 cấu hình có thể có trên bàn cờ. Tại mỗi cấu hình chúng ta có từ 1 đến 4 nước đi. Vì vậy đây là tình huống khi chúng ta có đầy đủ thông tin về trò chơi.

Với những trò chơi khác, số cấu hình sẽ lớn hơn nhiều. Ví dụ như số cấu hình trong cờ đam (checkers) trên bàn cờ $$8 \times 8$$ là khoảng $$2.3 \times 10^{21}$$, còn trong cờ vua (theo Claude Shannon) thì có ít nhất $$10^{120}$$ cấu hình, trong đó có khoảng $$10^{40}$$ cấu hình có nghĩa. Phức tạp nhất là cờ vây vì có khoảng $$10^{172}$$ cấu hình. Trong các trò chơi này, việc ghi nhớ tất cả các cấu hình là không thể. Thách thức với các chuyên gia trí tuệ nhân tạo là phải (1) nghiên cứu, tìm tòi các thuật toán học chơi cờ phức tạp hơn để giải quyết bài toán trong trường hợp không thể nhớ tất cả các cấu hình và hơn nữa là (2) phải trả lời câu hỏi học bao lâu thì máy tính mới có thể đạt trình độ đánh bại các đại kiện tướng thế giới.

Các thuật toán tiên tiến cũng chỉ là mở rộng hoặc cải tiến của thuật toán được mô tả trong bài báo này. Trong các bài báo tiếp theo chúng tôi sẽ lần lượt giới thiệu đến bạn đọc các phương pháp học đánh cờ hiện đại.

### Tài liệu

1. Martin Gardner. *Mathematical Games*, Scientific American, March 1962, reprinted in *The Unexpected Hanging and Other Mathematical Diversions*, pp. 93ff.
2. `https://www.rigb.org/christmaslectures08/html/activities/sweet-computer.pdf`
