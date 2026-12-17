---
layout: epsilon_article
issue_slug: "so-11"
slug: "11-note-on-hermite-hadamard-inequalities"
section: "Giải tích"
title: "Note on Hermite - Hadamard Inequalities"
author: "Vandanjav Adiyasuren, Enkhee Davaadulam, Bold Sanchir"
pages: "100–102"
year: 2016
lang: vi
permalink: /epsilon/so-11/note-on-hermite-hadamard-inequalities/
---

*Vandanjav Adiyasuren (National University of Mongolia)*
*Enkhee Davaadulam, Bold Sanchir (Mongolian University of Life Science)*

**Abstract.** In this note we generalize some result of [1].

## 1. Introduction

Let $$f \colon [a, b] \to \mathbb{R}$$ be a convex function, then the inequality

$$f\left(\frac{a + b}{2}\right) \leqslant \frac{1}{b - a} \int_a^b f(x)\,dx \leqslant \frac{f(a) + f(b)}{2}, \qquad (1.1)$$

is known as the Hermite–Hadamard inequality (see [3] for more information). Since then, some refinements of the Hermite–Hadamard inequality on convex functions have been extensively investigated by a number of authors (e.g., [2, 4]).

## 2. Main Result

**Theorem 1.** Assume that $$f \colon I \to \mathbb{R}$$ is a convex function on $$I$$. Then for all $$\lambda \in [0, 1]$$, we have

$$f\left(\frac{a + b}{2}\right) \leqslant l_n(\lambda) \leqslant \frac{1}{b - a} \int_a^b f(x)\,dx \leqslant L_n(\lambda) \leqslant \frac{f(a) + f(b)}{2}, \qquad (2.1)$$

where

$$l_n(\lambda) = \frac{1}{n} \sum_{k=0}^{n-1} \left[\lambda \cdot f\left(a + \frac{(b - a)(2k + 1)\lambda}{2n}\right) + (1 - \lambda) f\left(\lambda b + (1 - \lambda)a + \frac{(2k + 1)(1 - \lambda)(b - a)}{2n}\right)\right],$$

and

$$
\begin{aligned}
L_n(\lambda) = \frac{1}{2n} \sum_{k=0}^{n-1} \Bigg[ & \lambda \left(f\left(a + \frac{(k + 1)\lambda(b - a)}{n}\right) + f\left(a + \frac{k(b - a)\lambda}{n}\right)\right) \\
& + (1 - \lambda) \left(f\left(\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}\right) + f\left(\lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}\right)\right)\Bigg].
\end{aligned}
$$

*Proof.* First we denote

$$
\begin{aligned}
\int_a^b f(x)\,dx &= \int_a^{\lambda b + (1 - \lambda)a} f(x)\,dx + \int_{\lambda b + (1 - \lambda)a}^b f(x)\,dx \\
&= \sum_{k=0}^{n-1} \int_{a + \frac{k(b - a)\lambda}{n}}^{a + \frac{(k + 1)(b - a)\lambda}{n}} f(x)\,dx + \sum_{k=0}^{n-1} \int_{\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}}^{\lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}} f(x)\,dx. \qquad (2.2)
\end{aligned}
$$

Applying $$(1.1)$$ on the subinterval $$\left[a + \frac{k(b - a)\lambda}{n}, a + \frac{(k + 1)(b - a)\lambda}{n}\right]$$, $$(k = 0, \dots, n - 1)$$, we get

$$
\begin{aligned}
\sum_{k=0}^{n-1} f\left(a + \frac{(b - a)(2k + 1)\lambda}{2n}\right) &\leqslant \frac{n}{(b - a)\lambda} \sum_{k=0}^{n-1} \int_{a + \frac{k(b - a)\lambda}{n}}^{a + \frac{(k + 1)(b - a)\lambda}{n}} f(x)\,dx \\
&\leqslant \frac{1}{2} \sum_{k=0}^{n-1} \left(f\left(a + \frac{(k + 1)\lambda(b - a)}{n}\right) + f\left(a + \frac{k(b - a)\lambda}{n}\right)\right). \qquad (2.3)
\end{aligned}
$$

Applying $$(1.1)$$ again on $$\left[\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}, \lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}\right]$$, $$(k = 0, \dots, n - 1)$$ we get

$$
\begin{aligned}
\sum_{k=0}^{n-1} f\left(\lambda b + (1 - \lambda)a + \frac{(2k + 1)(1 - \lambda)(b - a)}{2n}\right) &\leqslant \frac{n}{(1 - \lambda)(b - a)} \sum_{k=0}^{n-1} \int_{\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}}^{\lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}} f(x)\,dx \\
&\leqslant \frac{1}{2} \sum_{k=0}^{n-1} \left(f\left(\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}\right) + f\left(\lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}\right)\right). \qquad (2.4)
\end{aligned}
$$

Multiplying $$(2.3)$$ by $$\lambda$$, $$(2.4)$$ by $$(1 - \lambda)$$ and adding the resulting inequalities, we get:

$$l_n(\lambda) \leqslant \frac{1}{b - a} \int_a^b f(x)\,dx \leqslant L_n(\lambda), \qquad (2.5)$$

where $$l_n(\lambda)$$ and $$L_n(\lambda)$$ are defined as in Theorem 1.

Using the fact that $$f$$ is a convex function, we obtain

$$
\begin{aligned}
l_n(\lambda) &= \frac{1}{n} \sum_{k=0}^{n-1} \left[\lambda \cdot f\left(a + \frac{(b - a)(2k + 1)\lambda}{2n}\right) + (1 - \lambda) f\left(\lambda b + (1 - \lambda)a + \frac{(2k + 1)(1 - \lambda)(b - a)}{2n}\right)\right] \\
&\geqslant \frac{1}{n} \sum_{k=0}^{n-1} f\left[\lambda\left(a + \frac{(b - a)(2k + 1)\lambda}{2n}\right) + (1 - \lambda)\left(\lambda b + (1 - \lambda)a + \frac{(2k + 1)(1 - \lambda)(b - a)}{2n}\right)\right] \\
&\geqslant f\left[\frac{1}{n} \sum_{k=0}^{n-1} \left(\lambda\left(a + \frac{(b - a)(2k + 1)\lambda}{2n}\right) + (1 - \lambda)\left(\lambda b + (1 - \lambda)a + \frac{(2k + 1)(1 - \lambda)(b - a)}{2n}\right)\right)\right] \\
&= f\left(\frac{a + b}{2}\right). \qquad (2.6)
\end{aligned}
$$

Other side, we can easily see that

$$
\begin{aligned}
f\left(a + \frac{(k + 1)(b - a)\lambda}{n}\right) &\leqslant \frac{n - (k + 1)\lambda}{n} f(a) + \frac{(k + 1)\lambda}{n} f(b), \qquad (2.7) \\
f\left(a + \frac{k(b - a)\lambda}{n}\right) &\leqslant \frac{n - k\lambda}{n} f(a) + \frac{k\lambda}{n} f(b), \qquad (2.8) \\
f\left(\lambda b + (1 - \lambda)a + \frac{k(1 - \lambda)(b - a)}{n}\right) &\leqslant \frac{(n - k)(1 - \lambda)}{n} f(a) + \frac{\lambda n + k(1 - \lambda)}{n} f(b), \qquad (2.9) \\
f\left(\lambda b + (1 - \lambda)a + \frac{(k + 1)(1 - \lambda)(b - a)}{n}\right) &\leqslant \frac{(n - k - 1)(1 - \lambda)}{n} f(a) + \frac{\lambda n + (k + 1)(1 - \lambda)}{n} f(b). \qquad (2.10)
\end{aligned}
$$

Multiplying $$(2.7)$$ and $$(2.8)$$ by $$\lambda$$, $$(2.9)$$ and $$(2.10)$$ by $$(1 - \lambda)$$ and adding over $$k = 0, \dots, n - 1$$, we get:

$$L_n(\lambda) \leqslant \frac{f(a) + f(b)}{2}. \qquad (2.11)$$

Then by $$(2.5)$$, $$(2.6)$$ and $$(2.11)$$ we get $$(2.1)$$. $$\blacksquare$$

## References

[1] Abdallah El Farissi. "Simple proof and Refinement of Hermite-Hadamard Inequality", *Journal of Mathematical Inequalities*, Volume 4, Number 3 (2010), 365–369.

[2] Dragomir, S. S. and Pearce, C. E. M. *Selected Topics on Hermite-Hadamard Inequalities*, RGMIA Monographs (`http://rgmia.vu.edu.au/monographs/hermitehadamard.html`), Victoria University, 2000.

[3] Hadamard, J. "Étude sur les propriétés des fonctions entières en particulier d'une fonction considérée par Riemann", *J. Math. Pures Appl.* 58, 171–215 (1893).

[4] Pečarić, J. E., Proschan, F. and Tong, Y. C. *Convex Functions, Partial Orderings and Statistical Applications*, Academic Press, New York, 1992.
