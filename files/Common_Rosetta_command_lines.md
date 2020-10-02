---
title: Common Rosetta command lines
permalink: /Common_Rosetta_command_lines/
---

This page lists some common Rosetta commands you may want to use. Please add anything you use regularly and think could be useful for the rest of us.

General parameters you'll need in almost any run
================================================

-   the Rosetta database contains all the details on amino acid chemistry etc.

-database PATH/TO/ROSETTA_DATABASE

-   the input PDB file(s) (use -l if you want to provide a text file with a list of PDB files)

-s PDB_FILE

-   extra rotamers at chi1 and chi2 -- if you want to ensure that all residues get this benefit, also specify '-extrachi_cutoff 0', otherwise the -ex flags only apply to residues with at least 18 neighbors:

-ex1 -ex2

Repacking
=========

fixbb.<EXECUTABLE> -packing:repack_only

If you only want to repack a certain part of your structure, write a resfile that specifies which residues should be repacked, and set NATRO in the header to ensure the rest is kept constant -- see [resfile documentation](http://www.rosettacommons.org/manuals/archive/rosetta3.3_user_guide/resfiles.html)