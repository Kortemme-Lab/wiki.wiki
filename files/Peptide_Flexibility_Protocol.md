---
title: Peptide Flexibility Protocol
permalink: /Peptide_Flexibility_Protocol/
---

Goal
----

Integrate new techniques to modeling local conformational variability in polypeptides into Rosetta and apply them to high-impact problem domains.

Modeling Peptide Flexibility
----------------------------

Our development effort will focus intially on integrating an analytical solution to the loop closure problem as formulated in <http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?cmd=Retrieve&db=PubMed&list_uids=14735570&dopt=Abstract>

We can go about these by one of two approaches (depending on the results):

1.  Find features of good ensembles; i.e. those with good fits to the SC S2 data (and BB RDC data)
2.  Proactively predict good ensembles

These features will be some combination of:

-   cluster size
-   RMSD
-   local structural variation
-   energy
-   structural quality: angular preferences, packing

Current Priorities
------------------

-   Examine protein L SC S2 data for improvements due to boltzmann averaging and energy cutoffs
-   Examine trends in tenascin-farlx and tenascin-cen-farlx ensembles
-   Cluster structures

Results
-------

### <u>Rotamer MC is a useful method to sample SC degrees of freedom on a fixed backbone; agrees with SC order parameter data</u>

-   Data: same data set as vendruscolo pnas paper
-   Question: how does this section fit in with what we want to do in the Rotamer MC paper?

### <u>Rosetta relax samples protein backbones close to conformations seen in the natural family</u>

-   Assumes that the natural family variation is representative of the conformations accessible to the WT sequence.
-   Methods:
    -   Show that range of per-residue RMSD is comparable to natural family variation (i.e. what Dan has done in his 3D bar chart)
    -   needs more thoughts on methods for structural comparison, as below: CA distance matrices, PCA?
    -   Find the lowest RMSD BB to each structure in the xtal natural family
-   Data: 10 families, &lt; 150 residues, &gt;10 members, &lt;2-2.5A RMSD from native, ones we know well; e.g. SH3, SH2, PDZ, Protein L, Ubiquitin, small GTPase

### <u>Combining rotamer MC and rosetta relax backbones provides insight into the mechanisms of protein motion</u>

#### Highly-populated substates help explain SC motions

-   <u>Totally hypothetical; hasn't been done yet</u>
-   Does sampling from multiple large clusters (i.e. highly populated substates) improve quality of fit to SC S2 data?
-   Methods: Cluster structures using a hierarchical protocol
    -   Cluster metric: try RMSD, core RMSD, \# of rotamer flips, relative helix/strand orientations?
    -   Try different energy cutoffs: top 50%, 20%, 10%, 5%
-   If large clusters give better SC S2 fit, this indicates that substates with high populations (large clusters) are more useful than the xtal structure in explaining SC motions. Can be used to make the argument that the xtal structure is not highly populated at room temp.
-   This would be a way to predict BB ensembles

#### Backbone ensembles with structural variability in certain regions give better match to SC S2 data

-   Implies that motions in these regions are present in solution
-   <u>Haven't looked at this yet.</u> Depends on our ability to proactively pick BB ensembles.
-   Identify regional structural differences using distance difference matrices of CAs or principal component analysis
-   Are the important regions of structural variation the same for ensembles which fit BB RDCs? (protein G & ubiquitin)
-   Add noise (ref?) to control for inherent small differences between crystal structures

#### Other uncategorized results

-   Mean correlation to SC S2s is larger for large ensembles (n=10,20) but best correlations more likely to come from smaller ensembles (n=2,3)
-   Threonine predictions should likely be ignored; those in tenascin are going to be hard to model due to many first-shell solvation effects (likewise for some threonines in protein L). This is supported by the much lower best correlation coefficients for all residues in tenascin and protein L vs. nonpolar residues only. Also the dependence on rmsd and energy is very different for all and nonpolar residues.
-   Nonpolar residues with high r values have a large range of slopes for protein L (e.g. two protein L structs with r=.97 & .98 have slopes~=.3). Is this because n is low? Similar for tenascin?
-   The best single structures perform nearly as well as the best ensembles (e.g. for tenascin-farlx, best single nonpolar r is .75 vs best ensemble r is .79; for tenascin-cen-farlx the best single nonpolar r is .8 vs the best ensemble r of .86). Maybe we need to try smarter ways of choosing ensembles from the best single structures.

#### Low RMSD backbone ensembles do not match SC S2 data as well as high RMSD backbones ???

-   Have preliminary data showing this: plot of increased likelihood of high RMSD ensembles being in the set of ensembles with high r
-   **New results on nonpolar residues of protein L seem to invalidate this (best ensembles are either low or high-RMSD but not in-between); n=12 only though for protein L nonpolar residues so need to check for Tenascin nonpolars**
-   Implies that solution state motions have high backbone variations
-   gf: What is the effect of filtering the relax BBs by quality measures such as packing, torsion geometry?
-   gf: What is the effect of minimizing structures with Rosetta/PLOP?
-   gf: What is the effect of ensemble size/energy?
-   gf: using BB RDCs: (protein G & ubiqutin)
    -   are ensembles with good BB RDC fits likely to give good fits to SC S2s, and vice versa?
    -   are ensembles with good BB RDC fits similarly more likely at higher rmsds?
-   tk: or variation in certain regions is critical (check for common features of high r, low and high rmsd ensembles)
-   high bb variations or importance of local variation investigated elsewhere

#### SC S2 measurements contain indirect information about the conformational ensemble of states interconverting slowly (&gt; nanosecond) ???

-   **See boldfaced note in the above section; needs more investigation**
-   This seems to follow from the high RMSD in the backbone ensembles with good fits to the SC S2 data (mentioned above), i.e. 2.6A RMSD represents slow motions
-   Looking at the fits of farlx-only ensembles (with RMSD of .4-.8) will help back this up
-   Likewise, we can look at the best fits of structures in the MD snapshots which will show how slow these transitions are (i.e. what is the RMSD of MD for the given protein) and what fits you can get with fast motions
-   Also we can look at the SC S2 fits of ensembles that fit the sub-ns BB S2 data; how does the best SC S2 fit of such ensembles compare to the high-RMSD ensemble SC S2 fits

Discussion
----------

### Comparison to results by other groups

-   Compare SC MC results to MD/REMD results from other groups, high sequence identity xtal ensembles (Vendruscolo pnas) and NMR ensembles

Questions
---------

### Issues related to the ambiguity of the NMR measurements?

### Comparison to DER method?

-   Depends on whether we choose to explain the features of good ensembles or to predict good ensembles. More necessary if we do the former.
-   How does this compare to Vendruscolo's DER method? Both generate ensembles of structures from experimental data.
    -   tk: analyze DER ensemble using side-chain MC as outlined in results, parts 1 and 3 (part 1: SC MC on complete DER ensemble, already done; part 3: select sub-ensembles from DER, and look at SC MC predictions, the same way you look at relax ensembles. Any common features of the “best” (highest r) ensembles?
    -   to what extent and how are the DER ensembles dependent on choice (and number) of experimental input restraints? vendruscolo paper uses 112 S2 values, and “NOE derived distance restraints” (reference 8 in Suppl. Materials); potential biases of this method (how were the NOE restraints chosen, what is the distribution of local/non local restraints, would different sets give different results; check the reference)
    -   physically realistic structures (for DER: torsion/bond angle violations, sterics? Could use MM, Rosetta, standard pdb quality measures, for example procheck)
    -   different sampling biases - how to quantify? DER and relax have their own sampling biases; how can we look at those? pdb family analysis using relax addresses this, at least partially

Other parts we've talked about; how do these fit in?
----------------------------------------------------

If able to find a method of predicting backbone ensembles that will give good fits to SC S2 data:

-   Can argue that we have a method to predict protein dynamics and can compare with MD, high sequence identity ensembles, etc.
-   This seems difficult at this point given the wide distribution of fits to the SC S2 data and the fact that energy is not helpful in distinguishing good fits.
-   What can we learn from this?

Show ability of relax to sample relevant conformational space of local structure segments (i.e. but not put the pieces together correctly)

-   For each local region (i.e. consecutive pairs of secondary structure elements), find lowest RMSD relax BB segment to each family xtal BB
-   This serves several purposes:
    -   further validates relax sampling locally
    -   shows what theoretical improvement we can get from generating more relax BBs
    -   indicates how much success we'd get from doing CSA on the ensemble.
-   I didn't include this above because it doesn't seem to bolster any of the current conclusions; agree/disagree? agreed
-   should we leave it for a followup paper where we see how much improvement we can get from using CSA?
    -   tk: yes, but worthwhile to mention in the discussion
