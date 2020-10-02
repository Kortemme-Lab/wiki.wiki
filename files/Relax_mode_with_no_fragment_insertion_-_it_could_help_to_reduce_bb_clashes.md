---
title: Relax mode with no fragment insertion - it could help to reduce bb clashes
permalink: /Relax_mode_with_no_fragment_insertion_-_it_could_help_to_reduce_bb_clashes/
---

If you have a an intitial structure that is very clashy (that includes bb) you can try to run the relax mode with no fragment insertions to reduce them

A) Include flags: -use_input_bond -skip_fragment_moves\*

-   This option has been added recently

B) you can also include -fa_input -fa_output (to avoid Rosetta to rebuild sidechains from scratch, that could cause additional clashes)

C)If you have multiple chain include -use_pdb_numbering and -regions ( option to specify not to minimize the pseudo peptide bond across the chainbreak ) and edit the file:

e.g file.regions .

`   1   119   119     1`
` 121   230   230   121`

where the first chain has 120 residues (1 to 120) and the rest (121 to 230) corresponds to the second chain

Note: do not forget to remove all TER lines form the input structure