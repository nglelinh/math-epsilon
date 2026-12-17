---
layout: epsilon_article
issue_slug: "so-18"
slug: "08-thuat-toan-giup-tang-toc-do-xet-nghiem-corona"
section: "Toán học ứng dụng"
title: "Thuật toán giúp tăng tốc độ xét nghiệm Corona"
author: "Smriti Mallapaty"
pages: "58–62"
year: 2020
lang: vi
permalink: /epsilon/so-18/thuat-toan-giup-tang-toc-do-xet-nghiem-corona/
---

*Smriti Mallapaty*  
*Lược dịch: Trịnh Diễm Anh*

Các nhà khoa học nói rằng việc xét nghiệm rộng rãi là điều cần thiết để kiểm soát việc lây lan virus. Tuy nhiên nhiều khu vực đang thiếu hụt những hóa chất cần thiết khi thực hiện xét nghiệm chẩn đoán. Ở một số quốc gia, các quan chức y tế đã bắt đầu sử dụng thuật toán mà lần đầu tiên được đưa ra trong chiến tranh thế giới thứ hai, đó là phương pháp xét nghiệm theo nhóm. Xét nghiệm theo nhóm là 1 lần xét nghiệm cho 1 mẫu của nhiều người. Các nhà nghiên cứu cho biết phương pháp này tiết kiệm thời gian, hóa chất và chi phí.

Roy Kishony là một nhà sinh học dịch tễ tại Technion — Israel Institute of Technology, Haifa đã phát biểu: *"Trong đại dịch toàn cầu hiện nay, làm xét nghiệm cho số lượng người bệnh khá lớn là rất cần, và gộp nhóm là một lựa chọn đáng quan tâm"*.

Các nước như Trung Quốc, Ấn Độ, Mỹ, ... cũng đang sử dụng phương pháp xét nghiệm nhóm. Có nhiều cách để tiến hành xét nghiệm nhóm, và các nhà khoa học của một số nước đang thử nghiệm với cách tốt nhất trong đại dịch lần này. Phần lớn ý tưởng của họ xuất phát từ lĩnh vực toán học, và đang được áp dụng cho một số bài toán quy mô như: Phát hiện ra những đèn bị lỗi trên cây Giáng Sinh, hoặc ước lượng tỷ lệ nhiễm HIV trong dân số.

Dror Baron, một nhà khoa học thông tin tại đại học tọa lạc Raleigh tiểu bang North Carolina, Hoa Kỳ phát biểu: *"Đã có hàng loạt đổi mới trong lĩnh vực này"*. Có 4 phương pháp nổi bật đang được thử nghiệm hiện nay.

## Phương pháp 1 và 2

Phương pháp này được sử dụng từ giang mai đến corona. Phương pháp đơn giản nhất của xét nghiệm nhóm đã được nhà kinh tế học Robert Dorfman đề xướng vào những năm 1940 để kiểm tra những người lính mắc bệnh giang mai.

Theo phương pháp này, một số lượng mẫu như nhau được thu thập từ gạc mũi và họng của những ca nhiễm SARS-CoV-2 sẽ được trộn lẫn thành nhóm (xem Phương pháp 1 trong hình bên dưới) và xét nghiệm một lần. Nhóm các mẫu xét nghiệm cho kết quả âm tính sẽ được loại bỏ. Nhưng với nhóm xét nghiệm cho kết quả dương tính thì từng mẫu trong nhóm này lại được xét nghiệm riêng lẻ. Các nhà khoa học ước tính kích cỡ nhóm hiệu quả nhất, và số lần xét nghiệm ít nhất dựa trên tỷ lệ nhiễm virus trong cộng đồng.

Tháng 5 vừa qua, chính quyền thành phố Vũ Hán, Trung Quốc đã sử dụng phương pháp 1 như một trong những nỗ lực xét nghiệm phần lớn cư dân của thành phố, và đạt được 10 triệu người chỉ sau hơn 2 tuần triển khai. Các mẫu của khoảng 2,3 triệu người đã được sử dụng phương pháp xét nghiệm nhóm, với 5 mẫu trong một nhóm và kết quả là 56 người bị nhiễm corona đã được tìm thấy.

![Phương pháp 1: 12 lần xét nghiệm](/public/epsilon/so-18/figures/fig08-1.svg)

Các nhà nghiên cứu cho biết cách này đạt hiệu quả nhất khi mà số lượng người bị nhiễm chiếm khoảng 1% dân số, bởi vì nhiều xét nghiệm là âm tính, điều này tiết kiệm hơn xét nghiệm nhiều người riêng lẻ.

![Phương pháp 2: 9 lần xét nghiệm](/public/epsilon/so-18/figures/fig08-2.svg)

Krishna Narayanan, một thuyết gia thông tin tại trường đại học Texas A&M cho rằng *"Đây là phương pháp đơn giản nhất"*, và ông nói thêm rằng *"Nhưng ở lượt xét nghiệm lần 2, vẫn có nhiều cách hiệu quả hơn xét nghiệm từng người riêng lẻ"*.

Thêm một phiên bản tốt hơn, đó là có thêm các lượt xét nghiệm nhóm trước khi xét nghiệm riêng lẻ (xem Phương pháp 2 trong hình bên trên). Thêm lượt xét nghiệm nhóm sẽ giảm số người cần được xét nghiệm riêng lẻ.

Tuy nhiên cách tiếp cận này chậm, vì phải mất vài giờ để có kết quả xét nghiệm nhóm. Wilfred Ndifon, nhà sinh học thuộc viện Khoa học toán Châu Phi, Kigali, Rwanda phát biểu *"Đây là một bệnh lây lan và bùng phát nhanh. Chúng ta cần câu trả lời nhanh hơn nhiều so với phương pháp này đang có"*.

## Phương pháp 3: Đa chiều

Ndifon và đồng nghiệp đã cải tiến phương pháp của Dorfman, họ thử nghiệm tại Rwanda, và giảm được số lượng xét nghiệm cần làm. Ở lượt xét nghiệm đầu, họ làm giống như cách của Dorfman. Tuy nhiên đối với các nhóm có kết quả dương tính, ở lượt xét nghiệm thứ 2, họ phân chia các mẫu trùng nhau vào các nhóm.

Hãy tưởng tượng một ma trận vuông với 9 mẫu, mỗi mẫu đại diện cho dịch được lấy từ một người (xem Phương pháp 3 trong hình bên dưới). Các mẫu trong mỗi hàng được xét nghiệm như một nhóm, và các mẫu trong mỗi cột cũng được xét nghiệm như một nhóm, tổng cộng có 6 nhóm xét nghiệm, và mỗi mẫu sẽ được xét nghiệm ở hai nhóm. Nếu một mẫu chứa RNA của SARS-CoV-2, thì cả hai xét nghiệm sẽ dương tính, điều này dễ dàng xác định được người bị nhiễm. Các nhà nghiên cứu mô tả ý tưởng trong một bản tin vào ngày 30 tháng Tư.

![Phương pháp 3: 9 lần xét nghiệm nhưng chỉ cần 2 lượt](/public/epsilon/so-18/figures/fig08-3.svg)

Theo lời của Neil Turok, nhà vật lý lý thuyết tại đại học Edinburgh, anh cũng là người đồng nghiên cứu thì việc tăng đa chiều, ví dụ từ hình vuông thành khối lập phương cho phép kích cỡ nhóm lớn hơn và hiệu quả cao hơn.

Ndifon, thành viên lực lượng đặc nhiệm Covid ở Rwanda nói rằng xét nghiệm nhóm là phần trong kế hoạch của chính phủ nhằm xác định và cách ly nhanh chóng người bị nhiễm. Ông và các đồng sự ước tính phương pháp của họ có thể cắt giảm chi phí xét nghiệm của một người từ 9 USD xuống còn 0.75 USD. Các nhà nghiên cứu đang thực hiện các thí nghiệm để biết liệu thực tế thì số mẫu trong 1 xét nghiệm là bao nhiêu mà vẫn đảm bảo được kết quả dương tính.

Leon Mutesa là nhà di truyền học tại Rwanda, là nhà đồng nghiên cứu và cũng là thành viên lực lượng đặc nhiệm Covid ở Rwanda bảo rằng trong phòng thí nghiệm, ông ấy đang có thể xác định được mẫu dương tính trong một nhóm hỗn hợp gồm 100 mẫu.

Tuy nhiên Sigrun Smola, một chuyên gia về virus phân tử ở Trung tâm y tế Saarland tại Homburg, Đức và là người đang tiến hành xét nghiệm lên tới 20 mẫu mỗi nhóm nói rằng để bảo đảm độ chính xác, bà không khuyến khích có nhiều hơn 30 mẫu mỗi nhóm cho một xét nghiệm. Một nhóm lớn sẽ khó khăn hơn trong việc tìm ra virus đồng thời cũng sẽ làm giảm đi cơ hội tìm ra những trường hợp dương tính. Smola cũng hoài nghi về ứng dụng của kỹ thuật cắt khối trong xét nghiệm thông thường. Bà ấy nói thêm *"Nếu bạn nói điều này với kỹ thuật viên xét nghiệm, họ sẽ nói là nó quá lộn xộn, và họ muốn cách đơn giản hơn"*.

Ndifon còn nói thêm là nhóm của ông ấy đang phát triển phần mềm ứng dụng để tự động xếp các mẫu.

## Phương pháp 4: Giải pháp 1 lượt

Các nhà khoa học thậm chí nói rằng hai vòng xét nghiệm là quá nhiều đối với việc kiềm chế một loại virus đang lây lan quá nhanh như SARS-CoV-2. Các kỹ thuật viên trong thí nghiệm phải chờ kết quả từ vòng đầu tiên đến cuối cùng, điều này làm chậm quá trình, Manoj Gopalkrishnan một nhà khoa học máy tính tại viện công nghệ Bombay, Ấn Độ đã phát biểu.

Thay vào đó, Gopalkrishnan đề xuất thực hiện xét nghiệm 1 lượt với nhiều nhóm chồng chéo nhau. Điều này sẽ tăng số lượng xét nghiệm lên nhưng lại giảm thời gian chờ kết quả xét nghiệm, tuy nhiên sẽ mất nhiều thời gian cho việc tạo lập các nhóm mẫu bởi vì có thêm nhiều nhóm nghĩa là có thêm nhiều mẫu cần được trích xuất.

Cách tiếp cận của Gopalkrishnan liên quan đến việc trộn lẫn các mẫu trong nhiều nhóm xét nghiệm khác nhau, và đang dùng kỹ thuật của Kirkman tức là dùng các quy tắc về cách phân phối mẫu. Hãy tưởng tượng một ma trận phẳng trong đó mỗi hàng đại diện cho một xét nghiệm và mỗi cột đại diện cho một mẫu (xem Phương pháp 4 trong hình bên dưới). Nói chung, mọi xét nghiệm phải có cùng số lượng mẫu và số lần xét nghiệm của mỗi mẫu là giống nhau.

![Phương pháp 4: 6 lần xét nghiệm 1 lượt cho 9 người](/public/epsilon/so-18/figures/fig08-4.svg)

Nhưng Narayanan nói rằng phương pháp này đòi hỏi nhiều xét nghiệm hơn để bảo đảm mức độ chính xác như cách xét nghiệm nhiều vòng. Cách tiếp cận của phương pháp một lượt này là xét nghiệm số lượng lớn các mẫu cùng một lúc, điều này có thể gây khó khăn. Ông nói thêm *"Một kỹ thuật viên xét nghiệm không thể làm điều này, điều này cần một hệ thống robot"*.

Để đơn giản trong phòng thí nghiệm, Gopalkrishnan và các đồng nghiệp đã phát triển một ứng dụng di động, ứng dụng này sẽ chỉ ra cho người dùng cách thức để trộn mẫu. Theo kết quả chưa được công bố rộng rãi từ phòng thử nghiệm lâm sàng ở Mumbai (Ấn Độ), Gopalkrishnan nói rằng chỉ với 48 xét nghiệm, đã xác định được 5 mẫu dương tính trong 320 mẫu.

Các nhà nghiên cứu ở Israel thì đang sử dụng hệ thống tự động và một ứng dụng tương tự như hệ thống test một lượt. Moran Szwarcwort-Cohen, người đứng đầu phòng thí nghiệm virus Rambam Health Care Campus, Haifa nói rằng nhóm của bà ấy đang đánh giá lại hệ thống và kết quả khả quan.

## Tài liệu tham khảo

1. `https://www.nature.com/articles/d41586-020-02053-6`
