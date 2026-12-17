---
layout: epsilon_article
issue_slug: "so-06"
slug: "07-nhan-dang-cho-meo"
section: "Toán học ứng dụng"
title: "Nhận dạng chó mèo"
author: "Bình Nguyễn (Trường Đại học Khoa học Tự nhiên, ĐHQG - TP.HCM)"
pages: "59–66"
year: 2015
lang: vi
permalink: /epsilon/so-06/nhan-dang-cho-meo/
---

## Tóm tắt

Toán học không khô khan như nhiều người từng nghĩ mà gắn liền mật thiết với cuộc sống xung quanh chúng ta. Đã từ lâu nay, có rất nhiều ứng dụng thiết thực được xây dựng dựa trên các cơ sở toán học bao gồm các phép biến đổi và thuật toán cơ bản như biến đổi Fourier, biến đổi Wavelet, thuật toán SVD (singular value decomposition), thuật toán LDA (Linear Discrimination Analysis), thuật toán phân rã trị riêng (eigen decomposition)... Trong số đó, có thể nói đến các ứng dụng liên quan đến nhận dạng hình ảnh (image recognition) trên điện thoại thông minh (smart phones), nơi người ta có thể quan sát hình ảnh trong ngôi nhà của mình thông qua một camera, tự động nhận được tin nhắn khi có người lạ đột nhập vào nhà, hoặc biết được các thú cưng ở nhà có đang lén lút làm gì không. Trong bài viết này, tác giả sẽ giới thiệu độc giả xây dựng một hệ thống nhận dạng chó mèo đơn giản thông qua các thuật toán cơ bản trong Toán học.

## 1. Giới thiệu

Bài viết tập trung vào việc xây dựng một hệ thống thông minh có thể phân biệt được chó và mèo. Nếu nhìn bằng mắt thường, không khó để bất cứ ai có thể thực hiện chính xác việc này. Vấn đề đặt ra ở đây là trong trường hợp có một bộ ảnh chó mèo cho trước, làm sao chúng ta tìm ra một phương pháp giúp cho một máy tính có thể nhận biết hình ảnh chó mèo. Hệ thống càng thông minh khi đạt được độ chính xác gần giống như con người.

Để nhận biết được ảnh chó mèo từ một bức ảnh, thông thường chúng ta sẽ dựa vào các đường nét bên trong bức ảnh đó. Ảnh chó sẽ chứa một số nét đặc trưng góc cạnh (edge) riêng biệt giúp chúng ta phân biệt được với ảnh mèo. Trong phân tích thời gian - tần số, biến đổi Wavelet được biết như là một trong những phương pháp hữu ích để biểu diễn thông tin tín hiệu theo nhiều tỉ lệ khác nhau. Không những thế, biến đổi wavelet còn cực kỳ hữu ích trong việc dò tìm cạnh (edge detection) trong một bức ảnh. Chính vì thế, trong bài toán này, chúng tôi sẽ sử dụng biến đổi wavelet để biểu diễn thông tin trong các ảnh chó mèo.

Như đã đề cập trước đó, bài viết này sẽ giới thiệu một thuật toán đơn giản giúp máy tính có thể phân biệt được giữa chó và mèo. Thuật toán sẽ bao gồm các bước sau đây:

- **Bước 0:** Cho trước $$M$$ ảnh chó và $$M$$ ảnh mèo trong tập huấn luyện (training set).
- **Bước 1:** Phân rã (decompose) các ảnh chó mèo thông qua các hàm wavelet cơ sở (Wavelet basis functions). Mục đích của bước này là thực hiện thao tác dò tìm cạnh (edge detection) trong bức ảnh.
- **Bước 2:** Từ các ảnh mở rộng wavelet (wavelet expanded images) trong tập huấn luyện, dùng thuật toán SVD để tìm kiếm các thành phần chính (the principal components) liên quan tương ứng đến chó và mèo.
- **Bước 3:** Tìm kiếm một ngưỡng quyết định để phân biệt giữa chó và mèo bằng thuật toán LDA (Linear Discrimination Analysis).
- **Bước 4:** Kiểm tra tính hiệu quả của thuật toán trên $$N$$ ảnh chó và $$N$$ ảnh mèo. Thông thường, người ta chọn tỉ lệ $$M : N = 4 : 1$$.

Trong những phần tiếp theo, độc giả sẽ được tìm hiểu sâu hơn từng bước trong thuật toán trên.

## 2. Xây dựng thuật toán

Để minh hoạ cho thuật toán, chúng ta xét bức ảnh chó Bull trong Hình 7.3 (trong bản in). Trong tập huấn luyện, chúng ta có tất cả 98 ảnh chó và 98 ảnh mèo và tất cả các ảnh đều được điều chỉnh kích cỡ về kích thước $$64 \times 64$$. Quá trình tiền xử lý này được mô tả như trong hàm `preprocess.m` dưới đây.

```matlab
function [newImage] = preprocess(imagePath)
    oldImage = imread(imagePath);
    newImage = imresize(oldImage,[64,64]);
end
```

Sau đó, tất cả các ảnh huấn luyện sẽ được phân rã thành các cơ sở wavelet bằng cách sử dụng biến đổi wavelet rời rạc. Trong Matlab, độc giả có thể sử dụng hàm `dwt2` sau đây để thực hiện phép biến đổi wavelet rời rạc hai chiều cho các ảnh này:

```matlab
[cA, cH, cV, cD] = dwt2(X,wname)
```

Ở đây, `cA` là ma trận hệ số thành phần xấp xỉ (the approximation coefficient matrix) còn `cH`, `cV`, và `cD` là ma trận hệ số thành phần chi tiết (the detail coefficient matrix) tính được thông qua việc phân tích ảnh đầu vào `X`. Tham số `wname` đại diện cho tên hàm wavelet được sử dụng. Trong ví dụ này, chúng ta sẽ sử dụng bộ lọc Haar để thực hiện quá trình phân rã wavelet.

Sau khi phân rã ảnh chó mèo bằng biểu diễn wavelet, chúng ta sẽ tìm phương pháp tiếp cận để có thể phân biệt được ảnh chó và mèo. Để thực hiện điều này, một trong những cách chúng ta có thể tiếp cận là phân rã tập ảnh chó mèo bằng thuật toán SVD, nghĩa là chó mèo sẽ được biểu diễn bằng các thành phần chính (principal components). Sau đó, chúng ta sẽ dùng phương pháp LDA để huấn luyện một hệ thống phân biệt được chó mèo.

Nhìn chung, thuật toán chúng ta sẽ tiến hành những bước sau đây:

```matlab
dog_folder_path='./training/dog';
cat_folder_path='./training/cat';
dog_wave = dc_wavelet(dog_folder_path);
cat_wave = dc_wavelet(cat_folder_path);
feature=20;
[result,w,U,S,V,th] = dc_trainer(dog_wave,cat_wave,feature);
```

Trong thuật toán trên, các ảnh về chó và mèo sẽ được đưa vào hệ thống và sau đó được đưa vào thuật toán Wavelet được mô tả như sau:

```matlab
function [dcData] = dc_wavelet(dc_folder_path)
    allFiles=dir(dc_folder_path);
    allNames = {allFiles.name};
    nw=32*32;
    index=1;
    for i = 1:length(allNames)
        filename=fullfile(allNames{i});
        filename=fullfile(dc_folder_path,filename);
        display(filename)
        I=imread(filename);
        J=imresize(I,[64,64]);
        J=rgb2gray(J);
        [~,cH,cV,~] = dwt2(J,'Haar');
        nbcol = size(colormap(gray),1);
        cod_cH1 = wcodemat(cH,nbcol);
        cod_cV1 = wcodemat(cV,nbcol);
        cod_edge=cod_cH1+cod_cV1;
        dcData(:,index)=reshape(cod_edge,nw,1);
    end
end
```

Thuật toán huấn luyện được mô tả như trong hàm `dc_trainer.m`.

```matlab
function [result,w,U,Sigma,V,threshold]=dc_trainer(dog0,cat0,feature)
    nd=length(dog0(1,:));
    nc=length(cat0(1,:));
    [U,Sigma,V] = svd([dog0,cat0],0);
    animals = Sigma*V';
    U = U(:,1:feature);
    dogs = animals(1:feature,1:nd);
    cats = animals(1:feature,nd+1:nd+nc);
    md = mean(dogs,2);
    mc = mean(cats,2);
    Sw=0;
    for i=1:nd
        Sw = Sw + (dogs(:,i)-md)*(dogs(:,i)-md)';
    end
    for i=1:nc
        Sw = Sw + (cats(:,i)-mc)*(cats(:,i)-mc)';
    end
    Sb = (md-mc)*(md-mc)';
    [V2,D] = eig(Sb,Sw);
    [lambda,ind] = max(abs(diag(D)));
    w = V2(:,ind); w = w/norm(w,2);
    vdog = w'*dogs; vcat = w'*cats;
    result = [vdog,vcat];
    if mean(vdog)>mean(vcat)
        w = -w;
        vdog = -vdog;
        vcat = -vcat;
    end
    sortdog = sort(vdog);
    sortcat = sort(vcat);
    t1 = length(sortdog);
    t2 = 1;
    while sortdog(t1)>sortcat(t2)
        t1 = t1-1;
        t2 = t2+1;
    end
    threshold = (sortdog(t1)+sortcat(t2))/2;
end
```

Có thể thấy, trong bước đầu tiên của quá trình huấn luyện, chúng ta sử dụng phân rã SVD trên dữ liệu tạo ra từ biến đổi Wavelet cho từng ảnh huấn luyện. Với tập huấn luyện gồm 98 ảnh mèo và 98 ảnh chó, sau khi thực hiện phép biến đổi Wavelet, chúng ta thu được một véc tơ có tổng độ dài $$32 \times 32 = 1024$$. Kết hợp dữ liệu huấn luyện ($$98 + 98 = 196$$ ảnh), chúng ta sẽ tạo ra được ma trận mới có kích thước $$1024 \times 196$$. Đến bước này, chúng ta sẽ sử dụng thuật toán SVD dạng rút gọn trên ma trận này để có thể trích ra được các thành phần chính $$U$$, $$\Sigma$$ và $$V$$.

Tuy nhiên, chúng ta không nhất thiết phải sử dụng tất cả các thành phần chính (principal components) thu được từ thuật toán SVD để làm đặc trưng cho việc nhận dạng. Ở đây, chúng ta chỉ cần dùng một số lượng vừa đủ các thành phần chính, cái mà được xác định thông qua biến `feature`. Giả sử số lượng thành phần chính chúng ta chọn là 20. Khi đó, từ ma trận $$U$$ và $$\Sigma V^*$$ thu được, chúng ta sẽ trích ra 20 cột đầu tiên của ma trận $$U$$ và 20 dòng đầu tiên của ma trận $$\Sigma V^*$$.

Một câu hỏi đặt ra tại sao chúng ta lại sử dụng ma trận $$\Sigma V^*$$? Như đã biết, $$\Sigma$$ là ma trận đường chéo mà các thành phần đường chéo của nó chính là singular value của ma trận $$1024 \times 196$$ ban đầu. Chính vì thế, việc chọn ma trận $$\Sigma V^*$$ sẽ tạo nên trọng số cho các mode của một ảnh (mèo hoặc chó) cho trước khi chiếu lên $$\Sigma V^*$$.

Sau khi chúng ta thực hiện các bước phân rã Wavelet và SVD cho từng bức ảnh chó mèo trong tập huấn luyện, chúng ta sẽ tìm cách sử dụng những thông tin này để quyết định xem ảnh cho trước là ảnh con vật nào. Thuật toán LDA 2-lớp được sử dụng trong bài toán này. Một trong những mục tiêu của thuật toán LDA chính là tìm ra phép chiếu hiệu quả nhất sao cho dữ liệu khi chiếu xuống một không gian con cho trước có thể phân chia tốt.

Như trong Hình 7.7, với dữ liệu hai lớp cho trước, phép chiếu LDA đã tạo ra một phân bố lý tưởng cho dữ liệu khi giá trị trung bình của dữ liệu hai lớp trên hệ trục mới $$\mu_1$$ và $$\mu_2$$ hoàn toàn tách rời nhau. Nếu xét về khía cạnh toán học, phép chiếu trên thoả mãn:

$$w = \arg\max_w \frac{w^T S_B w}{w^T S_W w}, \tag{2.1}$$

trong đó, các ma trận phân tán giữa các lớp $$S_B$$ và trong một lớp $$S_W$$ được tính như sau:

$$\begin{aligned}
S_B &= (\mu_2 - \mu_1)(\mu_2 - \mu_1)^T \tag{2.2} \\
S_W &= \sum_{i=1}^{2} \sum_x (x - \mu_i)(x - \mu_i)^T \tag{2.3}
\end{aligned}$$

Dễ thấy, nghiệm của bài toán (2.1) chính là véc tơ riêng tương ứng với trị riêng lớn nhất $$\lambda$$ của bài toán trị riêng:

$$S_B w = \lambda S_W w. \tag{2.4}$$

Để giải được bài toán trị riêng trên, chúng ta có thể dùng hàm `eig` trong Matlab để tìm giá trị $$w$$ tương ứng. Như vậy với các ảnh chó mèo nằm trong tập huấn luyện ban đầu, chúng ta sẽ chiếu xuống cơ sở LDA để thu được phân bố tương ứng. Khi đó, chúng ta cần tìm một ngưỡng (threshold) để giúp phân loại một bức ảnh nằm trong nhóm con vật nào. Tuy nhiên, thuật toán vẫn không tránh khỏi một số trường hợp ảnh mèo nhận nhầm thành ảnh chó và ngược lại. Càng nhiều đặc trưng sử dụng, chúng ta hi vọng càng giảm số lỗi trong quá trình nhận dạng.

![Phép chiếu LDA tạo ra một phân bố lý tưởng và dữ liệu thu được trên hệ trục mới hoàn toàn có thể phân chia thành hai lớp khác nhau](/public/epsilon/so-06/figures/hinh-7-7-phep-chieu-lda.svg)

Để kiểm tra chất lượng đạt được của hệ thống vừa xây dựng, chúng ta tiến hành kiểm tra với 16 ảnh mèo và 16 ảnh chó (hoàn toàn độc lập với tập ảnh huấn luyện ban đầu).

```matlab
%Test on the testing dataset:
testing_set='./testing'
% wavelet transformation
testing_wavelet = dc_wavelet(testing_set);
% SVD projection
TestMat = U'*testing_wavelet;
% LDA projection
pval = w'*TestMat;
% 16 cats and 16 dogs
hiddenlabels=[1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1
,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0];
TestNum = length(pval);
%cat = 1, dog = 0
ResVec = (pval>threshold)
disp('Number of mistakes');
errNum = sum(abs(ResVec - hiddenlabels))
disp('Rate of success');
sucRate = 1-errNum/TestNum
```

Với bộ dữ liệu chúng tôi đã xét, tỉ lệ nhận dạng đúng đạt được khoảng 72%. Chúng tôi xin nhường lại phần cải tiến cho độc giả của Epsilon trong số báo này.

## Lời cảm ơn

Tác giả chân thành cảm ơn TS. Lê Phong và TS. Đặng Nguyễn Đức Tiến đã sửa lỗi và góp ý cho bản thảo.
