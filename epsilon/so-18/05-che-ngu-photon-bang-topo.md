---
layout: epsilon_article
issue_slug: "so-18"
slug: "05-che-ngu-photon-bang-topo"
section: "Toán học ứng dụng"
title: "Chế ngự Photon bằng Topo"
author: "Olivier Bleu, Dmitry Solnyshkov, Guillaume Malpuech"
pages: "35–41"
year: 2020
lang: vi
permalink: /epsilon/so-18/che-ngu-photon-bang-topo/
---

*Olivier Bleu, Dmitry Solnyshkov, Guillaume Malpuech*  
*Người dịch: Cao Chi, Hà Nội*

Một laser sẽ tạo nên một chùm ánh sáng mang thông tin trong các sợi quang trên quãng đường nhiều ngàn km. Như vậy nếu người ta thay các electron trong các bán dẫn bằng những photon thì thiết bị photonic sẽ làm việc nhanh gấp bội.

Để thực hiện một siêu máy tính photonique tích hợp (photonique intégré) người ta phải vượt qua nhiều trở ngại. Trở ngại quan trọng là khả năng chạy được hai chiều trong cáp quang (reciproque) của ánh sáng khi gặp vật cản. Song nhờ topo toán học người ta có thể vượt qua trở ngại đó [1].

Khi một hạt lan truyền trong không gian thì mọi hướng đều tương đương. Nếu một photon lan truyền trong một sợi quang (fibre optique) theo một chiều, nếu gặp phải một vật thể nào đó ánh sáng có thể truyền ngược lại. Điều này xảy ra vì sự vắng mặt của chiều ưu tiên của lan truyền. Một vật thể như thế có thể là sự thay đổi chiết suất quang học làm cho ánh sáng bị phản chiếu và đi ngược lại, làm nhiễu loạn vận hành.

Muốn có một sự lan truyền không đảo ngược cần phải có một lực nào đó áp đặt chiều chuyển động. Đối với electron chỉ cần áp đặt một điện trường là đủ điều hành chiều chuyển động. Song đối với photon thì không được vì photon là hạt không mang điện tích.

Thách thức đối với các nhà vật lý là tìm một chuyển động không có chiều ngược lại của photon. Piotr Kapitsa (năm 1937) đã tìm ra siêu chảy (mất độ nhớt ở nhiệt độ thấp): Năng lượng tương tác các hạt lớn hơn động năng của chất lỏng. Chất lỏng nghiêm cấm các quá trình phân tán do sự mất trật tự trong môi trường.

Trong một chất lỏng cổ điển nếu có những vật thể gây nên mất trật tự (désordre) thì những vật thể đó làm phát tán năng lượng chuyển động các hạt và đó là nguyên nhân của độ nhớt. Những nhiễu loạn đó vắng mặt trong siêu chảy và độ nhớt bằng không, các phân tử chất siêu chảy sẽ chuyển động theo một chiều. Đây là một ý tưởng quan trọng cho các nhà vật lý.

## 1. Thách thức của vận chuyển không đảo ngược

Về nguyên tắc có thể tạo nên một siêu chảy ánh sáng vô cảm với hiện tượng mất trật tự.

## 2. Lý thuyết các giải (bande) năng lượng và topo

![Các giải năng lượng, khe, mức Fermi - dẫn điện, cách điện và bán dẫn](/public/epsilon/so-18/figures/fig05-1.svg)

*Hình 1: Các giải năng lượng, khe, mức Fermi — dẫn điện, cách điện và bán dẫn.*

![Cách điện topo và cách điện topo photonique](/public/epsilon/so-18/figures/fig05-2.svg)

*Hình 2: Cách điện topo và cách điện topo photonique.*

Trong một mạng tinh thể thì năng lượng trải rộng trên những giải liên tục đến các giải (bande), các giải cách nhau bởi những khoảng trống gọi là khe (gap), tức là những giải cấm.

Ta lại có mức Fermi bằng mức năng lượng cao nhất chiếm bởi một electron ở không tuyệt đối ($$-273^\circ\text{C}$$ hay $$0\text{ Kelvin}$$). Nếu mức Fermi thuộc về một giải cho phép (Hình 1) thì ta có vật liệu là một vật liệu dẫn điện và không có chiều chuyển động ưu tiên: Các electron sẽ chuyển động khi bị áp đặt bởi một điện trường.

Khi mức Fermi thuộc về một giải cấm rộng thì vật liệu là một cách điện, nếu giải cấm rất nhỏ thì chỉ cần cung cấp một năng lượng nhỏ để electron vượt qua khe để lọt vào giải cho phép phía trên, trong trường hợp này ta có vật liệu bán dẫn (Hình 1).

Trong những năm 1980 các nhà vật lý thấy rằng lý thuyết các giải năng lượng chưa đủ mô tả các tính chất electronique của vật liệu. Họ đưa thêm một thông số là số Chern, một số bất biến topo. Nếu số đó bằng 0 ta có vật liệu thông thường theo lý thuyết các giải, nếu khác 0 (Hình 2) ta có vật liệu gọi là cách điện topo.

Như vậy nếu mức Fermi nằm trong một khe và nếu số Chern khác số 0 thì vật liệu lại là một vật liệu cách điện trong thể tích. Nhưng nếu trên biên vật liệu một trạng thái năng lượng tồn tại trong khe thì ta sẽ có một dòng điện một chiều phụ thuộc vào dấu của tổng các số Chern trong các giải nằm dưới khe đó.

Trong vật liệu photonique (vật liệu dùng photon chứ không dùng electron), vì photon là một boson nên không có mức Fermi, ta lại có trong một mạng photonique một khả năng là có cách điện trong thể tích. Và nếu các số Chern khác số 0 thì điều này dẫn đến sự tồn tại chuyển động một chiều trên biên với năng lượng khe.

## 3. Từ Topo đến số Chern

Với một chất rắn 3D bất biến topo đặc trưng bởi số lỗ trên mặt, hay đối với đường cong bởi số cuốn vòng (bao nhiêu vòng đường cong cuốn quanh một vật) chúng ta cần tính tích phân góc cực (polaire) của một điểm khi đi dọc theo đường cong (Hình 3).

![Số lỗ trên mặt và số cuốn vòng quanh một vật](/public/epsilon/so-18/figures/fig05-3.svg)

*Hình 3: Số lỗ trên mặt và số cuốn vòng quanh một vật.*

Nói chung các bất biến đó là tích phân của những đại lượng định xứ (độ cong, góc cực — angle polaire). Các tích phân này đặc trưng các tính chất toàn cục (global) của hệ.

Các tích phân Gauss-Bonnet là cơ bản trong topo vì nó nối liền các tính chất định xứ của một vật với một trong các tính chất toàn cục.

Ví dụ tích phân các độ cong định xứ trên mặt cầu $$\Sigma$$ của một vật sẽ nối liền với số lỗ $$\nu$$ của vật. Khi ta làm biến dạng bề mặt của vật số lỗ $$\nu$$ không thay đổi:

$$\frac{1}{2\pi} \int_\Sigma F\, \mathrm{d}S = 2(1 - \nu).$$

Trong vật lý môi trường đông đặc các công cụ topo không ứng dụng đối với bản thân vật mà đối với cấu trúc các giải (bandes) năng lượng của các hạt chuyển động trong vật liệu. Trước hết ta cần định nghĩa độ cong Berry. Để hiểu khái niệm này ta xét mối tương tự với phép vận chuyển song song của một vector trên một bề mặt cong. Sau khi thực hiện một vòng kín vector ban đầu và cuối có hướng không trùng nhau. Sự vận chuyển song song đã dẫn đến một góc giữa hai vector đầu và cuối.

Cũng theo cách như vậy người ta gán vector đó với hàm sóng mô tả một electron trong giải (bande). Người ta sẽ gắn liền độ cong Berry với độ biến đổi hướng của vector khi một electron chuyển động trong không gian nghịch đảo (espace réciproque) của các xung lượng. Lấy tích phân độ cong đó trên toàn một giải (bande) ta sử dụng định lý Gauss-Bonnet sẽ thu được một bất biến topo đến số Chern, số này đặc trưng cho topo của giải.

Topo xếp hạng các vật theo số lỗ hoặc theo số cuốn quanh (enroulement) — đó là những bất biến topo khi vật bị biến dạng liên tục.

## 4. Topo toán học được viện trợ cho môi trường đông đặc

Ý tưởng về siêu chảy giúp các nhà vật lý tiến đến dùng topo trong môi trường đông đặc. Trong topo độ dài và góc không còn bảo toàn, bảo toàn là số lỗ đi qua một mặt, dùng các biến đổi liên tục ta không thể xóa bỏ các lỗ được.

Độ nhớt là một đại lượng toàn cục (global) chứ không phải địa phương. Người ta có thể xác định các đại lượng bất biến trong topo và topo có thể dùng để nghiên cứu vật chất.

Các vortex (những cuộn xoáy vật chất) trong lòng siêu chảy (Onsager, Nauy 1947) là những kích thích có một momen động năng lượng tử hóa nghĩa là chỉ lấy những giá trị gián đoạn, trong topo cuộn xoáy ứng với số lần mà một đường cong chạy quanh một vật.

Nếu xét hàm sóng của một siêu chảy thì hàm sóng tiến đến 0 tại tâm vortex. Một khi vortex đã được tạo nên thì không một biến đổi liên tục có thể xóa nó được. Người ta nói đó là những khuyết tật topo. Người ta có thể sử dụng topo để mô tả hiệu quả các siêu chảy và siêu dẫn.

Trong những thập kỷ hiện nay topo đã trở thành quan trọng để nghiên cứu các "cách điện topo — isolant topologique", đó là những vật liệu cách điện trong lòng thể tích song dẫn điện ở biên. Ngoài ra trong cách điện topo thì electron chỉ chuyển động theo một chiều.

Trong các chất này ta có một vortex loại đặc biệt. Trong cách điện topo đây không còn là những cuộn xoáy gắn liền với vật chất mà gắn liền với hàm sóng của hạt trong không gian nghịch đảo (espace réciproque — từ chuyên môn chất rắn) của các xung lượng. Đây là một không gian trừu tượng để mô tả các sóng của không gian thông thường. Trong không gian nghịch đảo hàm sóng không còn là hàm của không thời gian mà là hàm của năng lượng và xung lượng với vector sóng mô tả chiều lan truyền của sóng và tỷ lệ nghịch với chiều dài sóng.

Những vortex của các cách điện topo được đặc trưng bởi số Chern — tương tự như số cuốn quanh (enroulement) các vortex trong siêu chảy.

Nhà vật lý người Đức Klaus von Klitzing đã tìm ra các cách điện topo khi nghiên cứu hiệu ứng Hall lượng tử (Nobel 1985).

Xét một vật liệu bán dẫn hai chiều có tác động của một từ trường thẳng góc gây nên những quỹ đạo vòng cho electron. Phía trong các electron có quỹ đạo vòng không đóng góp vào dòng điện vậy phía trong là cách điện. Ngược lại các electron ở biên lại cho dòng điện theo chiều phụ thuộc vào chiều từ trường, như vậy ta có dẫn điện ở biên (Hình 4).

![Cách điện topo, ở biên quỹ đạo electron có thể nối tiếp nhau làm thành dòng điện](/public/epsilon/so-18/figures/fig05-4.svg)

*Hình 4: Cách điện topo, ở biên quỹ đạo electron có thể nối tiếp nhau làm thành dòng điện.*

Độ dẫn ở biên bị lượng tử hóa và tỷ lệ với một bất biến topo. Các tính chất này là những đặc trưng toàn cục (global): Một khuyết tật không cản trở được dòng chảy.

Một vật liệu vì sao là dẫn điện, cách điện hay cách điện topo. Muốn hiểu vấn đề này chúng ta phải nói đến lý thuyết giải năng lượng (théorie des bandes) xem phần trên.

Trong một nguyên tử riêng lẻ, electron có những giá trị năng lượng gián đoạn, trong một vật liệu có mạng tinh thể sóng các hạt giao thoa với nhau làm nên các vùng năng lượng liên tục (bandes) phân cách nhau bởi những vùng trống gọi là khe (gap). Tùy theo sự phân bố các electron trong các giải mà chúng ta có dẫn điện, cách điện hay bán dẫn.

Hiện nay người ta thấy rằng lý thuyết các giải năng lượng chưa đủ để mô tả các vật liệu nhất là đối với các vật liệu cách điện topo. Người ta thấy rằng cấu trúc các hàm sóng của electron đóng vai trò quan trọng. Người ta xét đến cái gọi là độ cong Berry mô tả electron trong một giải (Michael Berry 1984) để mô tả các hiện tượng lượng tử. Khi người ta tích phân độ cong Berry theo tập thể các electron trong một giải toàn vẹn người ta thu được một đại lượng, đó là số Chern (Mỹ gốc Trung Quốc 1950). Đây là một số bất biến topo có những giá trị nguyên. Số này sẽ là đặc trưng cho topo của giải (bande) đang xét, độ cong toàn cục (courbure globale) và sự tồn tại hay không của cuộn xoáy (vortex) trong không gian nghịch đảo.

Một khe (gap) được gọi là topo nếu tổng các số Chern các băng nằm dưới khe đó là khác 0. Trong trường hợp đó sẽ có một mức năng lượng cho phép trong khe. Những electron chiếm trạng thái đó có thể chuyển động trong vật liệu theo một chiều không có chiều ngược. Những trạng thái đó gọi là được bảo vệ topo (protégé topologique), vậy tính chất đó là toàn cục (global) cho nên dòng chảy không bị nhiễu loạn bởi các khuyết tật hoặc các điểm bẩn (impurité) của mạng tinh thể. Đó cũng là ý tưởng trong siêu chảy ở đấy các nhiễu loạn gây nên độ nhớt đều bị loại bỏ.

Như vậy muốn có một mô tả toàn diện độ dẫn của một vật liệu người ta phải nghiên cứu không chỉ các giải điện tử, các cách lấp đầy mà còn phải biết số Chern. Điều này dẫn đến nhiều phát triển mới về lý thuyết và thực nghiệm với mục đích tìm ra những cách điện topo mới.

Năm 2005 Charles Kane và Eugene Mele (Mỹ) tìm ra một loại cách điện topo không biểu hiện bằng từ trường mà biểu hiện nhờ tương tác spin - quỹ đạo nối liền chuyển động của electron với spin hướng thẳng lên phía trên hoặc chúc xuống phía dưới. Như vậy ở đây ta không cần đến từ trường mà phải xét đến các đặc tính nội tại của vật liệu.

## 5. Còn các photon thì sao?

Có những loại cách điện topo không cần đến từ trường để có chuyển động một chiều. Vậy có thể dùng photon thay vì electron và sử dụng các mạng tinh thể photonique. Ở đây ta cũng có các giải cho phép và các giải cấm, và photon chuyển động trong những giải cho phép mà không được phép vào các khe. Và lý thuyết ở đây tương tự lý thuyết mạng electronic.

Ở đây ta không có nguyên lý loại trừ Pauli vì photon có spin nguyên. Ta nói cách điện photonic là chỉ nói đến sự tồn tại các khe nghiêm cấm đối với photon. Nói chung người ta đã có thể tạo nên photonique tích hợp và giải quyết bài toán chuyển động một chiều không đảo ngược.

## 6. Kết luận

Hiện tại người ta kết hợp khái niệm siêu chảy và topo của các giải năng lượng để tạo nên cách điện topo, một tương tự của hiệu ứng Hall lượng tử spin. Vai trò của spin được bảo đảm bởi số cuốn vòng quanh (enroulement) các cuộn xoáy (vortex) của siêu chảy ánh sáng.

Nhờ topo người ta có thể có nhiều loại lời giải lý thuyết cho vấn đề vận chuyển một chiều không đảo ngược, nhiều tiếp cận đã có thể thực hiện bằng thực nghiệm (như topo cách điện). Những kết quả này rất được khích lệ vì mở con đường tạo các mạch tích hợp quang học (photonique intégré) của tương lai.

## Tài liệu tham khảo

1. *Dompter les photons grâce à la topologie*, Olivier Bleu, Dmitry Solnyshkov, Guillaume Malpuech, Pour la science số tháng 9/2019.
2. *Những vấn đề mới trong Vật Lý hiện đại*, Cao Chi, NXB Tri thức, 2018.
