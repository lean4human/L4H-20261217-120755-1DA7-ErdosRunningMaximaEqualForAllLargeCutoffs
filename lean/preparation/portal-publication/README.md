# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Do Erdős’s two running maxima agree for all sufficiently large cutoffs?

## Original statement

    For each positive integer $n$, define
    $$f(n)=\sum_{\substack{p\mid n\\p\ \mathrm{prime}}}p^{\lfloor\log_p n\rfloor}.$$
    Each distinct prime divisor $p$ contributes the largest power of $p$ at most $n$.
    
    Let $F(n)$ be the maximum of $\sum_{a\in A}a$ over finite sets $A$ of integers with $2\le a\le n$ for every $a\in A$. The elements must be pairwise coprime, and every prime divisor of each element must divide $n$. The empty set is allowed, and $f(1)=F(1)=0$.
    
    For each natural number $x\ge 2$, define
    $$m(x)=\max_{1\le n<x} f(n),\qquad M(x)=\max_{1\le n<x} F(n).$$
    
    Does there exist a cutoff $X$ such that these maxima agree for every $x\ge X$?
    $$\exists X\in\mathbb{N},\quad X\ge 2\ \land\ \bigl(\forall x\in\mathbb{N},\ x\ge X\Rightarrow m(x)=M(x)\bigr).$$

## Source or original work

    Paul Erdős. “On two unconventional number theoretic functions and on some related problems.” Calcutta Mathematical Society, Diamond-cum-Platinum Jubilee Commemoration Volume, Part I (1984), pp. 113–121. Printed p. 114 (PDF p. 2), equation (6) and the immediately following phrase “perhaps (6) holds for every sufficiently large x”. The functions appear on printed p. 113, and the running maxima are defined at the top of printed p. 114. The archive and bibliography give 1984 as the source year. The printed heading and receipt date give 1983.

## Definitions and assumptions

    The strict upper cutoff starts at $x=2$. As $x$ runs over the natural numbers from $2$ onward, the sets of indices run through all nonempty finite initial segments of the positive integers.
