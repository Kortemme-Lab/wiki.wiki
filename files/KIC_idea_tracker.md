---
title: KIC idea tracker
permalink: /KIC_idea_tracker/
---

Space to collect ideas of things to try with KIC and [Next-generation KIC](/Next-generation_KIC "wikilink") (NGK for short) -- from simple flags to large, coding-intensive plans such as conformational space annealing.

All tables have the same format so that items can be moved from one section to another easily.

Result summaries are allowed/encouraged to link to pages (wiki or PDF) with further details. May need to check with Shane if we're using too much disk space though.

Open Ideas
==========

Sampling Details
----------------

Ideas in this category should usually be easy to test, with minor or no coding.

| Title                          | Description                                                                                                                                                                                                                                                                                                                          | Additional Comments                                                                   | Result summary |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|----------------|
| option for overall pre-packing | During KIC simulations, only residues within a certain distance of the loop are repacked. If there are unfavorably packed side chains elsewhere in the protein, these will only be repacked whenever any part of the loop comes sufficiently close, creating large drops in energy that show up as “stripes” in score-vs-RMSD plots. | Especially when testing new/different scorefxns, pre-packing is strongly recommended. |                |
||

Analysis
--------

| Title                | Description                                                                                                                                                                                                              | Additional Comments                                                                                                                                                                     | Result summary |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| phi/psi distribution | Matt's talk showed an impressive deviation of phi/psi angles from the native values and onto a (10 deg?) grid, which is remediated by -use_bicubic_interpolation. Check how the distributions of std KIC and NGK look. | NGK might look different as it uses Rama2b, which apparently isn't covered by bicubic yet. If we see a considerable shift here, this might explain why bicubic works so badly with NGK. |                |
||

External Flags & Developments from other parts of the Rosetta Community
-----------------------------------------------------------------------

-   Andrew's and Matt's new h-bond potential

New Concepts
------------

This is the most work-intensive category, as many of these ideas require substantial changes to the current code.

Currently running
=================

| Title                                       | Description                                                                                                                                                                                                                          | Additional Comments                                                                                                                                                                                                                                  | Result summary |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| removing history bias in pivot selection    | In the current (checked-in) version, the start pivot is selected randomly across the entire loop, then the end pivot is selected C-terminal of that. This may create a bias towards sampling more of the C-terminal end of the loop. |                                                                                                                                                                                                                                                      |                |
| linear chainbreak                           | Rhiju uses this for SWA and says it also works better for KIC. We don't know why this would be though, so we'd first like to establish whether this really makes a difference in our hands.                                          | What is the default chainbreak term? Quadratic? And why would this make a difference, given that the analytic closure method should remove the chainbreak anyway?                                                                                    |                |
| pre-pro omega sampling & omega minimization |                                                                                                                                                                                                                                      | 1cs6, 1f64 and 2ebn have cis-prolines and should thus improve significantly (1cs6 might have scoring problem though; doesn't work well in torsion-restricted sampling). Check if this also helps in cases where omega deviates from the default 180. |                |
| repack direct neighbors only                | Instead of using a standard radius for repacking (10A by default), only repack residues interacting with any of the loop residues.                                                                                                   | Should give a speed-up; not clear if it affects performance on a pre-packed structure. (Keep in mind that our structures were pre-packed by Dan many moons ago though -- prepacking of everything is still to be implemented)                        |                |
||

Done
====