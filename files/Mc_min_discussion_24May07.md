---
title: Mc min discussion 24May07
permalink: /Mc_min_discussion_24May07/
---

**Goal** Test if the mc_min in the parallel annealing works.

**How?** a) By checking convergence b) The designed sequence is more stable than the repacked

**The H3 loop of the ab7g12 was designed** Command used: inputfile1=ai1ngz_b112_a106_0001.pdb resfile1=1n7m_l112_h106.resfile rosetta_command=/kortemmelab/home/babor/rosetta_versions/rosetta++_14373_mod_14may/rosetta.gcc

$rosetta_command -design -read_all_chains -fixbb -use_input_sc -fa_input -try_both_his_tautomers -no_optH -norepack_disulf -find_disulf -ex1 -ex2 -ex1aro -ex2aro -extrachi_cutoff -1 -ndruns 1 -resfile $resfile1 -s $inputfile1 -paths paths.txt -pack_in_parallel -equiv_resfile equiv.res

Design h3 loop ouput

`                                                final output`

ad1n7m_l112_h106_no_het_0001_0001.pdb NATAA -427.30 ad1n7m_l112_h106_no_het_0001_0001.pdb ALLAA: -432.08

ai1ngz_b112_a106_0001_0001.pdb NATAA -416.81 ai1ngz_b112_a106_0001_0001.pdb ALLAA -420.14

Final Sequence Rosetta 203 204 205 206 207 208 209 WT THR ARG ARG ASP SER ASP TYR holo ALA ARG TRP PHE HIS GLU ARG apo THR PHE GLU PHE SER SER TYR