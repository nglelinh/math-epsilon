---
layout: epsilon_article
issue_slug: "so-09"
slug: "10-about-means-of-non-negative-numbers-and-positive-definite-matrices"
section: "Toán học hiện đại"
title: "About means of non-negative numbers and positive definite matrices"
author: "Đinh Trung Hòa"
pages: "69–74"
year: 2016
lang: vi
permalink: /epsilon/so-09/about-means-of-non-negative-numbers-and-positive-definite-matrices/
---

*Đinh Trung Hòa (Department of Fundamental Sciences, Ho Chi Minh University of Food Industry)*

*Trong bài viết ngắn này, tác giả Đinh Trung Hòa sẽ giới thiệu về lý thuyết trung bình của các số không âm và các ma trận xác định dương. Khởi đầu từ các khái niệm quen thuộc như trung bình cộng, trung bình nhân, trung bình điều hòa của hai số, tác giả đi đến khái quát hóa khái niệm trung bình. Tiếp theo bài viết giới thiệu các tính chất đặc trưng của hàm đơn điệu liên quan đến các trung bình. Cuối cùng, tác giả giới thiệu định nghĩa các dạng trung bình của hai ma trận. Từ các định nghĩa này và các bất đẳng thức số và hàm, các vấn đề tương ứng với ma trận sẽ được đặt ra một cách tự nhiên (và tác giả cùng với một số tác giả khác cũng đã thu được một số kết quả theo hướng này).*

*Bài viết này dựa trên các bài nói chuyện của TS Đinh Trung Hòa tại Đà Nẵng (cho nhóm học sinh THPT chuyên Lê Quý Đôn Đà Nẵng chuẩn bị dự thi HSG quốc gia năm 2014) và trong buổi seminar dành cho học sinh và sinh viên tại trung tâm Titan Education (năm 2015).*

*Đây là bài viết ngắn, văn phong dễ đọc nên chúng tôi để nguyên bản tiếng Anh. Để độc giả tiện theo dõi, chúng tôi xin chuyển ngữ và giải thích một số thuật ngữ tiếng Anh.*

- **Positive definite matrices** = ma trận xác định dương
- **Positive semidefinite** = nửa xác định dương
- **Successive iterations** = các bước lặp liên tiếp
- **Arithmetic, geometric, harmonic means** = trung bình cộng, trung bình nhân, trung bình điều hòa
- **Two-variable function** = hàm 2 biến
- **Monotone increasing** = đơn điệu tăng
- **One-to-one map** = ánh xạ 1–1
- **Reverse Cauchy inequality** = bất đẳng thức Cauchy ngược
- **Convex function** = hàm lồi
- **Classification** = phân loại
- **Quantum information theory** = Lý thuyết thông tin lượng tử
- **Matrix optimization** = Tối ưu hóa ma trận
- **Hermitian matrices** = ma trận Hermite
- **Eigenvalues** = giá trị riêng
- **Eigenspaces** = không gian riêng
- **Orthogonal projections** = hình chiếu vuông góc
- **Axiomatic approach** = cách tiếp cận tiên đề
- **Binary operation** = phép toán 2 ngôi
- **Riemannian manifold** = đa tạp Riemann
- **Weighted Heron mean** = trung bình Heron có trọng
- **North and south poles** = bắc cực và nam cực
- **Mathematical aspects** = khía cạnh toán học
- **Theory of operator and matrix** = lý thuyết toán tử và ma trận

---

In this short note we introduce the theory of means for non-negative numbers and positive definite matrices.

## 1. Some information about means for scalars

### 1.1. Some well-known means

We list some (not all) definitions of the geometric mean as follows:

- The unique solution of $$xa^{-1}x = b$$;
- The common limit of the successive iterations of harmonic and arithmetic means:

$$\sqrt{ab} = \lim_n a_n = \lim_n b_n,$$

where $$a_0 = a, b_0 = b, a_{n+1} = \frac{2a_n b_n}{a_n + b_n}, b_{n+1} = \frac{a_n + b_n}{2}$$.

- The maximum among real $$x$$ for which $$\begin{pmatrix} a & x \\ x & b \end{pmatrix}$$ is positive semidefinite, or its determinant is nonnegative: $$x^2 \leqslant ab$$.
- The unique midpoint for the metric $$\delta$$ on $$\mathbb{R}_+$$ given by $$\delta(x, y) = \left\lvert \log \frac{x}{y}\right\rvert$$:

$$\delta(a, b) = 2\delta(a, \sqrt{ab}) = 2\delta(b, \sqrt{ab});$$

- If $$x(t)$$ is the solution of $$x' = b - a^{-1}x$$ with initial condition $$x(0) = x_0 > 0$$, then $$\lim_{t \to \infty} x(t) = \sqrt{ab}$$.

It is well-known that for two nonnegative numbers $$a, b$$ and $$s \in [0, 1]$$

$$\left(\frac{a^{-1} + b^{-1}}{2}\right)^{-1} \leqslant \sqrt{ab} \leqslant \frac{a^s b^{1-s} + a^{1-s} b^s}{2} \leqslant \frac{a + b}{2}, \tag{1.1}$$

where $$\left(\frac{a^{-1} + b^{-1}}{2}\right)^{-1}$$ is the harmonic mean, $$\frac{a^s b^{1-s} + a^{1-s} b^s}{2}$$ is the Heinz mean and $$\frac{a + b}{2}$$ is the arithmetic mean.

The AM-GM inequality states that only the square has the smallest perimeter amongst all rectangles of equal area. At the same time, we have the following geometric interpretation: The geometric mean and the arithmetic mean are the midpoints of curves $$a^s b^{1-s}$$ and $$sa + (1 - s)b$$, respectively, connecting $$a$$ and $$b$$. And the Heinz mean is the curve connecting the geometric mean and the arithmetic mean when $$s$$ runs from $$0$$ to $$1$$.

Now, let us formulate a general approach of means. A mean $$M$$ of nonnegative numbers is a map from $$\mathbb{R}_+ \times \mathbb{R}_+$$ to $$\mathbb{R}_+$$ such that:

1) $$M(x, x) = x$$ for every $$x \in \mathbb{R}_+$$;
2) $$M(x, y) = M(y, x)$$ for every $$x, y \in \mathbb{R}_+$$;
3) If $$x < y$$, then $$x < M(x, y) < y$$;
4) If $$x < x'$$ and $$y < y'$$, then $$M(x, y) < M(x', y')$$;
5) $$M(x, y)$$ is continuous;
6) $$M(tx, ty) = tM(x, y)$$ ($$t, x, y \in \mathbb{R}_+$$).

A two-variable function $$M(x, y)$$ satisfying condition (6) can be reduced to a one-variable function

$$f(x) := M(1, x). \tag{1.2}$$

Namely, $$M(x, y)$$ is recovered from $$f$$ as $$M(x, y) = xf(x^{-1}y)$$. Mention that the corresponding to $$M$$ function $$f$$ is monotone increasing on $$\mathbb{R}_+$$. And that relation (1.2) forms a one-to-one map between means and monotone increasing functions on $$\mathbb{R}_+$$.

It is obvious that:

- The arithmetic mean is corresponding to $$\frac{1 + t}{2}$$;
- The geometric mean is corresponding to $$\sqrt{t}$$;
- The harmonic mean is corresponding to $$\frac{2t}{1 + t}$$;
- The log-mean $$L(x, y) = \frac{x - y}{\log x - \log y}$$ is corresponding to $$\frac{t - 1}{\log t}$$.

### 1.2. Monotone functions and means

Let $$f$$ be a monotone increasing function on $$[0, \infty)$$, then for any nonnegative number $$a, b$$,

$$f(\sqrt{ab}) \leqslant f\left(\frac{a + b}{2}\right). \tag{1.3}$$

It is natural to ask that if inequality (1.3) holds for any pair of positive number $$a, b$$ will the function $$f$$ be monotone increasing on $$[0, \infty)$$? The answer is positive, and follows from the elementary fact that for any positive numbers $$a \leqslant b$$ there exist positive number $$x, y$$ such that $$a$$ is arithmetic mean and $$b$$ is geometric mean of $$x, y$$.

An interesting and useful reverse Cauchy inequality is as follows: For any positive number $$x, y$$,

$$\frac{x + y}{2} \leqslant \sqrt{xy} + \frac{1}{2}\lvert x - y\rvert, \quad \text{or} \quad \min\{x, y\} \leqslant \sqrt{xy}. \tag{1.4}$$

**Proposition 1.** A function $$f$$ on $$[0, \infty)$$ is monotone increasing if and only if the following inequality

$$f\left(\frac{x + y}{2}\right) \leqslant f\left(\sqrt{xy} + \frac{1}{2}\lvert x - y\rvert\right), \tag{1.5}$$

holds for any pair of positive number $$x, y$$.

**Chứng minh.** Firstly, we show that for $$0 \leqslant a \leqslant b \leqslant \sqrt{2}a$$ there exist positive number $$x, y$$ such that

$$a = \frac{x + y}{2}, \quad b = \sqrt{xy} + \frac{1}{2}\lvert x - y\rvert.$$

We can assume that $$x \leqslant a$$. It is easy to see that for $$0 \leqslant a \leqslant b \leqslant \sqrt{2}a$$ the equation

$$b = \sqrt{x(2a - x)} + a - x,$$

or,

$$2x^2 + 2(b - 2a)x + (b - a)^2 = 0$$

has a positive solution. Consequently, if we have (1.5), then

$$f(a) = f\left(\frac{x + y}{2}\right) \leqslant f\left(\sqrt{xy} + \frac{1}{2}\lvert x - y\rvert\right) = f(b).$$

For arbitrary $$a \leqslant b$$, it is obvious that there exist numbers $$a_1, a_2, \ldots, a_m$$ such that

$$a = a_0 \leqslant a_1 \leqslant \cdots \leqslant a_m = b \quad \text{and} \quad a_i \leqslant a_{i+1} \leqslant \sqrt{2}a_i.$$

Apply above arguments, we can get $$f(a) \leqslant f(a_1) \leqslant f(a_2) \leqslant \cdots \leqslant f(a_m) = f(b)$$.

Of course we can get new characterization of monotone increasing functions by using other inequalities in (1.1).

### 1.3. Some classes of convex functions with means

Let $$M, N$$ be arbitrary means and $$f$$ be continuous on $$\mathbb{R}_+$$. We call $$f$$ to be $$MN$$-convex if for any nonnegative $$x, y$$,

$$f(M(x, y)) \leqslant N(f(x), f(y)). \tag{1.6}$$

If $$M(x, y) = N(x, y) = sx + (1 - s)y$$, then we have the class of convex functions, and inequality (1.6) is nothing but Jensen inequality for convex functions. Such functions have many applications in optimization, in information theory etc.

If $$M(x, y) = sx + (1 - s)y, N(x, y) = x^s y^{1-s}$$, then we have the class of log-convex functions.

If $$M(x, y) = N(x, y) = x^s y^{1-s}$$, then we have the class of geometrically convex functions.

According to applications of several kinds of convexity many mathematicians give effort to study the problem of classification of convex functions. And such a problem is more complicated for matrices.

## 2. A little about matrix means

In this section we talk about the matrix means that have many applications in quantum information theory, matrix optimizations etc.

Let $$M_n$$ be the space of $$n \times n$$ complex matrices. For $$A, B \in M_n$$, the notation $$A \leqslant B$$ means that $$B - A \in M_n^+$$ (i.e., $$\langle (B - A)x, x \rangle \geqslant 0$$ for any vector $$x$$). The spectrum of a matrix $$A \in M_n$$ is denoted by $$\sigma(A)$$. For a real-valued function $$f$$ of a real variable and a matrix $$A \in M_n^h$$, the value $$f(A)$$ is understood by means of the functional calculus for Hermitian matrices, i.e. if $$A = \sum \lambda_i P_i$$ (where $$\lambda_i$$ are eigenvalues of $$A$$, $$P_i$$ are orthogonal projections on the eigenspaces of $$\lambda_i$$), then the matrix $$f(A)$$ is defined as $$\sum f(\lambda_i)P_i$$. We can understand $$f(A)$$ in another way: Let $$A = U^* \operatorname{diag}(\lambda_1, \lambda_2, \ldots, \lambda_n) U$$ (where $$\lambda_i$$ are the eigenvalues of $$A$$), then

$$f(A) = U^* \operatorname{diag}(f(\lambda_1), \ldots, f(\lambda_n)) U.$$

Taking an axiomatic approach, Kubo and Ando [6] introduced the notions of connection and mean. A binary operation $$\sigma$$ defined on the set of positive definite matrices is called a *connection* if

(i) $$A \leqslant C, B \leqslant D$$ imply $$A \sigma B \leqslant C \sigma D$$;
(ii) $$C^*(A \sigma B)C \leqslant (C^* A C) \sigma (C^* B C)$$;
(iii) $$A_n \downarrow A$$ and $$B_n \downarrow B$$ imply $$A_n \sigma B_n \downarrow A \sigma B$$. If $$I \sigma I = I$$, then $$\sigma$$ is called a *mean*.

For $$A, B > 0$$, the $$t$$-geometric mean of positive definite matrices $$A, B$$ is

$$A \sharp_t B := A^{1/2} \left(A^{-1/2} B A^{-1/2}\right)^t A^{1/2}. \tag{2.1}$$

When $$t = 1/2$$, $$A \sharp B := A \sharp_{1/2} B$$ is called the geometric mean of $$A$$ and $$B$$, and it was first introduced in [8] and is often denoted by $$A \sharp B$$ in the literature (the problem of defining the geometric mean of two positive definite matrices was standing for more than 25 years because we could not just take the square root of product of two positive definite matrices $$AB$$!!).

The harmonic $$A ! B$$ and arithmetic $$A \nabla B$$ means are defined $$A ! B = 2(A^{-1} + B^{-1})^{-1}$$ and $$A \nabla B = \frac{A + B}{2}$$, respectively. A mean $$\sigma$$ is called to be symmetric if $$A \sigma B = B \sigma A$$ for any pair of positive definite matrices $$A, B$$.

It is well-known that the arithmetic mean $$\nabla$$ is the biggest among symmetric means. From the general theory of matrix means we know that $$\nabla \geqslant \sigma$$ and $$\tau \geqslant !$$. And we still have the following inequalities

$$A ! B \leqslant A \sharp B \leqslant A \nabla B. \tag{2.2}$$

The proof of (2.2) is not very difficult and based on the scalar case.

The $$t$$-geometric mean is interesting from the point of view of Riemannian geometry since the set $$P_n$$ of positive semidefinite matrices is a Riemannian manifold with the Riemannian metric [9]:

$$\delta(A, B) = \left(\sum_{i=1}^n \log^2 \lambda_i(A^{-1}B)\right)^{1/2}, \quad A, B \in P_n,$$

which is the distance between $$A$$ and $$B$$ so that the curve $$\beta(t) = A \sharp_t B, 0 \leqslant t \leqslant 1$$, is the unique geodesic joining $$A$$ and $$B$$ in $$P_n$$. The picture is more interesting if we consider the weighted Heron mean $$(1 - \lambda)\frac{A + B}{2} + \lambda A \sharp B$$ ($$\lambda \in [0, 1]$$) that connects two midpoints $$\frac{A + B}{2}$$ and $$A \sharp B$$ (this model looks like the earth with $$A$$ and $$B$$ are the north and south poles, respectively!).

## 3. Concluding comment

Many properties formulated in Subsection 1.1 have been studied for matrices [10]. Some interesting information related to the last part of Subsection 1.1 can be found in [1] (Petz is one of the most active mathematicians in studying mathematical aspects of quantum information theory) where the author discusses about means of more than 2 positive semidefinite matrices. Matrix analogs of results in Subsection 1.2 recently was studied by Ando and Hiai [11] and by the author [12]. At that time, problems of characterization of matrix convex functions in sense of Subsection 1.3 are still in research interests of many mathematicians. Nowadays, the theory of operator and matrix means is one of the most studied in matrix analysis with many applications in machine learning and quantum theory etc.

## Tài liệu tham khảo

[1] D. Petz. Means of positive matrices: Geometry and a conjecture. *Annales Mathematicae et Informaticae*. 32 (2005) 129-139.

[2] F. Topsøe. Basic Concepts, Identities and Inequalities the Toolkit of Information Theory. *Entropy*, 3 (2001) 162.

[3] K. M. R. Audenaert, J. Calsamiglia, Ll. Masanes, R. Munoz-Tapia, A. Acin, E. Bagan and F. Verstraete, Discriminating States: The Quantum Chernoff Bound, *Phys. Rev. Lett.* 98 (2007) 160501.

[4] D. Bini, B. Meini, F. Poloni, An effective matrix geometric mean satisfying the Ando-Li-Mathias properties, *Math. Comp.* 79 (2010) 437-452.

[5] S. Furuichi, K. Yanagi, and K. Kuriyama, Fundamental properties of Tsallis relative entropy, *J. Math. Phys.* 45(12) (2004) 4868-4877.

[6] F. Kubo and T. Ando, Means of positive linear operators, *Math. Ann.* 246(3) (1980) 205-224.

[7] H. Lee, Y. Lim, T. Yamazaki, Multi-variable weighted geometric means of positive definite matrices, *Linear Algebra Appl.* 435(2) (2011) 307-322.

[8] W. Pusz, S. L. Woronowicz, Functional calculus for sesquilinear forms and the purification map, *Rep. Math. Phys.*, 8 (1975), 159-170.

[9] R. Bhatia, *Positive Definite Matrices*, Princeton University Press, New Jersey, 2007.

[10] J. D. Lawson, Y. Lim, The geometric mean, matrices, metrics, and more, *Amer. Math. Monthly* 108 (2001), 797-812.

[11] T. Ando, F. Hiai, Log majorization and complementary Golden-Thompson type inequalities, *Linear Algebra Appl.*, 197/198 (1994), 113–131.

[12] Dinh Trung Hoa. On characterization of operator monotone functions. *Linear Algebra and Its Applications*. 487 (2015) 260-267.
