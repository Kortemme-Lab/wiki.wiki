---
title: Next-generation KIC
permalink: /Next-generation_KIC/
---

This page contains a collection of reports on my attempts to

-   identify sampling problems in the current kinematic closure (KIC) protocol
-   implement new variants that address these issues

Torsion-restricted sampling
---------------------------

If we provide the torsion bins for each of the loop residues, does KIC sample near-native conformations (especially for those residues for which the standard/unrestricted version doesn't)? Do these score well? This approach should help disentangle sampling and scoring problems to some extent, as the conformational space is considerably restricted.

Taboo sampling with rama2b, ramp fa_rep and ramp rama
------------------------------------------------------

Orbitals score function
-----------------------

Bicubic interpolation
---------------------