---
layout: epsilon_article
issue_slug: "so-24"
slug: "06-kiem-chung-noi-dung-tren-mang-xa-hoi"
section: "Toán học ứng dụng"
title: "Kiểm chứng nội dung trên mạng xã hội - Một vài bài học từ cuộc chiến Nga - Ukraine"
author: "Sohail Ahmed Khan, Jan Gunnar Furuly, Henrik Brattli Vold, Rano Tahseen, Đặng Nguyễn Đức Tiến"
pages: "74–89"
year: 2023
lang: vi
permalink: /epsilon/so-24/kiem-chung-noi-dung-tren-mang-xa-hoi/
---

*Sohail Ahmed Khan, Jan Gunnar Furuly, Henrik Brattli Vold, Rano Tahseen, Đặng Nguyễn Đức Tiến*

**Giới thiệu.** Trong số này, Epsilon trân trọng chia sẻ với độc giả một số phương pháp xác định tính chính xác và độ tin cậy của ảnh và video trên mạng xã hội từ bài báo *"Online Multimedia Verification with Computational Tools and OSINT: Russia-Ukraine Conflict Case Studies"* (có thể tải tại: [https://arxiv.org/pdf/2310.01978.pdf](https://arxiv.org/pdf/2310.01978.pdf)). Bài báo này giới thiệu các quy trình xác minh, các công cụ, và nghiên cứu thực tế liên quan đến xung đột Nga-Ukraine trong khoảng thời gian từ tháng 4 đến tháng 12 năm 2022.

Chúng tôi chọn lọc và dịch lại một phần từ nội dung của bài báo để mang đến cho quý độc giả cái nhìn tổng quan về cách sử dụng các công cụ tính toán hiện đại trong quá trình xác minh thông tin trực tuyến. Chúng tôi hy vọng rằng thông tin này sẽ giúp làm rõ vai trò quan trọng của các công cụ mới cũng như phương pháp sử dụng chúng trong việc duy trì thông tin chính xác và chống lại thông tin sai lệch.

---

## 1. Quy trình xác minh

Một trong những quy trình kiểm tra ảnh và video trực tuyến được các tổ chức lớn hay sử dụng là mô hình 5 bước. Mô hình này được đề xuất bởi Bellingcat ([www.bellingcat.com](https://www.bellingcat.com)) [2, 4] và trong cuộc chiến giữa Nga và Ukraine, Faktisk Verifiserbar cũng đã sử dụng cùng một quy trình 5 bước tương tự như vậy. Quy trình này được tóm tắt trong Hình 1 như sau:

![Hình 1. Mô hình kiểm tra thông tin 5 bước được sử dụng bởi các tổ chức truyền thông, bao gồm Bellingcat, First Draft News, Faktisk và nhiều tổ chức khác.](/public/epsilon/so-24/figures/fig06-1.svg)

*Hình 1. Mô hình kiểm tra thông tin được sử dụng bởi các tổ chức truyền thông, bao gồm Bellingcat, First Draft News, Faktisk và nhiều tổ chức khác.*

> **Faktisk và Faktisk Verifiserbar là ai?**  
> Faktisk ([faktisk.no](https://www.faktisk.no/)) là tổ chức kiểm chứng sự thật được thành lập trên sự hợp tác giữa một số công ty truyền thông lớn tại Na Uy, bao gồm công ty truyền thông quốc gia NRK ([nrk.no](https://www.nrk.no/)), tập đoàn truyền thông Schibsted ([schibsted.com](https://schibsted.com/)) và báo tự do Dagbladet ([dagbladet.no](https://www.dagbladet.no/)). Faktisk là một thành viên của Mạng lưới Kiểm chứng Sự thật Quốc tế và được thành lập vào năm 2017. Năm 2018, Faktisk thông báo hợp tác với Facebook để kiểm chứng nội dung trên nền tảng này.  
> Năm 2022, Faktisk thành lập một đội đặc biệt có tên là Faktisk Verifiserbar. Đội này bao gồm các phóng viên, nghiên cứu viên và người kiểm chứng sự thật từ nhiều công ty truyền thông khác nhau trên toàn Na Uy, họ cùng nhau làm việc để xác minh nội dung hình ảnh và tin tức từ xung đột Ukraine.

### 1.1. Năm bước kiểm tra cơ bản

- **Nguồn.** Xác định nguồn thông tin (nó đã đăng ở đâu?) là một trong những thao tác cơ bản và quan trọng nhất. Nếu nguồn không được kiểm tra, các bước xác minh tiếp theo như xác định địa điểm, thời gian và động cơ có thể sẽ không còn ý nghĩa, ảnh hưởng đến tính toàn vẹn của quá trình xác minh. Do đó, bước quan trọng và quyết định đầu tiên là xác định đâu là nguồn gốc của nội dung, để đảm bảo rằng nó chưa được chia sẻ trước đó trong ngữ cảnh khác.
- **Ai?** Quá trình xác minh ai đứng sau hình ảnh/video bao gồm việc xác định cá nhân hoặc tổ chức có trách nhiệm tạo ra hoặc chụp nội dung gốc. Thông qua một cuộc điều tra toàn diện về nội dung họ đã chia sẻ trong quá khứ cũng như hoạt động trên mạng xã hội của họ, ta có thể thu được thông tin quan trọng trong kiểm định thông tin. Hiểu một cách đơn giản, các nguồn chính thống được tin cậy nhiều hơn là những nguồn đã có lịch sử đưa tin sai lệch.
- **Ở đâu?** Yếu tố này tập trung vào việc xác định vị trí địa lý nơi hình ảnh hay video được ghi nhận. Thông qua phân tích cẩn thận các dấu hiệu, thông tin về địa danh và yếu tố đặc biệt trong ảnh và video, các nhà điều tra cố gắng xác định vị trí của nội dung với vị trí được tuyên bố. Quá trình này thường liên quan đến việc sử dụng các công cụ định vị địa lý, ảnh vệ tinh và dữ liệu bản đồ để tham chiếu chúng lại với thông tin trong ảnh và video.
- **Khi nào?** Trong quá trình xác minh, việc xác định khoảng thời gian chính xác (còn được gọi là *Chronolocation*) hoặc ngữ cảnh thời gian nơi ảnh được chụp hoặc nơi sự kiện xảy ra cũng rất quan trọng. Bằng cách phân tích các chỉ số khác nhau như thông tin metadata hoặc các chi tiết trong ảnh/video như bóng nắng, thời tiết, thời gian trong ngày, v.v., các chuyên gia kiểm tra thông tin có thể xác định khoảnh khắc hoặc giai đoạn cụ thể khi sự kiện diễn ra hoặc khi ảnh được chụp. Quá trình xác minh này giúp phát hiện các trường hợp có thể bị biến tấu, thao túng hoặc thông tin lỗi thời.
- **Tại sao?** Việc tìm hiểu "Tại sao" một hình ảnh/video cụ thể được chia sẻ là gần như không thể, vì động cơ chia sẻ nội dung là rất khác nhau. Trong khi một số người chia sẻ nội dung không có mục đích xấu, những người khác có thể có động cơ phức tạp hơn. Hiểu rõ động cơ cơ bản rất quan trọng để đánh giá mức độ đáng tin cậy của chúng.

---

## 2. Một số trường hợp từ cuộc chiến Nga-Ukraine

Phần này cung cấp một cái nhìn tổng quan về quy trình của Faktisk Verifiserbar để thực hiện xác minh nội dung đa phương tiện hình ảnh đối với xung đột Ukraine, sử dụng năm yếu tố xác minh được trình bày trước đó.

### 2.1. Xác định nguồn

Có nhiều phương pháp để xác thực hình ảnh hoặc video. Trong số đó, tìm kiếm hình ảnh ngược là phương pháp phổ biến nhất. Phương pháp này bao gồm việc tải lên hình ảnh (hoặc một khung hình trong trường hợp video) lên các công cụ tìm kiếm như Google, Bing hoặc Yandex ([yandex.com](https://yandex.com)), hoặc sử dụng các công cụ chuyên dụng như TinEye ([tineye.com](https://tineye.com)) hoặc Google Lens ([lens.google](https://lens.google)) để tìm kiếm ảnh tương tự. Đối với xác minh video, plugin xác minh InVid-WeVerify ([weverify.eu/verification-plugin](https://weverify.eu/verification-plugin)) [5] thường được sử dụng. Plugin này hỗ trợ trích xuất các khung hình riêng lẻ từ video để thực hiện tìm kiếm hình ảnh ngược. Ngoài ra, các chương trình phần mềm như VLC ([videolan.org](https://www.videolan.org)) hoặc Adobe Premiere ([adobe.com/products/premiere.html](https://www.adobe.com/products/premiere.html)) đôi khi được sử dụng để trích xuất các khung hình chính (*keyframe*) từ video. Bằng cách thực hiện tìm kiếm hình ảnh ngược, chúng ta có thể phát hiện sự thay đổi hoặc bối cảnh sử dụng không đúng của hình ảnh hoặc video.

Một cách thức khác cũng rất phổ biến là phân tích dữ liệu kết xuất (*metadata*) từ hình ảnh hoặc video. Dữ liệu kết xuất chứa rất nhiều thông tin quan trọng, đặc biệt về thời gian và địa điểm. Dựa trên đó, độ tin cậy của ảnh và video sẽ được kiểm tra dễ dàng hơn. Tuy nhiên, cần lưu ý rằng đa phần dữ liệu kết xuất không có trong ảnh hay video được tải lên từ các mạng xã hội. Nguyên nhân là do những hệ thống mạng xã hội thường loại bỏ dữ liệu kết xuất trong quá trình tải lên để tiết kiệm không gian lưu trữ [3]. Hơn nữa, thông tin từ dữ liệu kết xuất có thể bị sửa đổi hoặc làm giả mạo khá đơn giản. Bên cạnh dữ liệu kết xuất, đôi khi việc nhúng các dấu mờ (*watermark*) hoặc logo trong một số hình ảnh và video cũng rất hữu ích trong việc xác định nguồn gốc của nội dung và cung cấp thông tin hữu ích cho các cuộc điều tra tiếp theo.

Bên cạnh các cách thức trên, các nhà báo cũng thường sử dụng phương pháp tìm kiếm theo từ khóa trên nhiều nền tảng khác nhau, như Telegram, Twitter và Discord, bằng cách áp dụng các truy vấn liên quan đến sự kiện được mô tả trong hình ảnh hoặc video. Các chiến lược này giúp họ thu thập thêm thông tin về nguồn gốc của nội dung. Đôi khi, các phần mềm nhận diện khuôn mặt như PimEyes ([pimeyes.com](https://pimeyes.com)) và Search4faces ([search4faces.com](https://search4faces.com)) cũng được sử dụng khi kiểm định thông tin với các nhân vật nổi tiếng.

Một ví dụ về việc sử dụng ảnh cũ để lan truyền thông tin sai lệch là trường hợp của một binh sĩ Ukraina có tên là Orest. Hình ảnh của anh ta với một chữ vạn[^1] được khắc trên lưng bởi binh sĩ Nga đã lan truyền trên mạng và được chia sẻ bởi nhiều người dùng, bao gồm cả một cựu binh quân đội Na Uy và một chuyên gia chiến tranh Ukraine nổi tiếng, Arne Bård Dalshaug. Để xác minh tính xác thực của hình ảnh, Faktisk Verifiserbar thực hiện tìm kiếm hình ảnh ngược đơn giản, và họ nhanh chóng xác định ảnh đã được sử dụng trước đó trong một ngữ cảnh không liên quan *(Hình 2 trong bản in cho thấy ảnh gốc và kết quả tìm kiếm hình ảnh ngược do Faktisk Verifiserbar thực hiện)*.

[^1]: Chữ Vạn hoặc *swastika* là một hình dạng hình học và nó được sử dụng như một biểu tượng của thần linh và tâm linh trong các tôn giáo Ấn Độ. Ở phương Tây, nó là biểu tượng của điềm lành và may mắn cho đến những năm 1930, khi nó bị lợi dụng thành một biểu tượng đặc trưng của Đức Quốc xã như là một biểu tượng của bản sắc Aryan và do đó bị kỳ thị bởi sự phân biệt chủng tộc và chống chủ nghĩa phân biệt chủng tộc. *(Theo Wikipedia)*

Faktisk Verifiserbar cũng đã điều tra một trường hợp khác liên quan đến nội dung sai ngữ cảnh được chia sẻ trên mạng xã hội liên quan đến xung đột ở Ukraine. Vào ngày 29 tháng 8 năm 2022, một video xuất hiện cho thấy một binh sĩ Nga đang gặp khó khăn. Trong đoạn video, binh sĩ này đã khóc trước camera trong khi âm thanh của vũ khí nổ phát ra phía sau. Phụ đề khẳng định rằng binh sĩ này là người Nga và đang chịu áp lực lớn ở vùng Kherson, trong chiến dịch phản công của Ukraine chống lại lực lượng Nga vào thời điểm đó.

Bằng cách sử dụng công cụ nhận diện khuôn mặt PimEyes và thực hiện tìm kiếm hình ảnh ngược, Faktisk Verifiserbar phát hiện ra rằng cùng một video đã được công bố trước đó vào năm 2019, xuất hiện trên kênh truyền hình Kazakhstan KTK và cơ quan truyền thông của Nga Sputnik. Trong bản tin của KTK, binh sĩ trong video nói: *"Nếu con không sống sót, bố mẹ, con yêu bố mẹ"* *(Hình 3 trong bản in đối chiếu khung hình bị gắn phụ đề sai lệch với bản tin gốc năm 2019 của KTK)*.

### 2.2. Xác định người đăng nội dung

Yếu tố quan trọng khác của việc kiểm chứng là xác định danh tính của người tạo ra, tải lên hoặc chia sẻ nội dung gốc, và nếu có thể, thiết lập liên lạc với họ. Thông thường, nhà báo sẽ đặt câu hỏi quan trọng cho những người này, như vị trí mà họ đang có mặt khi quay lại đoạn phim, nhận xét của họ về sự kiện và loại thiết bị sử dụng để quay lại nội dung. Phỏng vấn người hoặc tổ chức này giúp phát hiện ra bất kỳ thông tin giả mạo nào đang được phổ biến, có chủ ý hay không chủ ý. Bằng cách đặt câu hỏi trực tiếp, nhà báo thường khiến người đó thừa nhận nếu họ thực sự không quay lại đoạn phim. Hơn nữa, câu trả lời cho những câu hỏi này có thể được kiểm chứng bằng thông tin có sẵn, chẳng hạn như kiểm tra dữ liệu Exif trong một ảnh hoặc so sánh video với Google Street View. Trong trường hợp hình ảnh hoặc video được tải lên một mạng xã hội, thông tin về dữ liệu kết xuất thường bị mất, nhưng nhà báo cũng có thể yêu cầu tập tin gốc, hoặc bằng chứng hỗ trợ bổ sung, chẳng hạn như hình ảnh hoặc video bổ sung, để xác minh vị trí của người đó tại địa điểm.

Trong trường hợp không thể thiết lập liên lạc với người/tổ chức đã tải lên hoặc chia sẻ nội dung trực tuyến, các nhà báo sử dụng các phương pháp thay thế để xác minh nội dung. Một phương pháp là thực hiện phân tích trên mạng xã hội bằng cách tìm kiếm người dùng (bằng cách sử dụng tên người dùng, thông tin liên quan khác) đã chia sẻ nội dung trên các nền tảng mạng xã hội nổi bật khác, diễn đàn trực tuyến và các công cụ tìm kiếm người như PeopleFinder.com ([peoplefinder.com](https://www.peoplefinder.com)), Spokeo.com ([spokeo.com](https://www.spokeo.com)), Webmii.com ([webmii.com](https://webmii.com)), hoặc Pipl.com ([pipl.com](https://pipl.com)). Trong trường hợp một trang web đang được điều tra, các công cụ trực tuyến như Who.is ([who.is](https://who.is)), DNSChecker.org ([dnschecker.org](https://dnschecker.org)) và các công cụ tìm kiếm tên miền tương tự khác có thể được sử dụng. Một giải pháp khác là phân tích thông tin từ dữ liệu kết xuất liên quan đến nội dung nếu có sẵn. Có nhiều công cụ trực tuyến để trích xuất và phân tích thông tin kiểu này như exifdata.com ([exifdata.com](https://exifdata.com)), Forensically ([29a.ch/photo-forensics](https://29a.ch/photo-forensics)), FotoForensics ([fotoforensics.com](https://fotoforensics.com/)) hoặc FotoVerifier ([fotoverifier.eu](https://fotoverifier.eu/)) [6].

Bằng cách tiến hành phân tích kỹ lưỡng về tương tác, bài đăng và sự tương tác với người khác, các nhà báo có thể phát triển một hiểu biết rõ ràng về tính uy tín, nhất quán và động cơ tiềm ẩn của người đăng.

Cuối cùng, phần mềm nhận dạng khuôn mặt như PimEyes cũng có thể được sử dụng để hỗ trợ trong quá trình xác minh. Bằng cách sử dụng ảnh của người tải lên, phần mềm này có thể thực hiện tìm kiếm trên internet để xác định các trường hợp khác nơi cùng một khuôn mặt xuất hiện. Điều này có thể giúp xác minh xem người đứng sau nội dung có sự hiện diện trực tuyến nhất quán hay không, hoặc liệu danh tính của họ có liên quan đến các hoạt động hoặc tài khoản khác không.

### 2.3. Xác định địa điểm

Faktisk Verifiserbar sử dụng rất nhiều công cụ bản đồ trực tuyến để xác định vị trí các sự kiện trong ảnh và video liên quan đến xung đột Nga-Ukraine. Các công cụ quan trọng mà họ tin dùng là Google Maps, Google Earth Pro, Yandex Maps ([yandex.com/maps](https://yandex.com/maps/)), Planet Labs và NASA FIRMS ([firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov/)). Dưới đây là minh họa về trường hợp vụ nổ tại căn cứ không quân Engels ở Nga vào ngày 5 tháng 12 năm 2022, sử dụng hình ảnh vệ tinh thu được từ Planet Labs.

Telegram và Twitter chia sẻ vụ nổ do drone tấn công gần căn cứ không quân Engels ở vùng Saratov vào ngày 5 tháng 12 năm 2022, cách biên giới Ukraine khoảng 74 km. Hai video CCTV từ các căn hộ gần đó đã ghi lại vụ nổ, tuy nhiên, vị trí chính xác và liên kết trực tiếp đến căn cứ không quân vẫn chưa được xác nhận vào thời điểm đó.

Để điều tra, Faktisk Verifiserbar bắt đầu thu thập bằng chứng liên quan đến sự kiện này. Họ thu được hình ảnh vệ tinh của căn cứ từ Planet Labs, tập trung đặc biệt vào tuần trước sự kiện được tố cáo. Phân tích hình ảnh này đã chỉ ra sự hiện diện của các máy bay ném bom chiến lược, bao gồm máy bay Tu-160 và Tu-95, đậu tại căn cứ không quân. Đáng chú ý, không có dấu hiệu nào về tổn thất đối với cả căn cứ lẫn máy bay. Ảnh vệ tinh của căn cứ vào ngày Chủ Nhật, 4 tháng 12 năm 2022 *(Hình 4(B) trong bản in)* — một ngày trước khi vụ nổ được cho là đã xảy ra — không cho thấy bất thường. Tuy nhiên, hình ảnh thu được từ Planet Labs vào thứ Ba, 6 tháng 12, lúc 08:00 giờ Na Uy, tiết lộ một sự kiện quan trọng tại căn cứ Engels: hình ảnh vệ tinh thể hiện một máy bay Tu-95 với cánh quạt bao quanh bởi bọt chống cháy, và nhiều nhân viên và xe cứu hỏa *(Hình 4(A) trong bản in)*.

Faktisk Verifiserbar cũng tiến hành phân tích các video ghi lại vụ nổ từ xa. Hai video được ghi lại bởi camera giám sát và chia sẻ trên Telegram về vụ nổ đã cung cấp bằng chứng quan trọng *(Hình 4(C) trong bản in, quay cách căn cứ không quân khoảng 3 km)*. Các địa điểm được mô tả trong video đã được kiểm tra với Google Street View để xác nhận tính chính xác của chúng. Tính toán về tốc độ âm thanh đã xác nhận rằng những địa điểm này gần với sân bay và hướng vụ nổ trong đoạn video giám sát trùng khớp với khu vực của căn cứ không quân. Với thông tin tổng hợp này, rõ ràng có một vụ nổ đã xảy ra tại căn cứ không quân Engels, có thể gây tổn thất cho một máy bay.

Trong trường hợp *"Rửa xe Donetsk"*, các công cụ Google Maps, VLC, Google Translate và Yandex Maps đã đóng một vai trò quan trọng trong việc kiểm chứng một video trực tuyến được chia sẻ trên mạng xã hội. Video này quay từ một chiếc xe đang di chuyển, cho thấy một viên đạn pháo trên đường ở Donetsk. Faktisk Verifiserbar đã sử dụng VLC Media Player để trích xuất các khung hình tập trung vào các đặc điểm đặc biệt như mặt tiền nhà và biển hiệu rửa xe. Google Translate đã giúp dịch thuật ngữ tiếng Ukraina cho "rửa xe", và Yandex Maps đã cung cấp các địa điểm tiềm năng ở Donetsk, sau đó được xác nhận thông qua Google Maps và Yandex Maps, sử dụng Street View để phù hợp với các mặt tiền nhà *(Hình 5 trong bản in)*. Lưu ý rằng, quá trình kiểm tra khá phức tạp do hình ảnh Yandex lỗi thời từ năm 2010, nên hình ảnh Google Street View (dù cũng đã rất cũ, từ 2011) đã đóng vai trò quan trọng trong việc xác định địa điểm.

### 2.4. Xác minh thời điểm

Một tin tức có thể được chia sẻ nhiều lần trên các nền tảng khác nhau, mỗi nền tảng lại có một dấu thời gian riêng biệt và điều này tạo ra một thách thức trong việc xác định chính xác thời điểm nội dung được tạo ra.

Đối với các đối tượng chuyên nghiệp, ví dụ với nhà báo, họ thường ghi rõ ngày và giờ chụp khi đăng một ảnh hay video. Điều này cung cấp một tham chiếu đáng tin cậy trong quá trình kiểm chứng thông tin. Tuy nhiên, người dùng thông thường thường không cung cấp ngày chính xác của nội dung họ chia sẻ.

Để xác định thời điểm, cách phổ biến nhất là căn cứ trên thông tin từ dữ liệu kết xuất, phổ biến nhất là từ Exif headers đối với ảnh. Các dữ liệu này giữ thông tin quý giá về ngày, giờ, thiết bị, cài đặt máy ảnh và thậm chí là vị trí GPS. Tuy nhiên, khi nội dung được tải xuống từ mạng xã hội, các Exif headers thường được loại bỏ để tiết kiệm không gian lưu trữ [3]. Để vượt qua hạn chế này, các nhà báo có thể yêu cầu hình ảnh hoặc video gốc trực tiếp từ nhân chứng tại chỗ hoặc người chia sẻ nội dung [4]. Bằng cách thu được tập tin gốc, dữ liệu Exif có thể được kiểm tra để xác minh tính chính xác và thiết lập một dòng thời gian đáng tin cậy hơn. Lưu ý quan trọng là phải thận trọng khi xác minh thông tin được tìm thấy trong Exif, vì nó có thể dễ dàng được sửa đổi.

Khi không có thông tin từ dữ liệu kết xuất, Faktisk Verifiserbar sử dụng các kỹ thuật thay thế như phân tích bóng, và phân tích lịch sử thời tiết. Các phương pháp này cho phép họ đưa ra ước tính xấp xỉ về thời điểm. Dưới đây là một ví dụ về cách Faktisk Verifiserbar suy luận và ước tính về thời điểm bằng cách xem xét chi tiết hình ảnh và nghiên cứu lịch sử thời tiết.

Giữa tháng 5 năm 2022, Faktisk Verifiserbar nhận được một báo cáo về một video cho rằng Nga đang vận chuyển tên lửa về biên giới với Phần Lan. Video được quay từ một chiếc xe ô tô, mô tả một đoàn xe chở tên lửa quân sự di chuyển trên một con đường cao tốc. Phần mô tả đi kèm gợi ý rằng hoạt động này là một phản ứng với việc Phần Lan đang theo đuổi việc gia nhập NATO.

Để xác minh tính xác thực của video và xác định vị trí, Faktisk Verifiserbar thực hiện một cuộc điều tra toàn diện. Bằng cách xem xét kỹ lưỡng các chi tiết hình ảnh trong video và phân tích mạng lưới đường cao tốc Nga, Faktisk Verifiserbar đã thành công trong việc xác định địa điểm quay chính xác. Điều này được thực hiện bằng cách xác định các biển hướng cụ thể hiển thị trong đoạn video đối chiếu với Google Street View *(Hình 6 trong bản in)*. Địa điểm được xác nhận được tìm thấy cách Vyborg khoảng một giờ mười lăm phút lái xe, cách biên giới Phần Lan 127 kilomet. Qua những nỗ lực xác minh này, Faktisk Verifiserbar đã đưa ra một số thông tin về ngữ cảnh và độ chính xác của video đang được thảo luận.

Tuy nhiên, việc xác định liệu video có được quay sau khi quá trình khởi động của NATO bắt đầu đối mặt với một thách thức khác. Để giải quyết vấn đề này, Faktisk Verifiserbar đối chiếu dữ liệu về thời tiết để xác định khoảng thời gian có thể cho việc quay video. Bằng cách xem xét hình ảnh từ vệ tinh từ Sentinel Hub ([sentinel-hub.com](https://www.sentinel-hub.com)), họ đã được xác nhận rằng tuyết vẫn còn tồn tại trong khu vực ít nhất là đến ngày 23 tháng 4 năm 2022. Vì video không có dấu hiệu của tuyết, thông tin này đóng vai trò quan trọng trong việc thu hẹp khả năng ngày mà video được ghi hình. Đáng chú ý, video cho thấy các cánh gạt kính chắn gió đang hoạt động, cho thấy có mưa vào ngày quay video. Để xác minh điều này, Faktisk Verifiserbar tham khảo dữ liệu thời tiết lịch sử từ Weather.com ([weather.com](https://weather.com)) để xác định những ngày có báo cáo về mưa trong khu vực *(Hình 7 trong bản in đánh dấu các ngày có mưa trong tháng 4 và tháng 5 năm 2022)*. Mặc dù không thể xác định một cách tuyệt đối rằng đoạn video là từ ngày 16 tháng 5, sự kết hợp giữa dữ liệu lịch sử thời tiết và hình ảnh từ vệ tinh Sentinel Hub cho thấy video đã được ghi lại vào tháng 5, chứ không phải tháng 4 — tháng mà Phần Lan bắt đầu quá trình gia nhập NATO.

Trong một cuộc điều tra khác liên quan đến xung đột Ukraine, Faktisk Verifiserbar nghiên cứu một vụ cháy lớn tại thành phố Bryansk của Nga. Sự kiện thu hút sự chú ý khi các phương tiện truyền thông nhà nước Nga cáo buộc Ukraine chịu trách nhiệm về việc tấn công hai kho nhiên liệu trong thành phố. Tuy nhiên, việc xác minh các video mô tả vụ việc trở nên khó khăn do điều kiện ánh sáng kém. Tình hình này rất quan trọng vì có thể đánh dấu lần đầu tiên Ukraine tấn công lại lãnh thổ Nga trong xung đột này. Để làm sáng tỏ vấn đề, Faktisk Verifiserbar sử dụng các công cụ bản đồ trực tuyến như Google Maps và NASA FIRMS. Bằng cách sử dụng bản đồ hỏa hoạn của NASA *(Hình 8 trong bản in đối chiếu khung hình video kho nhiên liệu cháy với ảnh NASA FIRMS qua 4 ngày khác nhau, cho thấy nhiệt độ cao tại khu vực kho nhiên liệu nằm giữa ngày 24 và 25 tháng 4)*, các nhà báo đã xác nhận ngày của các vụ tấn công, cung cấp bằng chứng mạnh mẽ cho việc xác thực sự kiện thật sự xảy ra.

### 2.5. Tại sao nó được chia sẻ trực tuyến?

Hiểu động cơ đằng sau của nội dung được chia sẻ rất quan trọng cho việc xác minh tính xác thực của nó. Sự hiểu biết này giúp đánh giá độ tin cậy, phát hiện sự chỉnh sửa và khám phá động cơ nhằm được thúc đẩy bởi mục tiêu cụ thể. Nó cũng bảo vệ khỏi định kiến cá nhân, đảm bảo báo cáo công bằng và chân thật. Nghiên cứu động cơ của nội dung là một phần quan trọng của quá trình xác minh, thúc đẩy tính chính xác và báo cáo đạo đức.

Chúng tôi trình bày một trường hợp được Faktisk Verifiserbar điều tra, tập trung vào một video tuyên truyền lan truyền trên mạng xã hội vào đầu tháng 9 năm 2022. Video này tuyên bố là sản phẩm của Gazprom, một công ty năng lượng Nga sở hữu cả do nhà nước và tư nhân. Nó trưng bày điều kiện băng giá tại châu Âu do sự ngừng cung cấp khí do các biện pháp trừng phạt. Video đã được nhiều người Nga chia sẻ mạnh mẽ và sau đó được các tài khoản truyền thông xã hội phương Tây chia sẻ, làm tăng cường sự lan truyền của nó.

Sau cuộc điều tra, Faktisk Verifiserbar không tìm thấy bất kỳ video chính thức nào được Gazprom chia sẻ phù hợp với nội dung mô tả. Tuy nhiên, bằng chứng trực tuyến tiếp theo đã nảy sinh, chỉ ra rằng video lan truyền không phải do Gazprom sản xuất, mà do một nhà báo Nga tên là Arthur Khodyrev tạo ra. Khi được hỏi về video (không phải bởi Faktisk Verifiserbar), Khodyrev thừa nhận đã tạo nó theo quyết định cá nhân mà không có bất kỳ động cơ về tiền bạc nào. Mục đích video là để cảnh báo cho châu Âu về những hậu quả của việc áp đặt trừng phạt lên Nga và kiên quyết không mua khí của nước này, mà ông gọi là một hình thức "tự sát khí đốt".

Sau khi tiến hành cuộc điều tra bổ sung vào nhà báo Arthur Khodyrev, Faktisk Verifiserbar đã khám phá một số chi tiết đáng chú ý. Đầu tiên, phát hiện rằng video nói trên được tạo thành từ nhiều đoạn clip đã tồn tại được ghép lại. Thứ hai, việc bao gồm các đoạn phim về thành phố Krasnoyarsk ở Siberia được coi là không liên quan vì nó không liên quan đến mạng lưới khí đốt Nga. Cuối cùng, âm nhạc nền được sử dụng trong video có chất lượng thấp, vì nó được trích xuất từ một bản thu trực tiếp của một bài hát đã được tải lên YouTube vào năm 2016. Bằng cách xem xét kỹ lưỡng tất cả các chứng cứ có sẵn, mọi thứ trở nên rõ ràng rằng ý định chính đằng sau video là gây ra sự bất ổn trong dư luận châu Âu. Video nhằm mục đích khơi gợi nghi ngờ và đặt câu hỏi về quyết định của chính phủ của họ, đặc biệt là về việc áp đặt trừng phạt lên Nga và lựa chọn không mua khí đốt của Nga.

---

## 3. Một số ví dụ khác

Phân tích hình ảnh vệ tinh đóng một vai trò quan trọng trong báo cáo kiểm chứng hiện đại [1]. Bằng cách cung cấp hình ảnh chi tiết và chính xác của bề mặt Trái Đất, hình ảnh vệ tinh có thể mang lại cái nhìn quý báu mà có lẽ sẽ không được chú ý nếu không sử dụng. Những người làm báo chí/kiểm chứng thông tin thường sử dụng hình ảnh vệ tinh để xác minh hoặc thách thức các tuyên bố của cá nhân và/hoặc chính phủ, lực lượng quân đội hoặc các nhóm khác. Ví dụ, nếu một quốc gia phủ nhận rằng họ đã triển khai lực lượng ở một khu vực cụ thể, hình ảnh vệ tinh có thể được sử dụng để xác minh những tuyên bố đó, tức là có hay không có binh sĩ hoặc trang thiết bị tại một vị trí cụ thể. Tương tự, phân tích hình ảnh vệ tinh có thể được sử dụng để theo dõi di chuyển của nhân sự/trang thiết bị quân sự và xác định các khu vực tiềm ẩn xung đột. Phân tích hình ảnh vệ tinh cũng có thể được sử dụng để xem xét các vấn đề môi trường như phá rừng, khai thác mỏ bất hợp pháp và rò rỉ dầu. Nó cũng có thể được sử dụng để theo dõi sự lan truyền của các đợt lây nhiễm và thảm họa tự nhiên, hoặc để giám sát thay đổi trong mô hình thời tiết.

Trong quá trình đưa tin về xung đột giữa Nga và Ukraine, Faktisk Verifiserbar cố gắng có quyền truy cập vào hình ảnh vệ tinh được cập nhật đều đặn ở khu vực xung đột và các địa điểm chính trong Nga, Ukraine và Belarus có vai trò quan trọng trong xung đột. Bên cạnh các dịch vụ miễn phí, họ cũng tận dụng Maxar ([maxar.com](https://www.maxar.com)) và Planet Labs ([planet.com](https://www.planet.com)), hai nhà cung cấp nổi tiếng về hình ảnh vệ tinh độ phân giải cao, cung cấp cập nhật đều đặn. Trong phần này chúng tôi sẽ tóm tắt các trường hợp đáng chú ý mà Faktisk Verifiserbar đã tận dụng đối tác với Planet Labs để phân tích và xem xét hình ảnh vệ tinh độ phân giải cao, làm sáng tỏ các diễn biến quan trọng.

### 3.1. Máy bay ném bom chiến lược

Việc triển khai các máy bay ném bom Nga tại bán đảo Kola phía Tây Bắc của Nga đã thu hút sự chú ý quốc tế vào ngày 30 tháng 9 năm 2022, theo một báo cáo từ *The Jerusalem Post*. Hình ảnh vệ tinh của tờ báo Israel từ tháng 8 và tháng 9 đã tiết lộ sự hiện diện của bốn chiếc máy bay Tu-160 và ba chiếc Tu-95. Thực hiện một phân tích toàn diện về sân bay không quân Olen'ya nằm ở khu vực Tây Bắc của bán đảo Kola của Nga bằng cách sử dụng hình ảnh vệ tinh từ Planet Labs, Faktisk Verifiserbar đã mang lại cái nhìn chi tiết về sự hiện diện của các máy bay ném bom chiến lược tại khu vực này. Đáng chú ý, những chiếc máy bay này thường đậu tại căn cứ không quân Engels, nằm cách Moskva khoảng 720 kilômét về phía đông nam *(Hình 9 trong bản in cho thấy 7 chiếc Tu-160 và 4 chiếc Tu-95 tại sân bay Olen'ya vào ngày 7 tháng 10; Hình 10 minh họa một chiếc Tu-160 Blackjack được máy bay F-16 Na Uy xác nhận trong tình trạng báo động QRA vào tháng 10/2021)*.

Ngày 07 tháng 10 năm 2022, Faktisk Verifiserbar sử dụng hình ảnh vệ tinh từ Planet Labs để ghi lại một diễn biến quan trọng tại một sân bay cách khoảng 200 kilômét từ biên giới Na Uy. Hình ảnh chi tiết của vệ tinh rõ ràng cho thấy sự hiện diện của trang thiết bị không lực Nga tại đây. Cụ thể, hình ảnh đã tiết lộ sự hiện diện của bảy máy bay Tu-160 Blackjack và bốn chiếc máy bay Tu-95 Bear-H đậu trên sân bay. Những hình ảnh chụp sau đó hai ngày đã thể hiện một trong những máy bay Tu-160 chuẩn bị cất cánh trên đường băng. Hình ảnh vệ tinh đã tiết lộ một cuộc tập trung các máy bay ném bom chiến lược có phạm vi xa tại một căn cứ không quân Nga nằm gần biên giới Na Uy. Những chiếc máy bay này có khả năng phóng các tên lửa hạt nhân đến mục tiêu ở cả Hoa Kỳ và châu Âu.

Sau khi tiến hành thêm kiểm tra với hình ảnh vệ tinh từ Planet Labs, Faktisk Verifiserbar đã khám phá ra những phát hiện đáng kể. Đặc biệt rằng nhóm ban đầu bốn chiếc máy bay Tu-160 đã được triển khai tại đây từ ngày 21 tháng 8 năm 2022. Sau đó, vào ngày 25 tháng 9 năm 2022, ba chiếc máy bay Tu-95 cũng được quan sát ở cùng một địa điểm. Nhiều hình ảnh vệ tinh chụp trong giai đoạn này miêu tả những chiếc máy bay đậu trên đường băng, cho thấy sự chuẩn bị cho việc cất cánh.

Theo tình báo quân sự Ukraine, đã có báo cáo cho biết nhiều máy bay ném bom chiến lược triển khai tại bán đảo Kola được sử dụng để tấn công các địa điểm ở Ukraine. Ngày 8 tháng 10, quan sát được rằng bảy máy bay Tu-160 tại sân bay Olen'ya đã được trang bị tên lửa hành trình Kh-101, như đã nêu trên trang web chính thức ([tinyurl.com/mrup5mhc](https://tinyurl.com/mrup5mhc)).

Ngày 12 tháng 10 năm 2022, Faktisk Verifiserbar đã công bố câu chuyện này, nhanh chóng thu hút sự chú ý rộng rãi và trở thành tin đầu trang trên các báo trực tuyến hàng đầu ở các quốc gia Bắc Âu. Nó cũng thu hút sự chú ý của các phương tiện truyền thông quốc tế, bao gồm các tờ báo Anh và đã được đưa ra làm sự kiện kiểm chứng trong *Newsweek*. Câu chuyện này thậm chí còn lan ra Ukraine, nơi nó nhận được sự chú ý lớn.

### 3.2. Máy bay quân sự Nga triển khai ở Belarus

Ngày 01 tháng 11 năm 2022, Bộ Quốc phòng Anh thông báo rằng Nga đã triển khai quân sự tại Sân bay Machulishchi ở Belarus, gần thành phố Minsk, bao gồm máy bay chiến đấu MiG-31K FOXHOUND của Nga và tên lửa siêu âm tiên tiến Kinzhal, còn được biết đến với tên gọi AS-24 KILLJOY ([tinyurl.com/3fz92c8n](https://tinyurl.com/3fz92c8n)). Những tên lửa này có khả năng di chuyển với tốc độ gấp 10 lần tốc độ âm thanh và có phạm vi 2000 kilômét.

Để tiếp tục điều tra, Faktisk Verifiserbar đã có được hình ảnh vệ tinh mới nhất từ Planet Labs *(Hình 11 trong bản in)*. Những hình ảnh này cho thấy sự xuất hiện của ba máy bay MiG-31K FOXHOUND Nga đậu trên mặt đất tại Sân bay Machulishchi, nằm phía nam của Minsk, vào thứ Hai, ngày 31 tháng 10 năm 2022, lúc 09:41 sáng. Hình ảnh vệ tinh được chụp bởi các vệ tinh của Planet Labs vào sáng Chủ Nhật trước đó, một ngày trước khi Faktisk Verifiserbar bắt đầu cuộc điều tra của mình. Đáng chú ý, một trong những chiếc máy bay trên hình hiển thị một tên lửa Kinzhal rõ ràng đặt bên cạnh nó *(Hình 12 trong bản in minh họa máy bay MiG-31K với tên lửa AS-24 KILLJOY gắn dưới bụng)*.

Để tiếp tục theo dõi sự xuất hiện của máy bay Nga tại Belarus, Faktisk Verifiserbar đã truy xuất lịch sử hình ảnh vệ tinh của Sân bay Machulishchi từ Planet Labs. Phân tích hình ảnh đã xác nhận rằng các máy bay đã có mặt tại sân bay ít nhất từ ngày 18 tháng 10 năm 2022.

Để kết thúc bài này, chúng tôi giới thiệu với độc giả các công cụ mà Faktisk Verifiserbar đã sử dụng để kiểm chứng thông tin, tóm tắt ở bảng sau:

| Ứng dụng | Công cụ |
| :--- | :--- |
| Tìm kiếm ảnh ngược | Google Images, Google Lens, Yandex Images, Bing Images, TinEye |
| Nhận diện khuôn mặt | PimEyes (Dịch vụ trả phí), Search4faces.com |
| Xác minh hình ảnh | ImgOps, InVid-WeVerify, FotoForensics |
| Mạng xã hội | Facebook, Twitter, Telegram, TikTok, VKontakte |
| Giám sát mạng xã hội | Dataminr, Tweetdeck |
| Định vị địa lý | Google Maps/Streetview, Yandex Maps/Streetview, Bing Maps, Apple Maps |
| Thời gian địa lý | NASA FIRMS, SunCalc, Yr.no, Weather.com |
| Hình ảnh vệ tinh | NASA FIRMS, Google Earth Pro, Sentinel Hub Playground, Planet.com |
| Quy trình làm việc | Slack và Google Sheets, Docs, Drive, và Gmail |
| Nền tảng xuất bản | NTB Mediebank |

---

## Tài liệu

1. Corcoran, M., 2018. *Satellite Journalism – The Big Picture*. [https://tinyurl.com/5n7ucchf](https://tinyurl.com/5n7ucchf).
2. Khan, S.A., Sheikhi, G., Opdahl, A., Rabbi, F., Stoppel, S., Trattner, C., Dang-Nguyen, D.T., 2023. Visual User-Generated Content Verification in Journalism: An Overview. *IEEE Access* 11, 6748–6769.
3. Pasquini, C., Amerini, I., Boato, G., 2021. Media Forensics on Social Media Platforms: A Survey. *EURASIP Journal on Information Security* 2021, 1–19.
4. Silverman, C.L., 2013. *Verification Handbook: An Ultimate Guideline on Digital Age Sourcing for Emergency Coverage*.
5. Teyssou, D., Leung, J.M., Apostolidis, E., Apostolidis, K., Papadopoulos, S., Zampoglou, M., Papadopoulou, O., Mezaris, V., 2017. The InVID Plug-in: Web Video Verification on the Browser. *Proceedings of the First International Workshop on Multimedia Verification*.
6. Tran, C.H., Tran, Q.T., Long-Vu, Q.C., Nguyen, H.S., Tran, A.D., Dang-Nguyen, D.T., 2022. Dedigi: a privacy-by-design platform for image forensics, in: *Proceedings of the 3rd ACM Workshop on Intelligent Cross-Data Analysis and Retrieval*, pp. 58–62.
