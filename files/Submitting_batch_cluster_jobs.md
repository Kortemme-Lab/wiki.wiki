---
title: Submitting batch cluster jobs
permalink: /Submitting_batch_cluster_jobs/
---

    # Submit a series of jobs to the cluster using "qsub", sleeping 3 seconds between submits.  Takes two required arguments:
    #   template job file: contains a template for the batch job; instances of @@JOBID@@, @@JOBNUM@@, and @@CWD@@ are
    #           replaced in this file by the appropriate values. @@JOBID@@ is a two character string of letters/numbers meant to
    #           be used as the rosetta series code.
    #   num jobs: number of jobs to submit
    #   [-n]: optional, dont' submit the jobs, just create the qsub submit files

    # Usage: cluster_submit.py [-n] <template file> <num jobs>

    ### template_file should look like:
    ##!/bin/sh
    #$ -N relax@@JOBID@@
    #$ -o @@CWD@@
    #$ -e @@CWD@@
    #$ -cwd
    #$ -r y
    #$ -j y
    #$ -l opt64=true
    ###$ -l panqb3=1G,scratch=1G
    #$ -p -4
    #
    #/netapp/home/dmandell/rosetta++/rosetta.gcc @@JOBID@@ 1HZ5A_0001 _ -relax -fa_output -nstruct 500 -s 1HZ5A_0001.pdb -read_all_chains -overwrite -seed_offset @@JOBNUM@@ >& out@@JOBID@@.log

    # Written by Greg on 7/14/06