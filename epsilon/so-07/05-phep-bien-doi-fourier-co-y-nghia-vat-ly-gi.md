---
layout: epsilon_article
issue_slug: "so-07"
slug: "05-phep-bien-doi-fourier-co-y-nghia-vat-ly-gi"
section: "Toán học ứng dụng"
title: "Phép biến đổi Fourier có ý nghĩa vật lý gì?"
author: "Job Bouwman"
pages: "41–50"
year: 2016
lang: vi
permalink: /epsilon/so-07/phep-bien-doi-fourier-co-y-nghia-vat-ly-gi/
---

*Job Bouwman (Trần Nam Dũng dịch, Đặng Nguyễn Đức Tiến hiệu đính)*

> Ứng dụng của biến đổi Fourier xuất hiện rất nhiều trong đời sống hằng ngày của chúng ta. Bạn lắng nghe một bản nhạc qua iTunes, xem một đoạn video trên YouTube, hay chính việc đang đọc tạp chí Epsilon đều ít nhiều có liên quan đến biến đổi Fourier!
>
> Vậy biến đổi Fourier là gì? Trong bài viết này, Epsilon giới thiệu với độc giả một tiếp cận mới lạ thông qua bài viết đăng trên quora.com của tác giả Job Bouwman: *Phép biến đổi Fourier có ý nghĩa vật lý gì?*

Khi Joseph Fourier tiết lộ làm thế nào các hàm số có thể được phân tích ra thành chuỗi vô hạn các hàm sin (*sinusoid function*)[^1], ông không hề biết rằng ông đã phát minh lại chiếc bánh xe.

Hơn một ngàn năm trước đó, vua Arthur và 12 hiệp sĩ của ông ta đã phát triển phép biến đổi Fourier cơ học.

Bằng cách kết hợp một kết cấu tài tình với một phương pháp xuất chúng, họ đã có thể làm toán mà không cần dùng đến toán. Câu chuyện này như sau.

## Hệ thống thuế Hoàng gia

Ngày xửa ngày xưa, vương quốc Anh được cai trị bởi đức vua huyền thoại Arthur, người đã đi trước thời đại cả về tư duy phân tích lẫn phương thức quản lý tổ chức. Với mong muốn ngăn chặn tham nhũng trong hệ thống thuế Hoàng gia của mình, Arthur đã phân mười hai tháng trong năm cho mười hai hiệp sĩ, mỗi người đảm nhận việc thu thuế trong tháng mà họ được phân công. Ông cũng quyết định sẽ thưởng cho hiệp sĩ nào đảm bảo được khoản đóng góp lớn nhất cho ngân khố của Hoàng gia. Tuy nhiên, trong năm đầu tiên, điều này đã châm ngòi một cuộc tranh cãi nảy lửa.

![Hình 5.1: Hệ thống thuế hoàng gia. Mười hai hiệp sĩ được phân đều theo 12 tháng trên một chiếc bàn hình vuông.](/public/epsilon/so-07/figures/fig05-1.svg)

Mặc dù rõ ràng là Lancelot (tháng Sáu) đã thu thập nhiều vàng nhất trong tháng của mình nhưng Parseval (tháng Giêng) tranh cãi rằng Lancelot đã được như vậy vì có nhiều thuận lợi hơn do vào mùa hè thì ngày dài và thời tiết dễ chịu (xem Hình 5.1). Hầu hết các hiệp sĩ đều đồng ý hiệu ứng này cần phải được tính đến để có sự so sánh công bằng, nên Arthur đã phải đau đầu để tìm ra một kết cấu tài tình[^2] cho phép họ đo được mức độ ảnh hưởng của ‘hiệu ứng mùa hè’.

## Kết cấu tài tình

Không chậm trễ, Arthur triệu tập các thợ mộc của hoàng gia và ra lệnh cho họ gọt bớt các góc của chiếc bàn vuông nổi tiếng của mình. Tiếp theo đó, các thợ rèn được ra lệnh treo chiếc bàn tròn lên trần của cung điện bằng một sợi xích dài. Cuối cùng, ông ra lệnh cho đầu bếp hoàng gia mang chiếc cân lớn nhất từ trù phòng của hoàng gia.

## Đo tổng trọng lượng: dùng để đối chiếu

Trước khi có thể xác định mức độ ảnh hưởng của hiệu ứng mùa hè, đầu tiên ông đã cân tổng lượng vàng để có được thông tin tham khảo. Để thực hiện điều này, tất cả các túi vàng được gom về vị trí của Lancelot, trong khi chiếc cân lớn dùng để giữ cho chiếc bàn cân bằng. Con số ghi trên cân sẽ cho ta biết tổng doanh thu của năm đó.

## Đo hiệu ứng mùa hè (biến động chính / tần số)

Sau khi lấy thông tin này [tổng trọng lượng][^3], ông đã có thể xác định hiệu ứng mùa hè như sau. Ông ra lệnh cho các hiệp sĩ đặt túi của mình theo mùa xung quanh bàn. Ông yêu cầu họ để thật chính xác ở các vị trí đều nhau xung quanh bàn, khoảng cách giữa các túi bằng nhau, giống như những con số trên đồng hồ.

Như vậy, tháng Năm sẽ đặt túi của mình ở phía bên phải của túi Lancelot [tháng Sáu], trong khi tháng Bảy sẽ đặt túi vào bên trái túi của Lancelot và tất cả các hiệp sĩ khác tiếp tục quy tắc này. Như dự đoán, điều này làm cho bàn nghiêng về phía các túi mùa hè. Bằng cách thử nghiệm cẩn thận, Arthur sau đó tìm ra chính xác điểm trên chu vi của bàn mà ông phải giữ bằng chiếc cân để bàn vẫn thăng bằng.

Để có được sự cân bằng hoàn hảo này, ông đã phải đặt cái móc cân bên phải túi của Lancelot một chút. Từ đó ông có thể xác định được rằng thời gian tốt nhất trong năm để thu thuế là trong nửa đầu tiên của tháng Sáu. Quan trọng hơn, kết quả ông thu được không phải là do doanh thu thuận lợi từ riêng tháng này: tất cả các túi đã góp phần vào vị trí và sức mạnh của hiệu ứng này.

Arthur lưu ý rằng chiếc cân lúc này chỉ một con số có giá trị bằng khoảng hai phần năm giá trị mà nó đã thể hiện khi cân doanh thu cả năm. Tuy nhiên, với thông tin này, không ai biết làm thế nào có thể sử dụng giá trị này để bù đắp cho hiệu ứng mùa hè.

## Kết nối

Từ quan điểm của ngày hôm nay chúng ta có thể thấy rằng Arthur chỉ lượng hóa các hàm sin với tần số cơ bản của một năm. Với công cụ toán học hiện đại, chẳng hạn như lượng giác và giải tích, chúng ta có thể tư vấn cho ông cách tính các giá trị của hàm sin này cho mỗi tháng, và sau đó trừ đi các giá trị từ các khối lượng của mỗi túi để bù đắp cho hiệu ứng mùa hè.

Thật không may cho Arthur, tại thời điểm đó lượng giác mới chỉ có ở Ấn Độ, nơi mà nó đã được phát triển để dự đoán quỹ đạo của các hiện tượng thiên văn.

Còn ở châu Âu lúc đó? Vâng, lúc đó thì cũng đã có giải tích rồi, hừm, nhưng mà không phải là giải tích của Newton mà không có gì khác hơn là một từ đồng nghĩa với ‘đếm đá’[^4]!

## Kết hợp với người đối diện: Một hiệp ước bí mật

Mặc dù không quá thông minh nhưng Galahad (tháng Chín) cũng không cần phải là tiến sĩ về Topo đại số để biết rằng ông đã thực hiện khá tốt công việc [thu thuế] trong thời gian của mình. Vì thế ông có động lực lớn để tìm một cơ chế bù đắp để làm cho ông trội lên. Vì người bạn thân Gareth (tháng Ba) ở phía đối diện của bàn có phần thông minh hơn, ông đã ra hiệu cho Gareth giúp đỡ.

Tất nhiên là Gareth biết Galahad muốn gì, nhưng, ông cứ giả vờ như không biết và hành động cứ như là Galahad muốn vào một nhóm với ông. Gareth biết rằng họ sẽ là một cặp chiến thắng, miễn là bằng cách nào đó ông có thể buộc Lancelot vào cặp với tháng Mười Hai.

Và điều này có thể đạt được bởi một phương pháp đơn giản, nhưng xuất chúng...

## Phương pháp xuất chúng

### Hủy bỏ hiệu ứng mùa hè: hướng tới điều hòa bậc hai

Sự xuất chúng trong đề xuất của Gareth là nó hủy bỏ được hiệu ứng mùa hè một cách rất đơn giản mà không có hiệp sĩ nào có thể phản đối. Ông đề nghị tạo ra hai chu kỳ, thay vì một: nếu tất cả các hiệp sĩ tăng gấp đôi khoảng cách lẫn nhau của họ, sáu tháng đầu năm đã tạo thành một vòng tròn hoàn chỉnh xung quanh bàn. Doanh thu của tháng Bảy sau đó sẽ được đặt vào vị trí của tháng Giêng, tháng Tám thêm vào tháng Hai. Ghép cặp các tháng đối diện với nhau sẽ bù đắp đầy đủ cho thời gian ban ngày trong khi thứ tự thời gian vẫn được bảo đảm, vì thế sẽ không tạo ra thêm sự thiên vị nào.

Arthur, ấn tượng bởi sự tao nhã trong kế hoạch của Gareth, đã đồng ý và ra lệnh cho các hiệp sĩ của mình đặt túi của họ vào các vị trí mới. Chỉ một mình Lancelot đã không hứng thú lắm trong việc mang túi của mình đi, vì biết điều này sẽ chấm dứt tham vọng giành được phần thưởng của ông, và vẫn ngồi ở chỗ cũ của mình. Vì vậy tháng Năm chuyển một ghế sang bên phải, tháng Bảy chuyển một ghế sang bên trái, và tất cả các hiệp sĩ khác tiếp tục quy luật này.

Cách xoay đúp này đã thực sự hủy bỏ được hiệu ứng mùa hè và, trước sự ngạc nhiên của hầu hết các hiệp sĩ, làm cho chiếc bàn nghiêng về phía Gareth và Galahad. Nhưng vào đúng lúc họ chờ để tuyên bố chiến thắng...

Parseval lại phản đối nữa: “Đợi một chút! Khoan vội kết luận ở đây. Sau khi đo được ảnh hưởng tích cực rõ ràng của ánh nắng mặt trời, chúng ta đã không trao giải cho Lancelot, đúng không? Thay vào đó ta chọn cách bù đắp cho nó. Vì vậy bây giờ chiếc bàn này đã cho thấy một quy luật thứ hai vốn bị che khuất bởi vấn đề mùa hè – chúng ta phải tìm ra một lời giải thích trong các mùa, không phải là đóng góp cá nhân. Tất cả chúng ta đều phát hiện ra rằng các khoản thu của mùa xuân và mùa thu không thể được dự đoán bằng cách đơn giản là lấy trung bình của mùa hè và mùa đông. Thay vào đó, bàn tròn ma thuật này nhắc nhở chúng ta một lần nữa là điều kiện của mùa đông là cực kỳ khắc nghiệt.”

Và Gareth [tháng Ba] trả lời: “Vâng, nếu anh nhấn mạnh vào việc tìm khuyết điểm trong mô hình thời gian này, thì có phải là nó đã được tính khi tôi và hai hiệp sĩ khác đã được lợi với các khoản thuế thành phố thu vào tháng Ba, tháng Bảy và tháng Mười Một?”

Arthur cũng háo hức điều tra sự ảnh hưởng này. Một lần nữa ông lại phải ôm vương miện để suy nghĩ và đề xuất cấu hình sau:

### Mối liên hệ giữa thuế thu ba lần một năm, sự hài hòa bậc ba

Để nghiên cứu ảnh hưởng của các loại thuế thành phố, thu thập ba lần một năm [vào tháng Ba, tháng Bảy và tháng Mười Một], Arthur nhập doanh thu của năm trong ba chu kỳ xung quanh bàn, vì vậy mà tháng Ba, tháng Bảy và tháng Mười Một đã được nhóm lại với nhau. Vì thế, một lần nữa, tháng Năm chuyển một chỗ ngồi sang bên phải, tháng Bảy chuyển một chỗ ngồi sang bên trái, và tất cả các hiệp sĩ khác tiếp tục theo quy tắc.

Và, đúng như Gareth đã dự đoán, bàn nghiêng về phía ba tháng có thu thuế thành phố, cho thấy rằng thực sự có một sự liên hệ giữa hai hệ thống thuế.

Và rồi đột nhiên, tất cả các Hiệp sĩ nhảy tưng tưng lên và bắt đầu la hét về tất cả các loại hiện tượng thời tiết có ảnh hưởng đến khả năng thu thuế của họ. Thôi thì mọi duyên cớ. Từ chu kỳ của mặt trăng đến thay đổi nhân sự tại Ngự lâm quân thường đi kèm với các đoàn thuế. Đề nghị kỳ quặc nhất đến từ hiệp sỹ Hairy Quist, khi ông tin rằng sự may mắn nằm trong các số lẻ, do đó đã gợi ý rằng phải có một mô hình với chu kỳ theo mỗi hai tháng.

## Phổ đầy đủ: tránh sự thiên vị

Để kết thúc cuộc náo loạn, và để giải quyết các cuộc tranh luận mà không có thiên vị cho bất kỳ hiệp sĩ nào, Arthur cuối cùng đã ra lệnh rằng tất cả các mô hình thời gian có thể đều sẽ được đo. Vì vậy, ông nhập doanh thu của năm trong bốn, năm, sáu, ... lên đến mười một chu kỳ xung quanh bàn, và mỗi lần như vậy ghi nhận một cách cẩn thận cần đặt móc cân ở đâu. Biên độ và pha được ghi nhận trong sơ đồ sau:

![Hình 5.7: Sơ đồ của Arthur về các phép đo tại mỗi tần số n = 0 đến 11.](/public/epsilon/so-07/figures/fig05-2.svg)

Bị tràn ngập bởi dữ liệu, một cách trực giác Arthur hiểu rằng không thể phân biệt được hiệu suất cá nhân từ các mô hình thời gian. Cảm thấy nhẹ nhõm hơn, sau đó ông yêu cầu Parseval giúp ông phân tích cơ chế của bàn tròn ma thuật này cùng với phương pháp sau đây, mà họ đặt tên là *phép biến đổi Arthur rời rạc*.

## Các tính chất tuyệt vời

**Ẩn danh.** Khi lần đầu tiên nhìn thấy biên độ với $$n = 9$$, Arthur nghi ngờ vợ mình, nữ hoàng Ayliacyn, người đã đi Paris chín lần một năm cho việc mua sắm. Có thể cô ấy đã xin vàng của các hiệp sĩ của mình cho mỗi chuyến đi?

Parseval, tuy nhiên, đã nhắc nhà vua rằng ba trong các chuyến đi của nữ hoàng đã rơi vào các tháng thu thuế thành phố [tháng Ba, tháng Bảy và tháng Mười Một]. Và sau khi kiểm tra cẩn thận các sơ đồ, ông phát hiện ra rằng các phép đo thu giống nhau hoàn toàn với $$n = 9$$ và $$n = 3$$. Chỉ có pha là ngược lại. Rõ ràng, chỉ với 12 túi, họ đã không thể để gỡ rối (*disentangle*) các tần số này. Vì vậy, ông không có lựa chọn nào khác hơn là coi nó như là một ảnh hưởng của thuế thành phố. Đúng không?

**Tần số Nyquist.** Thực sự thì hiệu ứng của ‘tháng lẻ’ mà hiệp sĩ Hairy Quist đã bình luận ($$n = 6$$) là tần số cao nhất mà họ có thể phục hồi được từ dữ liệu (mặc dù nó hầu như không đáng kể).

**Đối xứng liên hợp.** Họ đã kết luận rằng các tần số cao hơn, $$n = 7, 8, 9, 10, 11$$, đều là ẩn danh đối xứng gương (‘Aliacyns’) với các tần số thấp hơn, $$n = 5, 4, 3, 2, 1$$, có biên độ giống và pha đối nghịch. Thực sự thì Parseval nhớ rằng trong khi đo tần số thứ 11, các Hiệp sĩ ngồi trong cấu hình tương tự như khi đo hiệu ứng mùa hè, chỉ xoay vòng theo hướng ngược lại. Phép đo thứ mười một là liên hợp đối xứng với phép đo đầu tiên.

**Chỉ có một nửa của các phép đo Arthur là cần thiết!** Arthur đã kết luận rằng bảy phép đo ($$n = 0, 1, \dots, 6$$) đã đủ để đo lường tất cả mọi thứ mà họ cần. Vì mỗi phép đo mang lại ‘hai mẩu thông tin’ (biên độ và pha) điều này đã cho họ tổng cộng 14 thông tin. Điều này lúc đầu làm họ ngạc nhiên, khi chỉ có 12 túi, tuy nhiên, bằng cách nhìn vào sơ đồ họ hiểu rằng trong dữ liệu $$n = 0\text{–}6$$ thực tế họ chỉ có 12 thông tin. Tại sao? Bởi vì tổng khối lượng thực sự không chứa thông tin pha, tương tự với tần số Nyquist.

**Tái lập khối lượng của Lancelot.** Vào lúc đó, Arthur phát hiện ra một sợi dây dưới ghế của Lancelot. “Khốn nạn! Ra vậy, đây là lý do tại sao hắn vẫn ngồi tại chỗ. Hắn giấu cái này trong túi của mình để khuếch đại ảnh hưởng của hắn trong các phép đo!”

“Vâng, đó sẽ là điều khá ngu ngốc ...”, Parseval cho biết: “Trong tất cả hiệp sĩ, khối lượng của Lancelot sẽ dễ dàng phục dựng lại nhất từ các phép đo.”

“Ta không hiểu, làm thế nào khanh có thể phục hồi lại khối lượng của một túi duy nhất, trong khi tất cả các phép đo bị ảnh hưởng bởi tất cả các túi?”

“Điều này khá dễ dàng, thưa bệ hạ. Giả sử tất cả hiệp sĩ sẽ có mười một túi ảo bổ sung, có trọng lượng tương tự như túi ban đầu của họ. Và giả sử rằng chúng ta đã thực hiện tất cả các phép đo cùng một lúc.”

“Ta không nghĩ, kể cả sử dụng chiếc cân Hoàng gia, là đủ tốt để đo được!” Arthur cười.

“Bệ hạ sẽ ngạc nhiên! Ví dụ, bàn sẽ nghiêng về bên nào nếu nó có luôn tất cả túi ảo của thần?”

“À, cũng giống như phần còn lại thôi, khanh sẽ bắt đầu ở vị trí của Lancelot [vì bây giờ phần của Parseval sẽ nặng nhất], nhưng trong đề xuất của Nyquist [$$n = 6$$] khanh sẽ ngồi ở phía đối diện, nên nó đã loại bỏ ... Nhưng sau đó khanh cũng sẽ ngồi ở chiếc ghế thứ năm, và thứ mười ... ha, nghĩa là khanh đã được ngồi ở tất cả các ghế!” Arthur nói.

“Vâng, tâu bệ hạ, vì vậy ảnh hưởng ròng của thần theo thời gian là gì?”

“Đúng thế, tất cả bị triệt tiêu!” Arthur nói.

“Thật vậy,” Parseval cho biết, “và điều này cũng đúng cho tất cả hiệp sĩ khác ... ngoại trừ Lancelot. Khối lượng của ông ta đã được đo một lần nữa và một lần nữa vào các vị trí tương tự. Vì vậy, trung bình tất cả các mũi tên sẽ cho chúng ta khối lượng túi của Lancelot!”

**Phép biến đổi Arthur ngược.** Cuối cùng họ đã có thể phục hồi lại tất cả các khối lượng khác. Ví dụ, để tái tạo lại doanh thu của tháng Ba, họ chỉ cần phải sửa đổi các giá trị pha của các phép đo trước khi thêm các mũi tên. Bí quyết là cứ vờ như thực sự Gareth là hiệp sĩ đã được ngồi vào chiếc ghế này, thay vì Lancelot. Ví dụ, trong phép đo đầu tiên, Gareth đã ngồi 90 độ ở bên phải của Lancelot. Bằng cách quay mũi tên mà Lancelot nhìn thấy với góc quay trừ 90 độ, pha sẽ được thay đổi như là Gareth có một vị trí cố định. Đối với các phép đo thứ hai thì thông số này là 180 độ, và cứ như vậy. Vì vậy, tất cả các mũi tên đã được quay theo hướng ngược lại vị trí của Gareth đối với Lancelot. Vì vậy, thay vì đặt các túi thành vòng xung quanh bàn (như họ đã làm trong phép biến đổi Arthur thuận), các mũi tên đã được đặt quanh bàn theo thứ tự ngược lại. Hóa ra với “phép biến đổi Arthur ngược” này họ có thể phục hồi một cách chính xác khối lượng của túi của mỗi cá nhân, và Arthur đã vui mừng rút lại cáo buộc chống lại Lancelot.

**Định lý Parseval.** Mặc dù không trực tiếp hữu ích vào thời điểm đó, Parseval quan sát thấy rằng trung bình của bình phương các biên độ bằng tổng các bình phương khối lượng các túi (chứng minh của định lý này nằm trong phần bình luận).

## Lời kết

Để lập lại hòa đồng giữa các Hiệp sĩ, Arthur quyết định sử dụng số tiền để dành làm phần thưởng để chiêu đãi một bữa tiệc hoành tráng. Tại buổi tiệc, các Hiệp sĩ – những người đã phục vụ nhà vua với danh dự và trách nhiệm – đã thề rằng sẽ không khiến ông phải sử dụng lại hệ thống khen thưởng này một lần nữa. Và vì vậy toàn bộ câu chuyện nói trên đã nhắc chúng ta về phát hiện huyền thoại bị lãng quên này, với tên gọi chiếc bàn nổi tiếng của Arthur:

*Chúng ta là những hiệp sĩ bàn tròn.*

Ok, bạn có thể nghi ngờ tính chính xác lịch sử, nhưng những vấn đề toán học là hoàn toàn nghiêm túc. Làm thế nào để phép biến đổi Arthur có thể xử lý được các dữ liệu âm và phức, hãy xem trong phần bình luận.

*(Phần ý kiến bình luận sẽ được đăng trong số tạp chí Epsilon số 8)*

---

[^1]: Đăng ở *Théorie analytique de la chaleur*, 1822.
[^2]: Chúng tôi dịch từ *Ingenious construction*. Do bài viết đang đề cập đến một hệ thống vật lý, và hệ thống này bao gồm nhiều thành phần nên chúng tôi chọn dịch *construction* là kết cấu như kiểu kết cấu trong xây dựng.
[^3]: Tất cả các phần trong ngoặc vuông là giải thích của người dịch.
[^4]: Từ nguyên của “giải tích” (“calculus”) có nghĩa là hòn sỏi hay hòn đá nhỏ dùng để đếm. Tương truyền, kỹ sư kiêm kiến trúc sư người La Mã Vitruvius vào khoảng năm 15 trước công nguyên đã chế ra các xe đẩy mà cứ mỗi vòng quay của bánh xe thì sẽ rơi ra một hòn sỏi (*calculus*). Khi đó để tính công thồ hàng, người đánh xe chỉ cần đếm số hòn sỏi rơi ra trong suốt chuyến đi.
