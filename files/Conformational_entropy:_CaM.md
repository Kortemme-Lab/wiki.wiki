---
title: Conformational entropy: CaM
permalink: /Conformational_entropy:_CaM/
---

Introduction and Goals
----------------------

-   Our work is motivated by the 2007 Wand NMR studies, which calculated the conformation entropy (CE) for various CaM-ligand complexes. They then found the changes in CE to be linearly related to the change in overall binding entropy (Ca2+/CaM complex served as the reference).
-   Due to the nature of NMR dynamics, calculating CE requires various models to represent side-chain motions and their respective potential energies. Likewise, conformational states are not distinguishable, and they rely on binning order parameters to “count states.” Along with the mentioned simplifications in calculating CE, their methods do not account for correlated motions; this results in an over-estimation.
-   Our proposed methods benefit from the ability to distinguish and count states, and the consideration of correlated motions from mutual information. By recapitulating experimental results, i.e. confirming linear relationship between CE and overall binding entropy, we seek a mechanistic and entropic interpretation of protein-protein interactions. For example: What changes in side-chain CE are observed for various CaM-ligand complexes? Can we pinpoint hot spots at binding interfaces? Are entropic and energetic pathways present? In all, CaM is a model system that binds to various ligands with different strengths. Our ultimate goal is to determine what structural and dynamic properties govern the specificity and strength of binding in proteins.

Dataset
-------

**Table 3:** Proteins

| Complex        | Genbank id | PDB id | \# methyls (CaM) | \# peptide aa | Minimized | Source    | Seq alignment |
|----------------|------------|--------|------------------|---------------|-----------|-----------|---------------|
| CaM-Ca2+(p)    | AAD45181   | 1CLLA  | 45               | -             | n         | Human     |
| CaM- smMLCK(p) | AAA69964   | 2O5GA  | 45               | 19            | n         | Chicken   |
| CaM-nNOS(p)    | AAB60654   | 2O60A  | 45               | 19            | n         | Chicken   |
| CaM-eNOS(p)    | AAH63294   | 1NIWA  |                  |               | n         | Rat       |
| CaM-CaMKKα(p)  | EDM05132   | 1CKK   | 45               | 26            | y         | Frog      |
| CaM- CaMKI(p)  | EAW63990   | 1MXEA  | 46               | 24            | n         | Fruit Fly |
||

