---
title: Outline of SC dynamics paper
permalink: /Outline_of_SC_dynamics_paper/
---

Title
-----

?

Abstract
--------

Goal: test motional models for consistency with experimental observables;

Results
-------

### Why concentrate on side-chain motions?

-   Lots of data
-   Side chains are often flexible on fast timescales
-   S2 values are ambiguous so modeling them at atomic detail with a physical potential will help understand what motions they’re making
-   Side chain space is well understood and can be effectively sampled whereas backbone space is harder to sample rigorously
-   Sensitive test of current sampling strategy and energy model; Will give insights into several limitations of current protein prediction/design methods:
    -   Rigid side chains in protein models ignore effect of side-chain dynamics / conformational entropy; are incorrectly predicted side chains in repacking wrong because they have multiple solutions? How about ddg prediction outliers?
    -   Rigid backbone approximation ignores conformational changes in response to mutation, ligand or protein binding, change in conditions; evaluate viability of this model; coupled backbone-sidechain motions and dynamical effects (sampling of conformational ensembles) may need to be modeled

### What are the models?

-   Model 1
    -   Fixed backbone, SC dihedrals can vary within xray rotamer well
-   Model 2
    -   Fixed backbone, SC dihedrals can vary in all rotamer wells

**Figure 1: Motional models**