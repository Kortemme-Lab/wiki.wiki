---
title: Interpretation of vall file columns
permalink: /Interpretation_of_vall_file_columns/
---

Here are what the vall file columns that are supposed to correlate torsion sets to PDB fragments appear to be:

Column 4 in the vall appears sometimes to be the PDB residue ID of the first residue of the fragment, sometimes the number of residues into the chain, and sometimes neither of these.

Column 5 appears to be (\# of residues in chain minus N) where N is the number of residues into the chain of the start of the fragment indexed from 1.

Column 6 appears consistently to be the number of residues into the chain until the start of the fragment, indexed from 1.

So, column 4 does not appear useful to us, and column 5 I haven't used, but I am able to use column 6 to map vall torsions to actual PDB fragments.

You can observe this with vall.dat.2005-11-30 by examining the entries for 1kmtA, 1upsA, 1qxyA, and 1qo7A, and comparing the vall indices to the PDB files.