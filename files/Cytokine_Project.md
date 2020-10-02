---
title: Cytokine Project
permalink: /Cytokine_Project/
---

Methods
-------

Strategy (I): Try small groups of residues (2-3) with exhaustive scanning

Ensembles
---------

(I) **13R_ALONE/13_4R_ALONE:** removed everything but cytokine (II) **13_13R_ensemble_NATAA**, **13_13R_ensemble_NATRO**, **13_4R_ensemble_NATRO**, **13_4R_ensemble_NATAA**: made with entire structure present; eliminate chain B from original FINAL_13com template; made using -use_input_sc and -find_disulf; (III) **13_13R_superimpose**: made after superimposing 4_13R receptor and minimizing; no -use_input_sc flag; (IV) **4_4R_ALONE/4_13R_ALONE** (same as above) (V) **4_4R_ensemble_NATAA**, **4_4R_ensemble_NATRO**, **4_13R_ensemble_NATRO**, (VI) **4_4R_ensemble_NATAA_minus_helix** as above

Baseline Scores over Ensembles
------------------------------