---
title: Discussion 4oct
permalink: /Discussion_4oct/
---

Main goal of this meeting:

**Determine which scoring function to consider/ the experiments that should be performed to evaluate which is the appropiate one and why.**

**Technical questions**

a) Why is the performance of the “old” scoring function so good. Specially in terms of the recovery from the multistate design and the “fixed” function is in general very similar to one of the optimized sequence.

b) Which are the bias and limitations of the each function? Does make some sence to use “elizabeth interface scoring fuction to evaluate multistate design in mc? what about the weigths to use? soft_rep hard_rep? (”fixed" funtion and Xavier are more similar than the "old function)

c) Why the standard scoring function recovers better in bound than in free - rosetta intrisic “bias” or result of maturation? (Intuitively, you expect the opposite)

d) Which are rosetta well known biases (e.g. aromatic residues are overrepresented)

e) Amino acid groping for statistics. I think the best is to keep as many groups as possible, but for example I see that in many cases Y and F seem to be undistinguishible for rosetta. Determine which groups we would like to try groping vs taking sequence profile (e.g include the seq that have at most and x score from the cutoff - take n best seq)

f) Define criteria for classifing positions as: - Same aa in bound - free because of a folding reason - Constrained positions - Compromised - Neutral

**Biological**

Can the optimization degree/pattern tell us about the mode we could increase affinity and where to perform the mutations? (e.g. by stabilizing the bound conf, improving antinody-antigen shape complementarity)