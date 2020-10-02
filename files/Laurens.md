---
title: Laurens
permalink: /Laurens/
---

Lab Notebook
============

20100416
--------

### P-Map

-   Todo/Ideas:
    -   Make DB entry for each genome with number of gene connections for certain windows (0-100.000 with 1000bp intervals?). Note that these gene connections should not be calculated from the pfam hits. Not all genes have pfam domains. Instead, use the raw glimmer data!
    -   Plot gene connections for each genome
    -   Go through literature for known gene-fusion events in 'my' genomes (or only E.coli). See how many of these gene fusion events pop up in my analysis because they aren't fused (yet) in other genomes. (Tanja's idea)
    -   Do I need to normalize the window size for genome size/gene connections/coverage?
    -   After analysis, go from pfam to glimmer to genbank for E.coli and somehow plot all connections on top of the EcoCyc genome map
    -   Normalize the number of hits based on the number of expected hits per genome. How can you do distribution comparisons then, though? If expected is always 1? Or... normalize around the average expected (=1)?
    -   Statistics, statistics, statistics...
    -   (ortho)MCL data

Lac Operon Expts
----------------

### Design

-   Compete WT lac operon (60% expression) with KI lac operon (100%).
-   Use EcNR2 to integrate reporters (GFP in one, RFP in the other).
-   KO lac operon with SS DNA. \*
-   Integrate KI (specific sequence) into the original location (see paper), and a couple more places.
-   compete in spectometer with varying \[Lactose\]
-   ((Do a color switch?)

### Done

=

-   -   Requested EcNR2 from Farren (4/9)
        -   (The EcNR2 strain is MG1655 with l-prophage::bioA/bioB and cmR::mutS)
    -   Make plot of intergenic regions (40bp of more). Overlay on average recombination plot (see below)

#### TODO

-   Supplies:
    -   X-gal
    -   DpnI
    -   GFP/RFP plasmids/strains
    -   primers to integrate
    -   ultra pure distilled water (e.g., Gibco (Invitrogen))
    -   0.1 cm (brown) cuvettes (BioRad)
        -   Gene Pulser/MicroPulser Cuvettes \#165-2089
        -   Pkg of 50
        -   0.1 cm gap sterile electroporation cuvette, for use with the Gene Pulser and MicroPulser electroporators, for yeast and bacteria
        -   $160.00
    -   Invitrogen: SYBR® Gold nucleic acid gel stain \*10,000X concentrate in DMSO\*
        -   Cat. No. S-11494
        -   Unit Size 500 µl
        -   Price (USD) 122.00
-   Prep:
    -   Select (based on above) integration areas for reporters

### Intergenic Region Pics

-   40bp minimum:

[Image:Ecoli_Intergenic_eff_40bp.jpg](/Image:Ecoli_Intergenic_eff_40bp.jpg "wikilink")

-   400bp minimum:

[Image:Ecoli_Intergenic_eff_400bp.jpg](/Image:Ecoli_Intergenic_eff_400bp.jpg "wikilink")

20100419
========

Cluster Woes
------------

Still trying hard to get my code to run on the cluster. Somehow the cluster doesn't have sqlite3, but sqlite. This shouldn't matter, but seems to behave different in the 'insert' executions.