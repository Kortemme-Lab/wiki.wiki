---
title: Team Challenge Fall 2008
permalink: /Team_Challenge_Fall_2008/
---

Computational Challenge
-----------------------

The computational part of our team challenge is to use ROSETTA’s protein design approach to reengineer an interaction between a histone tail peptide and a protein recognition domain.

In the final talks on Friday, you’ll have a chance to present your proposed new interaction and convince the judges that your design is worth testing. Tell us about your design rationale, the computational protocol you came up with, and show us models and analyses of your best design(s). If we are convinced enough, we’ll physically construct and test the most interesting design! If in vitro assays look promising, in vivo tests are possible.

Each team can suggest up to five final models. Please put the pdb files of the models also in a “BEST_DESIGNS” folder on your team account on the QB3 cluster (by Friday 4pm), together with a short text file for each of the models with

-   description of your design goal and the features of the model
-   which residue positions were designed and/or repacked

We’ll take these into account to “judge” the designs and will reveal the “winner” at the end of the team challenge week.

We have three design ideas to get you started. These have different goals and are difficult in varying respects. Pick and choose which one(s) you find the most interesting (or come up with your own).

Engineered interactions in problems (1) and (2) can be used to re-wire transcriptional responses and developmental pathways. In (1) by making a chromodomain specific for unmethylated histone tails, genes that are normally ON in response to external signals can be turned OFF. In (2) by inter-changing the specificity of the HP1 and PC chromodomains, the segmentation pattern in a fly and therefore potentially its anatomy can be altered. An orthogonal domain-histone tail interaction (problem 3) could be used to measure histone turnover, and, more broadly, in synthetic biology applications creating orthogonal chromatin regulation. It may be used as a biological “part” in UCSF’s 2008 iGEM project.

All starting structures mentioned below and original pdb structures of histone tail - recognition domain complexes are at:

/netapp/home/ehumphris/TEAM_CHALLENGE on the QB3 cluster.

### Design Goal 1: Change the recognition signal of a histone-binding domain

Engineer a chromodomain normally binding to trimethylated lysine to now SPECIFICALLY recognize unmodified lysine.'''

A starting file of the HP1 chromodomain where the originally trimethylated lysine 9 is changed to unmodified lysine is in the cluster TEAM_CHALLENGE directory:

HP1-LYS.pdb

Nature has come up with a solution to do this, where the PHD finger domain of BHC80 binds unmethylated histone 3 K4 (Lan et al., Nature 2007). You can use this as an inspiration or choose a different approach.

### Design Goal 2: Change the recognition peptide sequence of one or two chromodomains

The PC (PC-M3L.pdb) and HP1 (HP1-M3L.pdb) chromodomains recognize similar sequences at different positions within the same histone tail. Can you switch their specificity? For reference look at Fischle et al., Genes & Devel. 2003.)

A starting file with the PC binding sequence, LATKAARSAP, docked into the HP1 domain is in the cluster TEAM_CHALLENGE directory:

HP1-PC-pep.pdb

It is experimentally known that this interaction is weak. Can you stabilize it?

### Design Goal 3: Engineer an orthogonal domain – histone tail interaction

Here the goal is to construct a new interacting domain-tail pair, where the histone recognition domain only recognizes a specific engineered histone tail, without significant binding affinity to a naturally occurring histone sequence. In this case, it is easiest to leave the modification signal (for example a trimethylated lysine) constant and instead reengineer another site of the interface. To get you started, you could look at unmodified amino acid residues in the tail sequences that are buried in the existing structures, and use a “second site suppressor” strategy to alter specificity at these sites (you could look here: Kortemme et al, NSMB 2004).

A starting point could be the site recognizing a buried Arg residue in 2fsj.pdb, which is in the cluster TEAM_CHALLENGE directory:

PHD-M3L.pdb

A pdf file with all naturally occurring histone tail sequences can be found here:

[histone_modifications.pdf](/Media:histone_modifications.pdf "wikilink")

### Running Rosetta

#### On the QB3 Cluster

Your entry point into the QB3 cluster is the `chef.compbio.ucsf.edu` Linux server, which you can access using SSH from another computer on the UCSF network. For extensive information about the cluster and running jobs, please see the cluster wiki:

<https://salilab.org/qb3cluster>

You will need a username and password to enter that site. You can get those by reading the `/usr/share/doc/WIKI-ACCESS` file on `chef`.

#### On Your Mac

The code you need to do most of the design tasks will only run the QB3 cluster. However, if you want to dig deeper and do some manual Rosetta runs, you can use it on your own Mac. There are several things that are necessary to do so. They can all be downloaded here:

<http://zinc.ucsf.edu/~colin/team_challenge/>

-   `rosetta.mactel`: This is the Rosetta executable that you run on the command line. To allow it to run, you may need to run the `chmod 755 rosetta.mactel` command after you download it.
-   `rosetta_database`: This directory contains parameter information that is required for Rosetta to run. You will need to extract the \*.tar.gz file after you download it.
-   `paths.txt`: This file must be in whatever directory you are currently in when you execute Rosetta. Its primary purpose is to tell Rosetta where the database is located. You need to edit the “data files” path to point to where you put the rosetta_database directory.
