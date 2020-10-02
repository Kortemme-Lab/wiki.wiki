---
title: Ubiquitin loop modeling
permalink: /Ubiquitin_loop_modeling/
---

Initial Loop Modeling
=====================

Remodeling the 6-12 loops in different (bound) ubiquitin starting structures leads to mostly near-native conformations. Remodeling the 3-17 loop gives a more differentiated picture, with a near-native cluster, a similarly scoring cluster at ~1.2A, and several smaller clusters at higher scores.

TODO: include picture and table

Design Strategy
===============

-   in this version we're only mutating residues in the loop (res. 3-17) but not changing the interface residues (6-12), so that effectively we're only exploring mutations for the loop-flanking beta strands
-   in an iterative fastrelax-design procedure, we first do 3 soft design rounds alternating with (hard/standard) fastrelax, followed by another hard design round and another fastrelax round.
    -   I can include the RosettaScript for this here if we find a module to reasonably format XML code in the wiki.

Population of redesigned vs. native sequences
---------------------------------------------

Caveat: KIC doesn't obey detailed balance.