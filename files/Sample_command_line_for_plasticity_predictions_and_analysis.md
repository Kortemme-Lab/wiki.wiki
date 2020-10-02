---
title: Sample command line for plasticity predictions and analysis
permalink: /Sample_command_line_for_plasticity_predictions_and_analysis/
---

The following command line can be used to generate logfiles giving sequences (and their “binding” and “folding” scores) passing some user defined cutoff. Can be used to design on an ensemble by 1st generating structures and then looping over them.

/kortemmelab/home/ehumphris/rosetta_print_fold_cutoff.gcc -design -multistate -read_all_chains -fixbb -try_both_his_tautomers -ex1 -ex2 -ex1aro -ex2aro -extrachi_cutoff -1 -ndruns 1 -resfile $YOUR_FILE.res -s $YOUR_STRUCTURE.pdb -paths $YOUR_DIR/paths.txt -generations 30 -population 2000

For designing about 6 interface positions, and repacking all neighbors on both side of the interface, runs should take 24-36 hours. Smaller generations and populations can also beplast-$BIND_CUTOFF-$FOLD_CUTOFF used, and will significantly reduce the time to completion, but may result in a less exhaustive sampling.

Scripts for analyzing logfiles: ./analysis.pl $id Logfiles to be analyized should be named as follows (this will occur naturally using colin's backrub scripts): job-011HGH_0010 where here the $id would be HGH; Using colin's backrub script this would represent data for the 10th structure from the 1st run of 100 batches Currently this script will output averages over all structures in the current directory for a variety of bind and fold cutoffs in the file **avg-compile-$BIND_CUTOFF-$FOLD_CUTOFF**; details for each individual structure will be filed under the directory **plast-$BIND_CUTOFF-$FOLD_CUTOFF/**