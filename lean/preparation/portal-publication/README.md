# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    An eventual double-logarithmic lower bound for the maximum prefix average of new prime-factor counts

## Original statement

    For every real $\varepsilon>0$, is there a threshold $n_0(\varepsilon)$ such that every positive integer $n>n_0(\varepsilon)$ satisfies $f(n)>(1-\varepsilon)\log\log n$? Erdős and Selfridge deduce the upper bound $(1+o(1))\log\log n$ for almost all starting integers from a result of Hardy and Ramanujan.

## Source or original work

    Paul Erdős and John L. Selfridge, Some problems on the prime factors of consecutive integers, Illinois Journal of Mathematics 11 (1967), no. 3, pp. 428–430. DOI 10.1215/ijm/1256054564. Printed p. 429, the strict displayed inequality at the end of the prefix-average paragraph, with its preceding quantifiers.

## Definitions and assumptions

    Let $n$ be a positive integer and $k$ a nonnegative integer. Let $v(n,k)$ count the distinct prime divisors of $n+k$ that divide none of the $n+i$ with $0\le i<k$. Equivalently, they are the prime divisors $p$ of $n+k$ with $p>k$.
    
    Define the maximum prefix average.
    
    $$
    f(n)=\max_{k\ge 0}\frac{1}{k+1}\sum_{i=0}^k v(n,i).
    $$
