---
id: "pm-192-formalize"
type: step
program: "witten-s-asymptotic-expansion-conjecture-for-su-2-wrt-in"
title: "Formalize Witten's Asymptotic Expansion Conjecture for SU(2) WRT Invariants in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/witten-s-asymptotic-expansion-conjecture-for-su-2-wrt-in/#step-pm-192-formalize"
tags:
  - agihome/step
  - agihome/program/witten-s-asymptotic-expansion-conjecture-for-su-2-wrt-in
  - agihome/status/open
---

# Formalize Witten's Asymptotic Expansion Conjecture for SU(2) WRT Invariants in Lean 4

Program: [[programs/witten-s-asymptotic-expansion-conjecture-for-su-2-wrt-in/index|Witten's Asymptotic Expansion Conjecture for SU(2) WRT Invariants]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Witten's Asymptotic Expansion Conjecture for SU(2) WRT Invariants: For every closed oriented three-manifold Y, let WRT_k(Y) be the SU(2) Witten-Reshetikhin-Turaev invariant at level k-2 in the standard compact-gauge normalization WRT_k(S^3)=1. For every value S in CS(Y), the set of Chern-Simons actions modulo Z of flat SU(2) connections, there should exist a formal Puiseux Laurent series W_S(tau) in union_{n>=1} C((tau^(1/n))) such that WRT_k(Y) ~ sum_{S in CS(Y)} exp(2*pi*i*k*S) W_S(1/k) as integer k tends to infinity, as a full Poincare asymptotic expansion. The separately named growth-rate and explicit leading-coefficient conjectures are not additional requirements.

## Dependencies

### Unlocks

- [[programs/witten-s-asymptotic-expansion-conjecture-for-su-2-wrt-in/pm-192-frontier|Map barriers, subcases & attack frontier for Witten's Asymptotic Expansion Conjecture for SU(2) WRT Invariants]]

<!-- agihome:end -->

## Notes
