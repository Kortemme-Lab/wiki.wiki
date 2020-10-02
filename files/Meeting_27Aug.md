---
title: Meeting 27Aug
permalink: /Meeting_27Aug/
---

Respect to our meeting on Mon 13th, I agree with you that it will be great to extrapolate/apply our findings to something more general. Such as learning if:

1- Are there particular antibody positions that are more likely to undergo mutations during affinity maturation? 2- Are there, in general, some key positions involved in antigen interaction? If this is the case, how often “periphery positions” mutate? 3- Are affinity maturation mutations constrained by codon similarity (in our design profiles we expect a broader spectrum of possibilities)?

I will look for communalities for a group of antibodies sharing common features (e.g binding similar/related antigens, sharing the same H3 loop length and conformation). I am considering the following possibilities:

1) For a given antibody I will pick all mature sequences available and group them according to the corresponding germ-line; then, I will perform multiple alignments with antibodies belonging to the same germ-line group to see which positions are often mutated and to which amino acids, at different stages of the affinity maturation process. This information will be compared to the sequence profile obtained for a mature/germ-line whose structure is available ( e.g. if the profile obtained has similarities with mature-like sequences -this may say that some positions “evolved” to stabilize that structure). 2) Analyze the single-constraint design of related antibodies (respect to the ones analyzed by Sc and Mc-design – called “template”) for which only one structure is available and see if the sequence behavior observed in the template can be extrapolated to this antibody.

**Main focus of the coming meeting (Mon 27 Aug)**

Problem: Several sequence outputs obtained in Sc and Mc-design had a large number of Trp (in particular they are grouped in tandem, likely forming stacking interactions). Moreover, the last residue of the designed H3 loop was often a Trp and this is explained but the fact that, if numbering the H3 loop from 1 to n, then position n+1 is indeed a Trp.

Possible solutions: 1)Include a penalization for Trp in the fitness function.

` Three different Trp penalization values were tested (0.4, 0.6, 0.9)`
` Limitations/issues to consider:`
` a) The fitness function of the multi-constraint design is W1 * state 1 + … + Wn state n, and this should be reflected in the                `
`    TRP penalization e.g if W1=…=Wn then in principle the TRP penalization value should be n * TRP_penalty_in_single_state`
` b) The n+1 TRP does not undergo design and thus it is not penalized very strongly the presence of TRP at the N position.`
` c) Incorporating these changes imply re-running all sequences.`

2) This algorithm over-represents TRP in particular by forming stacking interactions, but tandem TRPs are rarely seen in proteins. Thus, we shall exclude them, even if this involves the flanking res 0 or n+1. I have modified Elizabeth code to penalize very strongly (= discard) those cases that contain consecutive TRPs within the positions 0 to n+1. I think this correction has several advantages:

` i)  Penalization is equal in all cases (regardless the Number of structures, the fitness function used)`
` ii) We do not need to re-run all the cases that do not show consecutive TRPs or TRP in the position n of the H3 loop`