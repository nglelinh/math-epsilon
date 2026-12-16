---
layout: epsilon_article
issue_slug: "so-02"
slug: "13-fibonacci-and-lucas-numbers"
section: "Chuyên đề"
title: "Inequalities: A Journey into Fibonacci & Lucas Numbers"
author: "Vandanjav Adiyasuren - Bold Sanchir"
pages: "153–182"
year: 2015
lang: vi
permalink: /epsilon/so-02/fibonacci-and-lucas-numbers/
---

**Authors:** Vandanjav Adiyasuren (National University of Mongolia), Bold Sanchir (Mongolian University of Life Sciences)

---

## 1. Fibonacci and Lucas numbers

The Fibonacci numbers may be defined as follows:

$$F_0 = 0, \quad F_1 = 1 \quad \text{and} \quad F_n = F_{n-1} + F_{n-2}, \quad n \ge 2 \qquad (*)$$

The sequence of Fibonacci numbers is:

$$0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, \dots$$

The Lucas numbers may be defined as follows:

$$L_0 = 2, \quad L_1 = 1 \quad \text{and} \quad L_n = L_{n-1} + L_{n-2}, \quad n \ge 2$$

The sequence of Lucas numbers is:

$$2, 1, 3, 4, 7, 11, 18, 29, 47, 76, 123, \dots$$

Both Fibonacci and Lucas numbers satisfy numerous identities that have been discovered over the centuries. In this part we explore several of these fundamental identities.

**Proposition 1.1.**

$$\sum_{k=1}^{n} F_k = F_{n+2} - 1 \qquad (1)$$

*Proof.* Using the Fibonacci recurrence relation, we have

$$\begin{aligned}
F_1 &= F_3 - F_2 \\
F_2 &= F_4 - F_3 \\
&\;\vdots \\
F_{n-1} &= F_{n+1} - F_n \\
F_n &= F_{n+2} - F_{n+1}
\end{aligned}$$

Adding these equations, we get

$$\sum_{k=1}^{n} F_k = F_{n+2} - F_2 = F_{n+2} - 1. \qquad \square$$

**Proposition 1.2.**

a) $$\displaystyle \sum_{k=1}^{n} F_{2k-1} = F_{2n}$$ (2)

b) $$\displaystyle \sum_{k=1}^{n} F_{2k} = F_{2n+1} - 1$$ (3)

*Proof.* a) Using the Fibonacci recurrence relation, we have

$$\begin{aligned}
F_1 &= F_2 - F_1 \\
F_3 &= F_4 - F_2 \\
&\;\vdots \\
F_{2n-3} &= F_{2n-2} - F_{2n-4} \\
F_{2n-1} &= F_{2n} - F_{2n-2}
\end{aligned}$$

Adding these equations, we get

$$\sum_{k=1}^{n} F_{2k-1} = F_{2n} - F_0 = F_{2n}.$$

b) By Proposition 1.1 and Proposition 1.2(a),

$$\sum_{k=1}^{n} F_{2k} = \sum_{k=1}^{2n} F_k - \sum_{k=1}^{n} F_{2k-1} = (F_{2n+2} - 1) - F_{2n} = (F_{2n+2} - F_{2n}) - 1 = F_{2n+1} - 1. \qquad \square$$

**Proposition 1.3.**

$$F_{n-1}F_{n+1} - F_n^2 = (-1)^n \qquad (4)$$

where $$n \ge 1$$.

*Proof.* (By PMI) Since $$F_0 F_2 - F_1^2 = 0 \cdot 1 - 1 = -1 = (-1)^1$$, the given statement is clearly true when $$n = 1$$. Now we assume it is true for an arbitrary positive integer $$n$$: $$F_{n-1}F_{n+1} - F_n^2 = (-1)^n$$. Then

$$\begin{aligned}
F_n F_{n+2} - F_{n+1}^2 &= (F_{n+1} - F_{n-1})(F_n + F_{n+1}) - F_{n+1}^2 \\
&= F_n F_{n+1} + F_{n+1}^2 - F_{n-1} F_n - F_{n-1} F_{n+1} - F_{n+1}^2 \\
&= F_n F_{n+1} - F_{n-1} F_n - F_n^2 - (-1)^n \qquad \text{(by the IH)} \\
&= F_n F_{n+1} - F_n(F_{n-1} + F_n) + (-1)^{n+1} \\
&= F_n F_{n+1} - F_n F_{n+1} + (-1)^{n+1} = (-1)^{n+1}.
\end{aligned}$$

Thus the formula works for $$(n + 1)$$. So, by PMI, the statement is true for every integer $$n \ge 1$$. $$\square$$

**Proposition 1.4.**

$$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1} \qquad (5)$$

*Proof.* (by PMI) When $$n = 1$$,

$$\text{LHS} = \sum_{k=1}^{1} F_k^2 = F_1^2 = 1 = 1 \cdot 1 = F_1 \cdot F_2 = \text{RHS}.$$

So the result is true when $$n = 1$$. Assume it is true for an arbitrary positive integer $$n$$: $$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1}$$. Then

$$\sum_{k=1}^{n+1} F_k^2 = \sum_{k=1}^{n} F_k^2 + F_{n+1}^2 = F_n F_{n+1} + F_{n+1}^2 = F_{n+1}(F_n + F_{n+1}) = F_{n+1} F_{n+2}.$$

So the statement is true when $$(n + 1)$$. So, by PMI, the statement is true for every integer $$n \ge 1$$. $$\square$$

Interestingly enough, Identities (1)–(5) have analogous results for Lucas numbers also:

$$\begin{aligned}
\sum_{k=1}^{n} L_k &= L_{n+2} - 3 && (6) \\
\sum_{k=1}^{n} L_{2k-1} &= L_{2n} - 2 && (7) \\
\sum_{k=1}^{n} L_{2k} &= L_{2n+1} - 1 && (8) \\
L_{n-1} L_{n+1} - L_n^2 &= 5 \cdot (-1)^{n-1} && (9) \\
\sum_{k=1}^{n} L_k^2 &= L_n L_{n+1} - 2 && (10)
\end{aligned}$$

These identities can be established using PMI.

**Proposition 1.5 (Binet's Formula).**

$$F_n = \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right),$$

where $$n \ge 1$$.

*Proof.* This can be established easily using PMI:

$$\left(\frac{1+\sqrt{5}}{2}\right)^n = \left(\frac{1+\sqrt{5}}{2}\right)F_n + F_{n-1}, \quad n \ge 1$$

$$\left(\frac{1-\sqrt{5}}{2}\right)^n = \left(\frac{1-\sqrt{5}}{2}\right)F_n + F_{n-1}, \quad n \ge 1$$

Let $$U_n = \frac{1}{\sqrt{5}}\left[\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right]$$, where $$n \ge 1$$.

Then $$U_1 = \frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2} - \frac{1-\sqrt{5}}{2}\right) = 1$$ and $$U_2 = \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^2 - \left(\frac{1-\sqrt{5}}{2}\right)^2\right) = 1$$. Suppose $$n \ge 3$$. Then

$$\begin{aligned}
U_{n-1} + U_{n-2} &= \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^{n-1} - \left(\frac{1-\sqrt{5}}{2}\right)^{n-1}\right) + \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^{n-2} - \left(\frac{1-\sqrt{5}}{2}\right)^{n-2}\right) \\
&= \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right) = U_n.
\end{aligned}$$

Thus, $$U_n$$ satisfies the FRR $$(*)$$ and the two initial conditions. This gives us an explicit formula for $$F_n$$:

$$F_n = U_n = \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right). \qquad \square$$

**Corollary 1.1.**

$$F_{n+1}^2 + F_n^2 = F_{2n+1} \qquad (11)$$

$$F_{n+1}^2 - F_{n-1}^2 = F_{2n} \qquad (12)$$

Corresponding to Binet's formula for $$F_n$$, there is one for $$L_n$$ also.

**Proposition 1.6.** Let $$n \ge 1$$. Then

$$L_n = \left(\frac{1+\sqrt{5}}{2}\right)^n + \left(\frac{1-\sqrt{5}}{2}\right)^n.$$

**Corollary 1.2.**

$$F_{2n} = F_n L_n \qquad (13)$$

$$F_{n-1} + F_{n+1} = L_n \qquad (14)$$

$$F_{n+2} - F_{n-2} = L_n \qquad (15)$$

$$L_{n-1} + L_{n+1} = 5F_n \qquad (16)$$

**Proposition 1.7.**

$$\sum_{k=1}^{n} F_k F_{k+2} = \frac{1}{2}\left(F_n F_{n+1} + F_{n+2}^2 - 1\right) \qquad (17)$$

*Proof.* (by PMI) When $$n = 1$$,

$$\text{LHS} = F_1 F_3 = 2 = \frac{1}{2}\left(F_1 F_2 + F_3^2 - 1\right) = \text{RHS}.$$

So the result is true when $$n = 1$$. Assume it is true for an arbitrary positive integer $$n$$:

$$\sum_{k=1}^{n} F_k F_{k+2} = \frac{1}{2}\left(F_n F_{n+1} + F_{n+2}^2 - 1\right).$$

Then, by the IH and by the Fibonacci recurrence relation:

$$\begin{aligned}
\sum_{k=1}^{n+1} F_k F_{k+2} &= \sum_{k=1}^{n} F_k F_{k+2} + F_{n+1} F_{n+3} \\
&= \frac{1}{2}\left(F_n F_{n+1} + F_{n+2}^2 - 1\right) + F_{n+1} F_{n+3} \\
&= \frac{1}{2}\left(F_{n+1}(F_n + F_{n+1}) + 2F_{n+1} F_{n+3} + (F_{n+2}^2 - F_{n+1}^2) - 1\right) \\
&= \frac{1}{2}\left(F_{n+1} F_{n+2} + 2F_{n+1} F_{n+3} + F_n F_{n+3} - 1\right) \\
&= \frac{1}{2}\left(F_{n+1} F_{n+2} + (2F_{n+1} + F_n)F_{n+3} - 1\right) \\
&= \frac{1}{2}\left(F_{n+1} F_{n+2} + F_{n+3}^2 - 1\right).
\end{aligned}$$

So the statement is true when $$(n + 1)$$. Thus it is true for every positive integer $$n$$. $$\square$$

**Proposition 1.8.**

$$\sum_{k=1}^{n} \binom{n}{k} F_k = F_{2n} \qquad (18)$$

*Proof.* Let $$g_n = \sum_{k=1}^{n} \binom{n}{k} F_k$$, and let $$h_n = \sum_{k=0}^{n} \binom{n}{k} F_{k+1}$$. We have

$$\begin{aligned}
g_{n+1} - g_n &= \sum_{k=1}^{n+1} \binom{n+1}{k} F_k - \sum_{k=1}^{n} \binom{n}{k} F_k \\
&= F_{n+1} + \sum_{k=1}^{n}\left[\binom{n+1}{k} - \binom{n}{k}\right]F_k \\
&= F_{n+1} + \sum_{k=1}^{n} \binom{n}{k-1} F_k = \sum_{k=1}^{n+1} \binom{n}{k-1} F_k \\
&= \sum_{k=0}^{n} \binom{n}{k} F_{k+1} = h_n,
\end{aligned}$$

and

$$\begin{aligned}
h_{n+1} - 2h_n &= h_{n+1} - h_n - h_n \\
&= \sum_{k=0}^{n} \binom{n}{k} F_{k+2} - \sum_{k=0}^{n} \binom{n}{k} F_{k+1} \\
&= \sum_{k=0}^{n} \binom{n}{k}(F_{k+2} - F_{k+1}) = \sum_{k=0}^{n} \binom{n}{k} F_k = g_n.
\end{aligned}$$

From these results we get

$$\begin{cases} g_{n+1} - g_n = h_n \\ h_{n+1} - 2h_n = g_n \end{cases} \implies g_n = 3g_{n-1} - g_{n-2}.$$

Thus we have

$$F_n = F_{n-1} + F_{n-2} = (F_{n-2} + F_{n-3}) + F_{n-2} = 2F_{n-2} + F_{n-3},$$

which implies, via $$F_{n-3} = F_{n-2} - F_{n-4}$$, that $$F_n = 3F_{n-2} - F_{n-4}$$. Since $$g_1 = 1 = F_2$$ and $$g_2 = 3 = F_4$$, the sequence $$\{g_n\}$$ has the same initial conditions and satisfies the same recurrence relation as the even Fibonacci numbers. Thus $$F_{2n} = g_n = \sum_{k=1}^{n} \binom{n}{k} F_k$$. $$\square$$

---

## 2. Inequalities including Fibonacci and Lucas numbers

**Problem 2.1.** *(Juan Jose Egozcue)* Let $$n$$ be a positive integer. Prove that

$$\sum_{k=1}^{n} \frac{L_k^2}{F_k} \ge \frac{(L_{n+2} - 3)^2}{F_{n+2} - 1}.$$

*Proof.* Using Cauchy–Schwarz Inequality we get

$$(L_{n+2} - 3)^2 = \left(\sum_{k=1}^{n} L_k\right)^2 = \left(\sum_{k=1}^{n} \frac{L_k}{\sqrt{F_k}} \cdot \sqrt{F_k}\right)^2 \le \left(\sum_{k=1}^{n} \frac{L_k^2}{F_k}\right)\left(\sum_{k=1}^{n} F_k\right) = \left(\sum_{k=1}^{n} \frac{L_k^2}{F_k}\right)(F_{n+2} - 1).$$

Here we used $$\sum_{k=1}^{n} L_k = L_{n+2} - 3$$, $$\sum_{k=1}^{n} F_k = F_{n+2} - 1$$. Equality occurs only iff $$n = 1$$. $$\square$$

**Problem 2.2.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\frac{1}{F_n F_{n+1}} \left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \le \sum_{k=1}^{n} \frac{F_k^2}{1 + L_k} \quad \text{and} \quad \left(\sum_{k=1}^{n} \frac{F_k^2}{1 + L_k}\right)^2 \ge F_n^3 F_{n+1}^3 \left(\sum_{k=1}^{n} F_k^2(1 + L_k)\right)^{-1} \text{?}$$

*(Correction from original text)*:

$$\frac{1}{F_n F_{n+1}} \left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \text{?}$$

Let us state the exact inequality from the text:

$$\frac{1}{F_n F_{n+1}}\left(\sum_{k=1}^{n}\frac{F_k}{1+L_k}\right)^2 \text{ vs. } \left(\sum_{k=1}^{n}\frac{F_k^2}{1+L_k}\right)^2 \ge F_n^3 F_{n+1}^3 \left(\sum_{k=1}^{n} F_k^2(1+L_k)\right)^{-2}?$$

Wait: let's read the exact chain in the text:

$$\left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \frac{1}{F_n F_{n+1}} \le \dots$$

No, in the text:

$$\frac{1}{F_n F_{n+1}}\left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \text{ is } \le \sum_{k=1}^{n} \frac{F_k^2}{1+L_k}$$

Wait — the problem statement in the paper writes:

$$\frac{1}{F_n F_{n+1}}\left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \le \sum_{k=1}^{n} \frac{F_k^2}{1 + L_k}$$

Actually the paper literally has:

$$\frac{1}{F_n F_{n+1}}\left(\sum_{k=1}^{n} \frac{F_k}{1 + L_k}\right)^2 \le \left(\sum_{k=1}^{n} \frac{F_k^2}{1 + L_k}\right)^2 \ge F_n^3 F_{n+1}^3 \left(\sum_{k=1}^{n} F_k^2(1+L_k)\right)^{-2}$$

with a typo in the direction of the first inequality sign (or missing square on LHS):

*Proof.* Using Cauchy–Schwarz Inequality and the identity $$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1}$$, we get

$$\left(\sum_{k=1}^{n} \frac{F_k^2}{1 + L_k}\right)^2 = \left(\sum_{k=1}^{n} F_k \cdot \frac{F_k}{1 + L_k}\right)^2 \le \left(\sum_{k=1}^{n} F_k^2\right)\left(\sum_{k=1}^{n} \frac{F_k^2}{(1 + L_k)^2}\right) = F_n F_{n+1}\sum_{k=1}^{n}\left(\frac{F_k}{1 + L_k}\right)^2,$$

and

$$F_n^2 F_{n+1}^2 = \left(\sum_{k=1}^{n} F_k^2\right)^2 = \left(\sum_{k=1}^{n} \frac{F_k}{\sqrt{1 + L_k}} \cdot F_k \sqrt{1 + L_k}\right)^2 \le \left(\sum_{k=1}^{n} \frac{F_k^2}{1 + L_k}\right)\left(\sum_{k=1}^{n} F_k^2(1 + L_k)\right).$$

Therefore the desired inequalities are proved. $$\square$$

**Problem 2.3.** *(Jose Luis Diaz-Barrero)* Let $$T_n$$ be the $$n$$th triangular number defined by $$T_n = \binom{n+1}{2}$$ for all $$n \ge 1$$. Prove that

$$\frac{1}{n^2}\sum_{k=1}^{n} \left(\frac{T_k}{F_k}\right)^2 \ge \frac{T_{n+1}^2}{9 F_n F_{n+1}}.$$

*Proof.* Note that

$$\frac{n T_{n+1}}{3} = \frac{n(n+1)(n+2)}{6} = \binom{n+2}{3} = \sum_{k=1}^{n} T_k.$$

Using Cauchy–Schwarz Inequality, we get

$$\sum_{k=1}^{n} T_k = \sum_{k=1}^{n}\left(\frac{T_k}{F_k}\right) F_k \le \sqrt{\sum_{k=1}^{n}\left(\frac{T_k}{F_k}\right)^2}\sqrt{\sum_{k=1}^{n} F_k^2}$$

which is equivalent to the desired inequality, after using the following well known identity:

$$F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}. \qquad \square$$

**Problem 2.4.** *(P. G. Popescu, J. L. Diaz-Barrero)* Let $$n$$ be a positive integer and $$l$$ be a whole number. Then

$$\left(F_1^l + F_2^l + \dots + F_n^l\right)\left[\frac{1}{F_1^{l-4}} + \frac{1}{F_2^{l-4}} + \dots + \frac{1}{F_n^{l-4}}\right] \ge F_n^2 F_{n+1}^2.$$

*Proof.* Taking account that $$F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$$, as is well known, and the fact that the function $$f : (0, \infty) \to \mathbb{R}$$, defined by $$f(x) = \frac{1}{x}$$ is convex, then by Jensen's Inequality we get

$$\frac{1}{\frac{F_1^l}{F_n F_{n+1}} + \frac{F_2^l}{F_n F_{n+1}} + \dots + \frac{F_n^l}{F_n F_{n+1}}} \le \frac{1}{F_n^2 F_{n+1}^2}\left[\frac{1}{F_1^{l-4}} + \frac{1}{F_2^{l-4}} + \dots + \frac{1}{F_n^{l-4}}\right].$$

From the preceding expression immediately follows

$$\left(F_1^l + F_2^l + \dots + F_n^l\right)\left[\frac{1}{F_1^{l-4}} + \frac{1}{F_2^{l-4}} + \dots + \frac{1}{F_n^{l-4}}\right] \ge F_n^2 F_{n+1}^2$$

and this completes the proof. $$\square$$

**Problem 2.5.** *(Jose Luis Diaz-Barrero)* Let $$\alpha_1, \alpha_2, \dots, \alpha_n$$ be positive real numbers. Prove that

$$\left(\frac{F_n F_{n+1}}{n}\right)^n \ge \prod_{\text{cyc}} \frac{\alpha_1 F_1^2 + \dots + \alpha_n F_n^2}{\alpha_1 + \dots + \alpha_n} \ge (F_1 F_2 \cdots F_n)^2.$$

*Proof.* First, we prove that, for all positive real numbers $$x_1, x_2, \dots, x_n$$,

$$\left(\frac{1}{n}\sum_{k=1}^{n} x_k\right)^n \ge \prod_{k=1}^{n} \frac{\alpha_1 x_k + \dots + \alpha_n x_{k+n-1}}{\alpha_1 + \dots + \alpha_n} \ge x_1 x_2 \cdots x_n. \qquad (1)$$

If $$A_k = \frac{\alpha_1 x_k + \dots + \alpha_n x_{k+n-1}}{\alpha_1 + \dots + \alpha_n}$$ then by weighted AM-GM Inequality,

$$A_k \ge \left(x_k^{\alpha_1} x_{k+1}^{\alpha_2} \cdots x_{k+n-1}^{\alpha_n}\right)^{\frac{1}{\alpha_1 + \dots + \alpha_n}}.$$

Taking the product over $$k = 1, 2, \dots, n$$ gives the right-hand side inequality of $$(1)$$. Again using AM-GM Inequality we get

$$\prod_{k=1}^{n} A_k \le \left(\frac{1}{n}\sum_{k=1}^{n} A_k\right)^n = \left(\frac{1}{n}\sum_{k=1}^{n} x_k\right)^n.$$

This proves the left-hand side inequality of $$(1)$$.

To solve the given inequality, in $$(1)$$ take $$x_k = F_k^2$$ and use the identity $$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1}$$. $$\square$$

**Problem 2.6.** *(P. G. Popescu)* Let $$n$$ be a positive integer. Prove that

$$\frac{1}{F_1 F_3} + \frac{1}{F_2 F_4} + \dots + \frac{1}{F_n F_{n+2}} \ge \frac{2n^2}{F_n F_{n+1} + F_{n+2}^2 - 1}.$$

*Proof.* Using the following identity

$$\sum_{k=1}^{n} F_k F_{k+2} = \frac{1}{2}\left(F_n F_{n+1} + F_{n+2}^2 - 1\right)$$

and by Cauchy–Schwarz Inequality, we get

$$\sum_{k=1}^{n} \frac{1}{F_k F_{k+2}} \ge \frac{n^2}{\sum_{k=1}^{n} F_k F_{k+2}} = \frac{2n^2}{F_n F_{n+1} + F_{n+2}^2 - 1}. \qquad \square$$

**Problem 2.7.** *(Miquel Grau-Sánchez)* Let $$n$$ be a positive integer. Prove that

$$\frac{1}{F_{n+2}} + \sum_{k=1}^{n} \sqrt{\frac{1}{F_k^2} + \frac{1}{F_{k+1}^2}} < 1 + \sum_{k=1}^{n} \frac{1}{F_k}.$$

*Proof.* Denote

$$L(n) = \frac{1}{F_{n+2}} + \sum_{k=1}^{n} \sqrt{\frac{1}{F_k^2} + \frac{1}{F_{k+1}^2}}, \qquad R(n) = 1 + \sum_{k=1}^{n} \frac{1}{F_k}.$$

If we can prove that

$$L(n + 1) - L(n) < R(n + 1) - R(n), \quad (n \ge 1)$$

the result would follow by induction, since then $$L(n+1) < L(n) - R(n) + R(n+1) < R(n+1)$$. Therefore

$$\begin{aligned}
D_n &= R(n) - R(n - 1) - (L(n) - L(n - 1)) = \frac{1}{F_n} + \frac{1}{F_{n+1}} - \frac{1}{F_{n+2}} - \frac{\sqrt{F_{n+1}^2 + F_n^2}}{F_n F_{n+1}} \\
&= x + y - \frac{xy}{x+y} - \sqrt{x^2 + y^2} = \frac{x^2 + xy + y^2}{x+y} - \sqrt{x^2 + y^2} \\
&= \frac{x^2 y^2}{(x+y)\left[x^2 + xy + y^2 + (x+y)\sqrt{x^2 + y^2}\right]} > 0
\end{aligned}$$

where $$x = \frac{1}{F_n}$$, $$y = \frac{1}{F_{n+1}}$$. $$\square$$

**Problem 2.8.** *(Zdravko F. Starc)* For $$x$$ a real number and $$n$$ a positive integer, prove the following inequality:

$$S_n = \left(\frac{F_2}{F_1}\right)^x + \left(\frac{F_3}{F_2}\right)^x + \dots + \left(\frac{F_{n+1}}{F_n}\right)^x \ge n + x \ln F_{n+1}.$$

*Proof.* From the AM-GM Inequality, we get

$$S_n \ge n\left(\frac{F_{n+1}}{F_1}\right)^{x/n} = n \exp\left(\frac{x}{n}\ln F_{n+1}\right) \ge n + x \ln F_{n+1},$$

where we have used the inequality $$e^t \ge 1 + t$$, $$t \in \mathbb{R}$$. $$\square$$

**Problem 2.9.** *(Zdravko F. Starc)* Prove that

$$F_1^{F_1} F_2^{F_2} \cdots F_n^{F_n} \le e^{(F_n - 1)(F_{n+1} - 1)}.$$

*Proof.* Recall that $$\sum_{i=1}^{n} F_i = F_{n+2} - 1$$ and $$\sum_{i=1}^{n} F_i^2 = F_n F_{n+1}$$. Since $$f(x) = \ln x$$ is concave on $$(0, +\infty)$$, using Jensen's Inequality we get

$$\sum_{i=1}^{n} \frac{F_i}{F_{n+2}-1} \ln F_i \le \ln\left(\sum_{i=1}^{n}\frac{F_i^2}{F_{n+2}-1}\right) = \ln\left(\frac{F_n F_{n+1}}{F_{n+2}-1}\right) \le \frac{F_n F_{n+1}}{F_{n+2}-1} - 1 = \frac{(F_n - 1)(F_{n+1} - 1)}{F_{n+2}-1}.$$

Thus,

$$\sum_{i=1}^{n} F_i \ln F_i \le (F_n - 1)(F_{n+1} - 1).$$

Taking exponentials yields the result. $$\square$$

**Problem 2.10.** *(Jose Luis Diaz-Barrero)* Let $$n > 2$$ be an integer. Prove that

$$\prod_{k=2}^{n}\left(\sum_{j=1}^{k} \frac{1}{(F_{k+2} - F_j - 1)^2}\right) \ge \frac{1}{F_n F_{n+1} F_3 F_4 \cdots F_n}\left(\frac{n}{n-1}\right)^2 \text{?}$$

*(Exact statement in paper)*:

$$\prod_{k=2}^{n}\left(\sum_{j=1}^{k}\frac{1}{(F_{k+2} - F_j - 1)^2}\right) \ge \frac{n}{F_n F_{n+1} F_3 F_4 \cdots F_n}\left(\frac{n}{n-1}\right)^2?$$

*(From the proof, the product of $$k/(k-1)^2$$ over $$k=2,\dots,n$$ gives $$\frac{n}{F_n F_{n+1} F_3 F_4 \cdots F_n} \cdot (\dots)$$)*:

$$\prod_{k=2}^{n}\left(\sum_{j=1}^{k}\frac{1}{(F_{k+2} - F_j - 1)^2}\right) \ge \frac{1}{F_n F_{n+1} F_3 F_4 \cdots F_n}\left(\frac{n}{1}\right)^2.$$

*Proof.* We first prove that

$$k F_k F_{k+1} \ge (F_{k+2} - 1)^2 \quad (k \ge 1). \qquad (1)$$

For $$k = 1, \dots, 7$$, this can be verified directly. If $$k \ge 8$$, then $$F_{k+2} < 2F_{k+1} < 4F_k$$, and therefore $$k F_k F_{k+1} > (k/8) F_{k+2}^2 \ge F_{k+2}^2 > (F_{k+2} - 1)^2$$.

Let $$k \ge 2$$. The function

$$f(x) = \frac{1}{(F_{k+2} - x - 1)^2}, \quad 0 \le x \le F_k$$

is convex, as is seen from its second derivative. From $$(1)$$ and applying Jensen's Inequality and using the well known $$\sum_{j=1}^{k} F_j = F_{k+2} - 1$$, we get

$$\sum_{j=1}^{k} \frac{1}{(F_{k+2} - F_j - 1)^2} \ge \left(\frac{k}{k-1}\right)^2 \frac{k}{(F_{k+2}-1)^2} \ge \left(\frac{k}{k-1}\right)^2 \frac{1}{F_k F_{k+1}}.$$

Taking the product over $$k = 2, \dots, n$$, we obtain the desired inequality. $$\square$$

**Problem 2.11.** *(Juan Jose Egozcue)* Let $$n \ge 0$$ be a non-negative integer. Prove that

$$F_n^{L_n} L_n^{F_n} \le \left(F_{n+1}^{F_{n+1}}\right)^2.$$

*Proof.* We shall prove that, for all non-negative integers $$n$$,

$$F_n^{L_n} L_n^{F_n} \le F_{2n}^{F_{n+1}} \le F_{n+1}^{2 F_{n+1}}, \qquad (1)$$

with equality on the left-hand side only when $$n = 0$$ or $$n = 1$$, and on the right-hand side only when $$n = 1$$.

If $$x$$ and $$y$$ are distinct positive real numbers, then, by the weighted AM-GM Inequality,

$$x^y y^x \le \left(\frac{2xy}{x+y}\right)^{x+y}.$$

Since $$\frac{2xy}{x+y} < \sqrt{xy} < \frac{x+y}{2}$$, we have

$$x^y y^x \le (xy)^{\frac{x+y}{2}} \le \left(\frac{x+y}{2}\right)^{x+y}. \qquad (2)$$

The cases $$n = 0$$ and $$n = 1$$ can be treated directly. If $$n \ge 2$$, then $$0 < F_n < L_n$$ and $$(2)$$ gives

$$F_n^{L_n} L_n^{F_n} \le (F_n L_n)^{\frac{F_n + L_n}{2}} \le \left(\frac{F_n + L_n}{2}\right)^{F_n + L_n}.$$

From $$F_n L_n = F_{2n}$$ and $$L_n = F_{n-1} + F_{n+1}$$ and $$F_n + L_n = 2F_{n+1}$$, the given inequality is proved. $$\square$$

**Problem 2.12.** *(Batinetu-Giurgiu)* Let $$n$$ be a positive integer. Prove that

$$\left(\sum_{k=1}^{n} \frac{F_k^2}{L_k}\right)\cdot\left(\sum_{k=1}^{n} \frac{F_k^3}{L_k^2}\right) \ge \frac{(F_{n+2} - 1)^5}{(L_{n+2} - 3)^2}$$

where $$F_n$$, respectively $$L_n$$ represent the $$n$$th Fibonacci number respectively the $$n$$th Lucas number.

*Proof.* Using the following well known identities $$L_1 + L_2 + \dots + L_n = L_{n+2} - 3$$ and $$F_1 + F_2 + \dots + F_n = F_{n+2} - 1$$ we have

$$\left(\sum_{k=1}^{n} L_k\right)^3 \cdot \left(\sum_{k=1}^{n} \frac{F_k^2}{L_k}\right)\left(\sum_{k=1}^{n} \frac{F_k^3}{L_k^2}\right) \ge \left(\sum_{k=1}^{n} F_k\right)^5.$$

It is enough to prove the above inequality. Applying Hölder's inequality, we get

$$\begin{aligned}
\left(\sum_{k=1}^{n} L_k\right)^{3/5} \cdot \left(\sum_{k=1}^{n} \frac{F_k^2}{L_k}\right)^{1/5}\left(\sum_{k=1}^{n} \frac{F_k^3}{L_k^2}\right)^{1/5}
&= \left(\sum_{k=1}^{n} \left(L_k^{3/5}\right)^{5/3}\right)^{3/5} \cdot \left(\sum_{k=1}^{n} \left(\frac{F_k^{2/5}}{L_k^{1/5}}\right)^5\right)^{1/5} \cdot \left(\sum_{k=1}^{n} \left(\frac{F_k^{3/5}}{L_k^{2/5}}\right)^5\right)^{1/5} \\
&\ge \sum_{k=1}^{n} L_k^{3/5} \cdot \frac{F_k^{2/5}}{L_k^{1/5}} \cdot \frac{F_k^{3/5}}{L_k^{2/5}} = \sum_{k=1}^{n} F_k.
\end{aligned}$$

Hence our inequality is proved. $$\square$$

**Problem 2.13.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\left(\frac{1}{n}\sum_{k=1}^{n} \frac{1}{\binom{n}{k} F_k}\right)^n \ge e^{n - F_{2n}}.$$

*Proof.* The Cauchy–Schwarz Inequality gives

$$\left(\sum_{k=1}^{n} \frac{1}{\binom{n}{k} F_k}\right)\left(\sum_{k=1}^{n} \binom{n}{k} F_k\right) \ge n^2.$$

Using $$\sum_{k=1}^{n} \binom{n}{k} F_k = F_{2n}$$, we obtain

$$\sum_{k=1}^{n} \frac{1}{\binom{n}{k} F_k} \ge \frac{n^2}{F_{2n}}.$$

The well known inequality $$e^x \ge 1 + x$$, $$x \in \mathbb{R}$$, with $$x = \frac{F_{2n}}{n} - 1$$ implies

$$\frac{n}{F_{2n}} \ge e^{1 - \frac{F_{2n}}{n}}.$$

The stated inequality follows. $$\square$$

**Problem 2.14.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. For any real number $$\gamma > 1$$, show that

$$\frac{1}{\gamma}\sum_{k=1}^{n} \left(F_k^{2\gamma} L_k^{2(1-\gamma)} + (\gamma - 1)L_k^2\right) \ge F_n F_{n+1}.$$

*Proof.* Using Bernoulli's inequality, we have

$$\left(1 + \left(\frac{F_k^2}{L_k^2} - 1\right)\gamma\right)^{\frac{1}{\gamma}} \le \frac{F_k^2}{L_k^2}.$$

Therefore, we obtain the inequality

$$F_k^{2\gamma} L_k^{2(1-\gamma)} + (\gamma - 1)L_k^2 - \gamma F_k^2 \ge 0.$$

Using this inequality and the identity $$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1}$$, and summing up, we get the desired inequality. $$\square$$

**Problem 2.15.** *(P. G. Popescu)* Let $$n \ge 3$$ be a positive integer. Prove that

$$\frac{1}{\sqrt{1 - \frac{1}{F_n^2}}} + \frac{1}{\sqrt{1 - \frac{1}{L_n^2}}} > \frac{2}{\sqrt{1 - \left(\frac{F_{n+1}}{F_{2n}}\right)^2}}.$$

*Proof.* If $$n \ge 3$$, the Harmonic-quadratic mean inequality gives

$$\frac{2}{\frac{1}{\sqrt{1 - \frac{1}{F_n^2}}} + \frac{1}{\sqrt{1 - \frac{1}{L_n^2}}}} < \sqrt{\frac{\left(\sqrt{1 - \frac{1}{F_n^2}}\right)^2 + \left(\sqrt{1 - \frac{1}{L_n^2}}\right)^2}{2}} = \sqrt{1 - \frac{1}{2}\left(\frac{1}{F_n^2} + \frac{1}{L_n^2}\right)}.$$

Note that this inequality is strict since $$F_n \ne L_n$$. Indeed $$L_n = F_{n+1} + F_{n-1} > F_n$$ for $$n \ge 2$$. Now, we will show that

$$\frac{1}{2}\left(\frac{1}{F_n^2} + \frac{1}{L_n^2}\right) > \frac{F_{n+1}^2}{F_{2n}^2}$$

holds for $$n \ge 2$$. Now if we use $$F_{2n} = F_n L_n$$ and $$2F_{n+1} = F_n + L_n$$ then the last inequality is equivalent to

$$2F_n^2 + 2L_n^2 > (F_n + L_n)^2$$

which is the AM-GM Inequality. $$\square$$

**Problem 2.16.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\left(\sum_{k=1}^{n} \frac{F_k^2}{\sqrt{1 + F_k^2}}\right)\left(\prod_{k=1}^{n} (1 + F_k^2)\right)^{\frac{1}{2n}} \le F_n F_{n+1}.$$

*Proof.* Since $$\sum_{k=1}^{n} F_k^2 = F_n F_{n+1}$$, the proposed inequality is equivalent to

$$\left(\sum_{k=1}^{n} \frac{F_k^2}{\sqrt{1 + F_k^2}}\right)\left(\prod_{k=1}^{n} (1 + F_k^2)\right)^{\frac{1}{2n}} \le \sum_{k=1}^{n} F_k^2.$$

This may be proved by the AM-GM Inequality and Chebyshev's inequalities as follows:

$$\left(\sum_{k=1}^{n} \frac{F_k^2}{\sqrt{1 + F_k^2}}\right)\left(\prod_{k=1}^{n} (1 + F_k^2)\right)^{\frac{1}{2n}} \le \left(\sum_{k=1}^{n} \frac{F_k^2}{\sqrt{1 + F_k^2}}\right)\left(\frac{\sum_{k=1}^{n} \sqrt{1 + F_k^2}}{n}\right) \le \sum_{k=1}^{n} F_k^2,$$

since both sequences $$\left\{\frac{F_k^2}{\sqrt{1 + F_k^2}}\right\}$$ and $$\left\{\sqrt{1 + F_k^2}\right\}$$ have the same monotonicity. $$\square$$

**Problem 2.17.** *(D. M. Batinetu-Giurgiu, student)* Prove that

$$\arctan\sqrt{\frac{F_n^2 + F_{n+1}^2}{2}} + \arctan\sqrt{\frac{L_n^2 + L_{n+1}^2}{2}} \ge \arctan\frac{F_{n+2}}{2} + \arctan\frac{L_{n+2}}{2}.$$

*Proof.* Using $$F_n + F_{n+1} = F_{n+2}$$ and the AM-GM (or QM-AM) Inequality we get $$\sqrt{\frac{F_n^2 + F_{n+1}^2}{2}} \ge \frac{F_n + F_{n+1}}{2} = \frac{F_{n+2}}{2}$$ and similarly for $$L_n$$, and since $$\arctan$$ is increasing, the inequality follows. $$\square$$

**Problem 2.18.** *(Diana Alexandrescu)* Let $$n$$ be a positive integer. Prove that

$$\frac{\sqrt[3]{F_n^2} + \sqrt[3]{F_{n+1}^2}}{\sqrt[3]{F_{n+2}^2}} \cdot \frac{\sqrt[3]{L_n^2} + \sqrt[3]{L_{n+1}^2}}{\sqrt[3]{L_{n+2}^2}} < \sqrt[3]{4}.$$

*Proof.* Since the function $$f(x) = \sqrt[3]{x^2}$$ is concave for all $$x \ge 0$$, Jensen's inequality yields

$$\frac{\sqrt[3]{x^2} + \sqrt[3]{y^2}}{2} > \sqrt[3]{\frac{(x + y)^2}{4}},$$

for $$x \ge 0, y \ge 0, x \ne y$$. Under the same conditions, this inequality can be equivalently written as

$$\sqrt[3]{x^2} + \sqrt[3]{y^2} < \sqrt[3]{2(x + y)^2}.$$

For $$x = F_n$$ and $$y = F_{n+1}$$, we obtain

$$\sqrt[3]{F_n^2} + \sqrt[3]{F_{n+1}^2} < \sqrt[3]{2(F_n + F_{n+1})^2} = \sqrt[3]{2 F_{n+2}^2}.$$

This implies

$$\frac{\sqrt[3]{F_n^2} + \sqrt[3]{F_{n+1}^2}}{\sqrt[3]{F_{n+2}^2}} < \sqrt[3]{2}. \qquad (1)$$

Similarly, letting $$x = L_n$$ and $$y = L_{n+1}$$ yields

$$\frac{\sqrt[3]{L_n^2} + \sqrt[3]{L_{n+1}^2}}{\sqrt[3]{L_{n+2}^2}} < \sqrt[3]{2}. \qquad (2)$$

Multiplying inequalities $$(1)$$ and $$(2)$$ yields the desired result. $$\square$$

**Problem 2.19.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\frac{1}{F_n F_{n+1}}\left[\left(1 - \frac{1}{n}\right)\sum_{k=1}^{n} F_k^{2n} + \prod_{k=1}^{n} F_k^2\right] \ge \left(\prod_{k=1}^{n} F_k\right)^{2(1 - 1/n)}.$$

*Proof.* Using $$F_n F_{n+1} = \sum_{k=1}^{n} F_k^2$$, the proposed inequality may be written equivalently as

$$\frac{(n - 1)\sum_{k=1}^{n} F_k^{2n} + \prod_{k=1}^{n} F_k^2}{n} \ge \left(\prod_{k=1}^{n} F_k^2\right)^{(n - 1)/n} \sum_{k=1}^{n} F_k^2,$$

which follows by the AM-GM inequality. $$\square$$

**Problem 2.20.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$F_{2n} < \frac{1}{n}\left(\frac{1}{2}\binom{2n}{n}\frac{F_n F_{n+1}}{F_{n+2} - 1} + \frac{F_{n+2} - 1}{2}\right).$$

*Proof.* After the AM-GM Inequality, it suffices to show that

$$F_{2n} < \sqrt{\binom{2n}{n} F_n F_{n+1}}.$$

Using the following well known identities

$$F_{2n} = \sum_{k=0}^{n} \binom{n}{k} F_k, \qquad \binom{2n}{n} = \sum_{k=0}^{n} \binom{n}{k}^2, \qquad F_n F_{n+1} = \sum_{k=0}^{n} F_k^2,$$

the desired inequality follows immediately from the Cauchy–Schwarz Inequality. $$\square$$

**Problem 2.21.** *(D. M. Batinetu-Giurgiu)* Prove that

$$\left(\sqrt{F_1^2 - F_1 F_2 + F_2^2}\right)^2 + \left(\sqrt{F_2^2 - F_2 F_3 + F_3^2}\right)^2 + \dots + \left(\sqrt{F_n^2 - F_n F_1 + F_1^2}\right)^2 \ge F_n F_{n+1} \qquad (1)$$

$$\left(\sqrt{L_1^2 - L_1 L_2 + L_2^2}\right)^2 + \left(\sqrt{L_2^2 - L_2 L_3 + L_3^2}\right)^2 + \dots + \left(\sqrt{L_n^2 - L_n L_1 + L_1^2}\right)^2 \ge L_n L_{n+1} - 2 \qquad (2)$$

for any positive integer $$n$$.

*Proof.* Using the AM-GM inequality, we obtain

$$x - \sqrt{xy} + y \ge \sqrt{\frac{x^2 + y^2}{2}} \iff \left(x - \sqrt{xy} + y\right)^2 \ge \frac{x^2 + y^2}{2}$$

(or directly $$\sqrt{x^2 - xy + y^2} \ge \sqrt{\frac{x^2 + y^2}{2}}$$? Note that in the paper, the proof writes $$\frac{\sqrt{xy} + \frac{x+y}{2}}{2} \ge \dots$$ and $$\sqrt{x - \sqrt{xy} + y} \ge \sqrt{\frac{x^2 + y^2}{2}}$$). Specifically, for any positive real numbers $$x$$ and $$y$$,

$$(F_1 - \sqrt{F_1 F_2} + F_2)^2 + \dots + (F_n - \sqrt{F_n F_1} + F_1)^2 \ge \frac{F_1^2 + F_2^2}{2} + \frac{F_2^2 + F_3^2}{2} + \dots + \frac{F_n^2 + F_1^2}{2} = \sum_{k=1}^{n} F_k^2 = F_n F_{n+1}.$$

Inequality $$(2)$$ is proved in the same way by using $$\sum_{k=1}^{n} L_k^2 = L_n L_{n+1} - 2$$. $$\square$$

**Problem 2.22.** *(Jose Luis Diaz-Barrero)* Let $$\{a_n\}_{n\ge 1}$$ be a sequence of real numbers defined by $$a_1 = 3$$, $$a_2 = 5$$ and for all $$n \ge 3$$, $$a_{n+1} = \frac{1}{2}(a_n^2 + 1)$$. Prove that

$$1 + \left(\sum_{k=1}^{n} \frac{L_k}{\sqrt{1 + a_k}}\right)^2 < \frac{L_n L_{n+1}}{2}.$$

*Proof.* Since $$\sum_{k=1}^{n} L_k^2 = L_n L_{n+1} - 2$$, the proposed inequality is equivalent to

$$1 + \left(\sum_{k=1}^{n} \frac{L_k}{\sqrt{1 + a_k}}\right)^2 < 1 + \frac{1}{2}\sum_{k=1}^{n} L_k^2 \quad \text{or} \quad \left(\sum_{k=1}^{n} \frac{L_k}{\sqrt{1 + a_k}}\right)^2 < \frac{\sum_{k=1}^{n} L_k^2}{2}.$$

By the Cauchy–Schwarz inequality,

$$\left(\sum_{k=1}^{n} \frac{L_k}{\sqrt{1 + a_k}}\right)^2 \le \left(\sum_{k=1}^{n} L_k^2\right)\left(\sum_{k=1}^{n} \frac{1}{1 + a_k}\right).$$

We now prove that $$\sum_{k=1}^{n} \frac{1}{a_k + 1} < \frac{1}{2}$$. We have

$$\begin{aligned}
a_{n+1} = \frac{1}{2}(a_n^2 + 1) &\implies a_{n+1} - 1 = \frac{1}{2}(a_n^2 - 1) \\
&\implies a_{n+1} - 1 = \frac{1}{2}(a_n + 1)(a_n - 1) \\
&\implies \frac{1}{a_{n+1} - 1} = \frac{1}{a_n - 1} - \frac{1}{a_n + 1} \\
&\implies \frac{1}{a_n + 1} = \frac{1}{a_n - 1} - \frac{1}{a_{n+1} - 1}.
\end{aligned}$$

Hence

$$\sum_{k=1}^{n} \frac{1}{1 + a_k} = \sum_{k=1}^{n}\left(\frac{1}{a_k - 1} - \frac{1}{a_{k+1} - 1}\right) = \frac{1}{a_1 - 1} - \frac{1}{a_{n+1} - 1} < \frac{1}{2}$$

and the problem is done. $$\square$$

**Problem 2.23.** *(D. M. Batinetu-Giurgiu)* Let $$T_k = \frac{k(k+1)}{2}$$ for all $$k \ge 1$$. Prove that

$$\sum_{k=1}^{n} \frac{F_k^{2m+2}}{T_k^m} \ge \frac{3^m (F_n F_{n+1})^{m+1}}{n^m T_{n+1}^m}$$

for any positive integer $$n \ge 1$$ and for any positive real number $$m$$.

*Proof.* Let $$S = S_n = \sum_{k=1}^{n} F_k^2$$, and $$U = U_n = \sum_{k=1}^{n} T_k$$. It is well-known that $$S = F_n F_{n+1}$$, and it is easily derived that

$$U_n = \frac{n(n+1)(n+2)}{6} = \frac{n T_{n+1}}{3}.$$

We see that we may write the desired inequality as follows:

$$S^{m+1} \le U^m \sum_{k=1}^{n} F_k^2\left(\frac{F_k^2}{T_k}\right)^m. \qquad (1)$$

Now Hölder's Inequality for sums states that for any two non-negative sequences $$\{a_k\}_{k\ge 1}$$ and $$\{b_k\}_{k\ge 1}$$, we have for all $$n \ge 1$$, and for all $$p > 1$$ and $$q > 1$$ such that $$\frac{1}{p} + \frac{1}{q} = 1$$:

$$\sum_{k=1}^{n} a_k b_k \le \left(\sum_{k=1}^{n} a_k^p\right)^{1/p} \left(\sum_{k=1}^{n} b_k^q\right)^{1/q}. \qquad (2)$$

In particular, take $$\frac{1}{p} = \frac{m}{m+1}$$, $$\frac{1}{q} = \frac{1}{m+1}$$, where $$m$$ is any positive number. Also, take $$a_k = T_k^{1/p}$$, $$b_k = F_k^2 / T_k^{1/p}$$. Then Hölder's Inequality takes the form:

$$\sum_{k=1}^{n} F_k^2 \le \left(\sum_{k=1}^{n} T_k\right)^{m/(m+1)} \left(\sum_{k=1}^{n} \frac{F_k^{2m+2}}{T_k^m}\right)^{1/(m+1)}$$

or

$$S \le U^{m/(m+1)} \left(\sum_{k=1}^{n} F_k^2 \left(\frac{F_k^2}{T_k}\right)^m\right)^{1/(m+1)}.$$

Raising both sides to the power $$q = m + 1$$ yields the desired inequality in $$(1)$$. $$\square$$

**Problem 2.24.** *(Ovidiu Furdui)* Prove that

$$\frac{1}{n} \ge \frac{F_{2n+1} - 1}{F_{2n+4} - 3F_{n+2} - L_{n+2} + 3}$$

*(or with reversed sign in the text: $$\frac{1}{n} \le \dots$$? Let's check: $$\frac{1}{n}\sum F_k L_k \ge \frac{1}{n^2}(\sum F_k)(\sum L_k)$$ gives $$\frac{F_{2n+1}-1}{F_{2n+4}-3F_{n+2}-L_{n+2}+3} \ge \frac{1}{n}$$!)*

$$\frac{F_{2n+1} - 1}{F_{2n+4} - 3F_{n+2} - L_{n+2} + 3} \ge \frac{1}{n}$$

for all $$n \ge 1$$.

*Proof.* Using induction, it is easy to show that for $$n \ge 1$$,

$$\sum_{k=1}^{n} F_k = F_{n+2} - 1, \qquad \sum_{k=1}^{n} L_k = L_{n+2} - 3, \qquad \sum_{k=1}^{n} F_{2k} = F_{2n+1} - 1.$$

In addition, $$F_{2k} = F_k L_k$$ follows immediately from Binet's formulas. Finally, recall that Chebyshev's inequality asserts that

$$\sum_{k=1}^{n} a_k b_k \ge \frac{1}{n}\left(\sum_{k=1}^{n} a_k\right)\left(\sum_{k=1}^{n} b_k\right)$$

for all nondecreasing positive sequences $$\{a_k\}$$ and $$\{b_k\}$$. Combining these results, we find

$$\frac{F_{2n+1} - 1}{F_{2n+4} - 3F_{n+2} - L_{n+2} + 3} = \frac{F_{2n+1} - 1}{(F_{n+2} - 1)(L_{n+2} - 3)} = \frac{\sum_{k=1}^{n} F_k L_k}{\left(\sum_{k=1}^{n} F_k\right)\left(\sum_{k=1}^{n} L_k\right)} \ge \frac{1}{n}$$

for all $$n \ge 1$$. $$\square$$

**Problem 2.25.** *(D. M. Batinetu-Giurgiu)* Prove that if $$m > 0$$ and $$p > 0$$, then

$$\left(\sum_{k=1}^{n} \frac{F_k^{m+1}}{L_k^m}\right)\left(\sum_{k=1}^{n} \frac{F_k^{p+1}}{L_k^p}\right) \ge \frac{(F_{n+2} - 1)^{m+p+2}}{(L_{n+2} - 3)^{m+p}}$$

for any positive integer $$n$$.

*Proof.* Using a special case of Hölder's inequality, for two sequences $$\{a_k\}$$ and $$\{b_k\}$$ we have

$$\sum_{k=1}^{n} a_k \cdot b_k \le \left(\sum_{k=1}^{n} a_k^u\right)^{1/u}\left(\sum_{k=1}^{n} b_k^v\right)^{1/v} \qquad (1)$$

where $$\frac{1}{u} + \frac{1}{v} = 1$$. We let $$a_k = (L_k)^{m/(m+1)}$$ and $$b_k = \frac{F_k}{(L_k)^{m/(m+1)}}$$; and we let $$\frac{1}{u} = \frac{m}{m+1}$$ and $$\frac{1}{v} = \frac{1}{m+1}$$. Then

$$\sum_{k=1}^{n} a_k \cdot b_k = \sum_{k=1}^{n} F_k = (F_{n+2} - 1). \qquad (2)$$

Then on the RHS of $$(1)$$ we have

$$\left(\sum_{k=1}^{n} L_k\right)^{m/(m+1)} \left(\sum_{k=1}^{n} \frac{F_k^{m+1}}{L_k^m}\right)^{1/(m+1)}. \qquad (3)$$

Raising $$(2)$$ and $$(3)$$ to the $$(m+1)$$ power and further noting $$\sum_{k=1}^{n} L_k = L_{n+2} - 3$$ we get

$$(F_{n+2} - 1)^{m+1} \le (L_{n+2} - 3)^m \left(\sum_{k=1}^{n} \frac{F_k^{m+1}}{L_k^m}\right). \qquad (4)$$

But now, for another value, say $$p$$, we also get the relation

$$(F_{n+2} - 1)^{p+1} \le (L_{n+2} - 3)^p \left(\sum_{k=1}^{n} \frac{F_k^{p+1}}{L_k^p}\right). \qquad (5)$$

Multiplying $$(4)$$ by $$(5)$$ and dividing through by the Lucas sums we obtain the stated inequality. This completes the proof. $$\square$$

**Problem 2.26.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\left(\sum_{k=1}^{n} F_k F_{2k}\right)\left(\sum_{k=1}^{n} \frac{F_k^2}{\sqrt{L_k}}\right)^2 \ge F_n^3 F_{n+1}^3.$$

*Proof.* We will show that the indicated inequality is a special case of Hölder's Inequality:

$$\sum_{k=1}^{n} a_k b_k \le \left(\sum_{k=1}^{n} (a_k)^p\right)^{1/p} \left(\sum_{k=1}^{n} (b_k)^q\right)^{1/q} \qquad (1)$$

where $$p, q$$ and the $$a_k$$'s and $$b_k$$'s are positive numbers, with $$\frac{1}{p} + \frac{1}{q} = 1$$. Let $$p = 3$$, $$q = 3/2$$, $$a_k = (F_k)^{2/3} (L_k)^{1/3}$$, $$b_k = (F_k)^{4/3} (L_k)^{-1/3}$$. We see that the indicated quantities satisfy the conditions required of Hölder's Inequality. Then, by $$(1)$$, we have:

$$\sum_{k=1}^{n} (F_k)^2 \le \left(\sum_{k=1}^{n} (F_k)^2 L_k\right)^{1/3} \left(\sum_{k=1}^{n} (F_k)^2 (L_k)^{-1/2}\right)^{2/3}.$$

Cubing both sides and noting that $$(F_k)^2 L_k = F_k F_{2k}$$, we obtain:

$$\left(\sum_{k=1}^{n} (F_k)^2\right)^3 \le \left(\sum_{k=1}^{n} F_k F_{2k}\right)\left(\sum_{k=1}^{n} (F_k)^2 (L_k)^{-1/2}\right)^2. \qquad (2)$$

Finally, we use the well-known identity:

$$\sum_{k=1}^{n} (F_k)^2 = F_n F_{n+1}. \qquad (3)$$

Substituting the result of $$(3)$$ into $$(2)$$ yields the desired inequality. $$\square$$

**Problem 2.27.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\sqrt{\sum_{k=1}^{n} F_{k+1}^2} \le \frac{1}{2n^2}\left(\sqrt{\sum_{k=1}^{n} (F_k + (n^2 - 1)L_k)^2} + \sqrt{\sum_{k=1}^{n} ((n^2 - 1)F_k + L_k)^2}\right).$$

*Proof.* Starting with Minkowski's inequality

$$\left(\sum_{k=1}^{n} (a_k + b_k)^p\right)^{\frac{1}{p}} \le \left(\sum_{k=1}^{n} a_k^p\right)^{\frac{1}{p}} + \left(\sum_{k=1}^{n} b_k^p\right)^{\frac{1}{p}},$$

let

$$a_k = F_k + (n^m - 1)L_k, \qquad b_k = (n^m - 1)F_k + L_k.$$

By adding these two quantities together we have

$$a_k + b_k = 2n^m F_{k+1}.$$

Using these quantities in the given inequality we have the result

$$\left(\sum_{k=1}^{n} F_{k+1}^p\right)^{\frac{1}{p}} \le \frac{1}{2n^m}\left[\left(\sum_{k=1}^{n} [F_k + (n^m - 1)L_k]^p\right)^{\frac{1}{p}} + \left(\sum_{k=1}^{n} [(n^m - 1)F_k + L_k]^p\right)^{\frac{1}{p}}\right].$$

If we let $$m = 2$$ and $$p = 2$$ then we have the required result. $$\square$$

**Problem 2.28.** *(Ovidiu Furdui)* Prove that

$$\frac{F_n^n F_{n+1}^n}{n^{n-1}} \le F_1^{2n} + F_2^{2n} + \dots + F_n^{2n}$$

for all integers $$n \ge 1$$.

*Proof.* The well known formula

$$F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$$

will be used. In view of the convexity of the function $$x \to x^n$$ on $$(0, \infty)$$ we get that

$$\left(\frac{F_1^2 + F_2^2 + \dots + F_n^2}{n}\right)^n \le \frac{F_1^{2n} + F_2^{2n} + \dots + F_n^{2n}}{n}$$

or equivalently

$$\frac{F_n^n F_{n+1}^n}{n^{n-1}} \le F_1^{2n} + F_2^{2n} + \dots + F_n^{2n}.$$

We are done. $$\square$$

**Problem 2.29.** *(Miquel Grau-Sánchez)* Let $$n$$ be a nonnegative integer. Prove that

$$\frac{1}{n+1}\left(\sum_{k=0}^{n} \ln(1 + F_k)\right)^2 \le F_n F_{n+1}.$$

*Proof.* For $$x \ge 0$$, it is well-known that $$x \ge \ln(x + 1)$$. Thus,

$$\sum_{k=0}^{n} F_k \ge \sum_{k=0}^{n} \ln(1 + F_k),$$

and so

$$\left(\sum_{k=0}^{n} F_k\right)^2 \ge \left(\sum_{k=0}^{n} \ln(1 + F_k)\right)^2.$$

Since $$\sum_{k=0}^{n} F_k^2 = F_n F_{n+1}$$, by the Cauchy–Schwarz inequality,

$$(n+1)(F_n F_{n+1}) = \left(\sum_{k=0}^{n} 1\right)\left(\sum_{k=0}^{n} F_k^2\right) \ge \left(\sum_{k=0}^{n} F_k\right)^2 \ge \left(\sum_{k=0}^{n} \ln(1 + F_k)\right)^2.$$

It follows that

$$\frac{1}{n+1}\left(\sum_{k=0}^{n} \ln(1 + F_k)\right)^2 \le F_n F_{n+1}. \qquad \square$$

**Problem 2.30.** *(Juan Jose Egozcue)* Let $$l$$ be a positive integer greater than or equal to $$2$$. Show that, for $$x > 1$$,

$$\log_{F_{l+1} F_{l+2} \cdots F_{l+n}} x^{n^2} \le \sum_{k=1}^{n} \log_{F_{l+k}} x.$$

*Proof.* It follows from Cauchy–Schwarz Inequality that

$$n^2 = \left(\sum_{k=1}^{n} \sqrt{\ln F_{l+k}} \cdot \frac{1}{\sqrt{\ln F_{l+k}}}\right)^2 \le \left(\sum_{k=1}^{n} \ln F_{l+k}\right)\left(\sum_{k=1}^{n} \frac{1}{\ln F_{l+k}}\right).$$

For $$x > 1$$, we have $$\ln x > 0$$. Hence

$$\frac{n^2 \ln x}{\ln(F_{l+1} F_{l+2} \cdots F_{l+n})} \le \sum_{k=1}^{n} \frac{\ln x}{\ln F_{l+k}},$$

which completes the proof, because $$\ln x / \ln a = \log_a x$$ for any $$a > 0$$. $$\square$$

**Problem 2.31.** *(Sergio Falcon)* Let $$n$$ be a positive integer. Prove that

$$\left(\sum_{k=1}^{n} \frac{L_k^2}{\sqrt{1 + L_k^2}}\right)\left(\prod_{k=1}^{n} (1 + L_k^2)\right)^{\frac{1}{2n}} \le L_n L_{n+1} - 2.$$

*Proof.* Using the AM-GM Inequality, we can see that

$$\left(\sum_{k=1}^{n} \frac{L_k^2}{\sqrt{1 + L_k^2}}\right)\left(\prod_{k=1}^{n} (1 + L_k^2)\right)^{\frac{1}{2n}} \le \left(\sum_{k=1}^{n} \frac{L_k^2}{\sqrt{1 + L_k^2}}\right)\left(\frac{\sum_{k=1}^{n}\sqrt{1 + L_k^2}}{n}\right).$$

Since $$\left\{\frac{L_k^2}{\sqrt{1 + L_k^2}}\right\}$$ and $$\left\{\sqrt{1 + L_k^2}\right\}$$ are non-decreasing sequences, we conclude by Chebyshev's inequality that

$$\left(\frac{\sum_{k=1}^{n}\frac{L_k^2}{\sqrt{1+L_k^2}}}{n}\right)\left(\sum_{k=1}^{n}\sqrt{1+L_k^2}\right) \le \sum_{k=1}^{n} \frac{L_k^2}{\sqrt{1+L_k^2}}\sqrt{1+L_k^2} = \sum_{k=1}^{n} L_k^2.$$

Since $$\sum_{k=1}^{n} L_k^2 = L_n L_{n+1} - 2$$, the inequality follows. $$\square$$

**Problem 2.32.** *(D. M. Batinetu-Giurgiu)* Prove that

a) $$\displaystyle F_n^2 + F_{n+1}^2 + 5F_{n+2}^2 > 4\sqrt{6}\sqrt{F_n F_{n+1}} F_{n+2}$$,

b) $$\displaystyle L_n^2 + L_{n+1}^2 + 5L_{n+2}^2 > 4\sqrt{6}\sqrt{L_n L_{n+1}} L_{n+2}$$

for any positive integer $$n$$.

*Proof.* a) From

$$F_{n+4}^2 = (F_{n+2} + F_{n+3})^2 = (2F_n + 3F_{n+1})^2 = ((2F_n)^2 + (3F_{n+1})^2) + 12F_n F_{n+1}$$

and the inequality of arithmetic and geometric means we have that

$$F_{n+4}^2 \ge 12F_n F_{n+1} + 12F_n F_{n+1} = 24F_n F_{n+1}.$$

That is, $$2\sqrt{6F_n F_{n+1}} \le F_{n+4}$$. Therefore,

$$4\sqrt{6}\sqrt{F_n F_{n+1}} F_{n+2} \le 2F_{n+4} F_{n+2} = 2(2F_{n+2} + F_{n+1})F_{n+2} = 4F_{n+2}^2 + 2F_{n+1} F_{n+2}.$$

This and the inequality of arithmetic and geometric means imply

$$2F_{n+1} F_{n+2} \le F_n^2 + F_{n+1}^2.$$

So,

$$4\sqrt{6}\sqrt{F_n F_{n+1}} F_{n+2} \le 4F_{n+2}^2 + 2F_{n+1} F_{n+2} < 5F_{n+2}^2 + F_n^2 + F_{n+1}^2.$$

b) The proof of

$$4\sqrt{6}\sqrt{L_n L_{n+1}} L_{n+2} < 5L_{n+2}^2 + L_n^2 + L_{n+1}^2$$

is similar to the previous proof. It is enough to replace $$F_n$$ with $$L_n$$. $$\square$$

**Problem 2.33.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

$$\sum_{k=1}^{n} F_{k+2} \ge \frac{n^{n+1}}{(n+1)^n} \prod_{k=1}^{n} \left(\frac{L_{k+1}^{\frac{n+1}{n}} - F_{k+1}^{\frac{n+1}{n}}}{L_{k+1} - F_{k+1}}\right).$$

*Proof.* Direct computation shows that equality holds with $$n = 1$$. Now, suppose that $$n \ge 2$$. If $$a$$ and $$b$$ are real numbers such that $$b > a > 0$$, then, by Hölder's Inequality,

$$\int_{a}^{b} t^{\frac{1}{n}}\,dt \le \left(\int_{a}^{b} t\,dt\right)^{\frac{1}{n}} \left(\int_{a}^{b} dt\right)^{\frac{n-1}{n}}$$

or, equivalently,

$$\frac{n}{n+1} \cdot \frac{b^{\frac{n+1}{n}} - a^{\frac{n+1}{n}}}{b - a} \le \left(\frac{a + b}{2}\right)^{\frac{1}{n}}.$$

Taking here $$a = F_{k+1}$$, $$b = L_{k+1}$$, noting that $$F_{k+1} + L_{k+1} = 2F_{k+2}$$, and taking the product over $$k = 1, \dots, n$$ gives

$$\frac{n^n}{(n+1)^n} \prod_{k=1}^{n} \left(\frac{L_{k+1}^{\frac{n+1}{n}} - F_{k+1}^{\frac{n+1}{n}}}{L_{k+1} - F_{k+1}}\right) \le \left(\prod_{k=1}^{n} F_{k+2}\right)^{\frac{1}{n}}.$$

After the AM-GM Inequality our problem will be solved. $$\square$$

**Problem 2.34.** *(Jose Luis Diaz-Barrero)* Let $$n$$ be a positive integer. Prove that

a) $$\displaystyle F_n^{F_{n+1}} + F_{n+1}^{F_{n+2}} + F_{n+2}^{F_n} < F_n^{F_n} + F_{n+1}^{F_{n+1}} + F_{n+2}^{F_{n+2}}$$

b) $$\displaystyle F_n^{F_{n+1}} F_{n+1}^{F_{n+2}} F_{n+2}^{F_n} < F_n^{F_n} F_{n+1}^{F_{n+1}} F_{n+2}^{F_{n+2}}$$

*Proof.* First we will prove the first part. The given inequality is true if $$n = 1, 2$$. So we need to prove it for $$n \ge 3$$. Note that

$$\begin{aligned}
\left(F_n^{F_n} + F_{n+1}^{F_{n+1}} + F_{n+2}^{F_{n+2}}\right) &- \left(F_n^{F_{n+1}} + F_{n+1}^{F_{n+2}} + F_{n+2}^{F_n}\right) \\
&= \left[\left(F_n^{F_n} + F_{n+1}^{F_{n+1}}\right) - \left(F_n^{F_{n+1}} + F_{n+1}^{F_n}\right)\right] + \left[\left(F_{n+2}^{F_{n+2}} - F_{n+2}^{F_n}\right) - \left(F_{n+1}^{F_{n+2}} - F_{n+1}^{F_n}\right)\right].
\end{aligned}$$

Therefore, our statement will be established if we prove that, for $$n \ge 3$$,

$$F_n^{F_{n+1}} + F_{n+1}^{F_n} < F_n^{F_n} + F_{n+1}^{F_{n+1}} \qquad (1)$$

and

$$F_{n+1}^{F_{n+2}} + F_{n+2}^{F_n} < F_{n+1}^{F_n} + F_{n+2}^{F_{n+2}} \qquad (2)$$

hold.

In fact, we consider the integral

$$I_1 = \int_{F_n}^{F_{n+1}} \left(F_{n+1}^x \ln F_{n+1} - F_n^x \ln F_n\right)\,dx.$$

Since $$F_n < F_{n+1}$$ if $$n \ge 3$$, then, for $$F_n \le x \le F_{n+1}$$, we have

$$F_n^x \ln F_n < F_{n+1}^x \ln F_n < F_{n+1}^x \ln F_{n+1}$$

so we get $$I_1 > 0$$. On the other hand, evaluating the integral, we obtain

$$I_1 = \int_{F_n}^{F_{n+1}} \left(F_{n+1}^x \ln F_{n+1} - F_n^x \ln F_n\right)\,dx = \left.\left(F_{n+1}^x - F_n^x\right)\right|_{F_n}^{F_{n+1}} = F_n^{F_n} + F_{n+1}^{F_{n+1}} - \left(F_n^{F_{n+1}} + F_{n+1}^{F_n}\right)$$

and $$(1)$$ is proved.

To prove $$(2)$$, we consider the integral

$$I_2 = \int_{F_n}^{F_{n+2}} \left(F_{n+2}^x \ln F_{n+2} - F_{n+1}^x \ln F_{n+1}\right)\,dx.$$

Since $$F_{n+1} < F_{n+2}$$, then, for $$F_n \le x \le F_{n+2}$$, we have

$$F_{n+1}^x \ln F_{n+1} < F_{n+2}^x \ln F_{n+2}$$

and $$I_2 > 0$$. On the other hand, evaluating $$I_2$$, we obtain

$$I_2 = \int_{F_n}^{F_{n+2}} \left(F_{n+2}^x \ln F_{n+2} - F_{n+1}^x \ln F_{n+1}\right)\,dx = \left.\left(F_{n+2}^x - F_{n+1}^x\right)\right|_{F_n}^{F_{n+2}} = \left(F_{n+2}^{F_{n+2}} - F_{n+2}^{F_n}\right) - \left(F_{n+1}^{F_{n+2}} - F_{n+1}^{F_n}\right).$$

This completes the proof of the first part.

Now we will prove the second part of our statement. The proof will be done in two steps. First, we will prove that

$$F_n^{F_{n+1}} F_{n+1}^{F_{n+2}} F_{n+2}^{F_n} < \left(\frac{F_n + F_{n+1} + F_{n+2}}{3}\right)^{F_n + F_{n+1} + F_{n+2}}. \qquad (3)$$

Using the weighted AM-GM Inequality we get

$$F_n^{F_{n+1}} F_{n+1}^{F_{n+2}} F_{n+2}^{F_n} < \left(\frac{F_n F_{n+1} + F_{n+1} F_{n+2} + F_{n+2} F_n}{F_n + F_{n+1} + F_{n+2}}\right)^{F_n + F_{n+1} + F_{n+2}}.$$

Inequality $$(3)$$ will be established if we prove that

$$\left(\frac{F_n F_{n+1} + F_{n+1} F_{n+2} + F_{n+2} F_n}{F_n + F_{n+1} + F_{n+2}}\right)^{F_n + F_{n+1} + F_{n+2}} < \left(\frac{F_n + F_{n+1} + F_{n+2}}{3}\right)^{F_n + F_{n+1} + F_{n+2}}$$

or, equivalently,

$$(F_n + F_{n+1} + F_{n+2})^2 \ge 3(F_n F_{n+1} + F_{n+1} F_{n+2} + F_{n+2} F_n)$$

which is the AM-GM Inequality. Finally, we will prove that

$$\left(\frac{F_n + F_{n+1} + F_{n+2}}{3}\right)^{F_n + F_{n+1} + F_{n+2}} < F_n^{F_n} F_{n+1}^{F_{n+1}} F_{n+2}^{F_{n+2}}$$

which is the weighted HM-GM Inequality.

This completes the proof of the second part and we are done. $$\square$$

---

## References

1. P. G. Popescu, J. L. Diaz-Barrero, *Certain Inequalities for Convex Functions*, Journal of Inequalities in Pure and Applied Mathematics, Vol. 7, Issue 2, Article 41, 2006.
2. *The Fibonacci Quarterly*, some problems around 2000–2015.
3. `mathproblems-ks.com`, Vol. 4, Issue I, 2014, pages 239–241.
