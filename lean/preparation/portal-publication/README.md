# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bala’s totient-square bound for eventual periods of OEIS A281183

## Original statement

    Let \(H,C\in\mathbb Q[[x]]\) be the formal series specified by
    \[
    H(0)=0,\qquad H'(x)=C(x)^3,\qquad C(x)=\cosh H(x).
    \]
    Here \(C\) is the series of OEIS A281181. The source exponential generating function for A281183 is \(C(x)^2\). Its coefficient at index \(n\geq 0\) is
    \[
    a(n)=(2n)![x^{2n}]C(x)^2,
    \]
    so the first terms are \(1,2,32,1376\).
    
    Show that the defining series exist and the \(a(n)\) are integers, and prove that for every positive integer \(k\) the reduction of \(a(n)\) modulo \(k\) is eventually periodic with a period dividing \(\varphi(k)^2\), where \(\varphi\) is Euler’s totient function. Equivalently, for each \(k\geq1\) there is an index \(N\geq0\) such that
    \[
    a(n+\varphi(k)^2)\equiv a(n)\pmod k\qquad(n\geq N).
    \]

## Source or original work

    OEIS A281183 internal format, Peter Bala’s %C comment dated February 16, 2026. See %N, %O and the %e expansion for the EGF and indexing.
    
    Lien-Hung Su’s Quadratic Derivations and Uniform Modular Periods for Six Inverse-Function Sequences (October 31, 2026, DOI 10.5281/zenodo.23835577) gives the all-moduli written solution in Corollary 3.3. Proposition 3.5 proves the source derivative identity at every index. TrureTuring’s pinned Lean declaration supplies the formal-series and integer coefficient witnesses and proves the prescribed period bound.

## Definitions and assumptions

    The formal primitive has zero constant term. Sequence indices begin at \(0\), and the modulus \(k\) ranges over the positive integers, including \(1\).
