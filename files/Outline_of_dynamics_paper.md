---
title: Outline of dynamics paper
permalink: /Outline_of_dynamics_paper/
---

**Outline of Dyanmics Paper**

Working Title
-------------

?

Abstract
--------

The goal of the paper is:

1.  to introduce a new method for sampling protein accessible states consistent with data from different sources: NMR dynamic measurements (RDCs and order parameters), and Xray crystallography.
2.  to use the method to learn about the mechanism of motion.

Results
-------

**Rotamer MC is a useful method to sample SC degrees of freedom on a fixed backbone; agrees with SC order parameter data**

-   Compare to MD/REMD by other groups, high sequence identity xtal ensembles and NMR ensembles
-   Data: same data set as vendruscolo pnas paper
-   Question: how does this section fit in with what we want to do in the Rotamer MC paper?

**Rosetta relax samples protein backbones close to conformations seen in the natural family**

-   Assumes that the natural family variation is representative of the conformations accessible to the fold in general and somehow also representative of the conformations accessible to the WT sequence.
-   Method:
    -   Show that range of per-residue RMSD is comparable to natural family variation
    -   Find the lowest RMSD BB to each structure in the xtal natural family
-   Data: 10 families, &lt; 150 residues, &gt;10 members, &lt;2-2.5A RMSD from native, ones we know well; e.g. SH3, SH2, PDZ, Protein L, Ubiquitin, small GTPase

**Combining rotamer MC and rosetta relax backbones provides insight into the mechanisms of protein motion**

-   Low RMSD backbone ensembles do not match SC S2 data as well as high RMSD backbones (have preliminary data showing this)
    -   Implies that solution state motions have high backbone variations

<!-- -->

-   SC S2 measurements contain information about slow (&gt; nanosecond) transitions between states
    -   This seems clear from the high RMSD in the backbone ensembles with good fits to the SC S2 data; maybe use BB S2 data to strengthen this point

<!-- -->

-   Backbone ensembles with structural variability in certain regions give better match to SC S2 data (haven't looked at yet)
    -   Implies that motions in these regions are present in solution
    -   Identifying regional structural differences: using distance difference matrices of CAs or principal component analysis

<!-- -->

-   Method: run rotamer MC on various relax BB ensembles and find qualities of the BB ensembles that give good fit to SC S2 data
-   Data: 10 proteins SC S2 data set

Questions
---------

-   S2s measure population of different states but not which states are populated. So if we can predict SC S2s we are getting the relative populations of the rotamers more or less right but have no idea about which population corresponds to which rotamer. Do we need to show that the predominant rotamer state is also correct?

<!-- -->

-   Other issues related to the ambiguity of the NMR measurements?

<!-- -->

-   Timescale of SC motions is being ignored in the rotamer MC simulations so this will inherently give errors in our S2 predictions. If we find BB ensembles based on their fit to SC S2s, we are ignoring this inherent error. Do we need to make the argument that this does not have much effect?

<!-- -->

-   How does this compare to Vendruscolo's DER method? Both generate ensembles of structures from experimental data.

Other parts we've talked about; how do these fit into the paper
---------------------------------------------------------------

If able to find a method of picking backbone ensembles:

-   Can argue that we have a method to predict protein dynamics and can compare with MD, high sequence identity ensembles, etc.
-   What can we learn from this?

Show ability of relax to sample relevant conformational space of local structure segments (i.e. but not put the pieces together correctly)

-   For each local region (i.e. consecutive pairs of secondary structure elements), find lowest RMSD relax BB segment to each family xtal BB
-   This serves several purposes:
    -   further validates relax sampling locally
    -   shows what theoretical improvement we can get from generating more relax BBs
    -   indicates how much success we'd get from doing CSA on the ensemble.
-   I didn't include this above because it doesn't seem to bolster any of the current conclusions; agree/disagree?
-   should we leave it for a followup paper where we see how much improvement we can get from using CSA?

Predict BB + SC RDCs

-   How should we use these?
